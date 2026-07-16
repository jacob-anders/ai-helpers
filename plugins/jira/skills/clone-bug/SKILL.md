---
name: clone-bug
description: Clone an existing Jira bug for a different release, copying all fields and establishing a depends-on link
argument-hint: "<source-key> <target-version> [--interactive]"
---

# Clone Jira Bug

```bash
/jira:clone-bug <source-key> <target-version> [--interactive]
```

Clones an existing Jira bug for a different release version. Copies all fields that a manual Jira clone would copy, updates the target version, and creates dependency and clone links between the new and original bugs.

Runs non-interactively by default (suitable for scripting and batch workflows). Pass `--interactive` to review and confirm before creation.

## When to Use This Skill

- Backporting a bug fix to an older release
- Forward-porting a bug to an upcoming release
- Tracking the same bug across multiple release streams

## Prerequisites

- Jira MCP server connected (Atlassian MCP at `mcp.atlassian.com`)
- Write access to the target Jira project

## Arguments

- **source-key** *(required)* — The Jira issue key to clone (e.g., `OCPBUGS-12345`)
- **target-version** *(required)* — Release version for the clone (e.g., `4.19`). Normalized to `openshift-X.Y` per project conventions.
- **--interactive** *(optional)* — Show a summary and ask for confirmation before creating. Default behavior is non-interactive (create immediately).

## Implementation Phases

**IMPORTANT FOR AI**: This is a **procedural skill** — execute phases in order, do not skip steps.

### Phase 1: Fetch Source Bug

1. Call `getJiraIssue` with the source key and `fields: ["*all"]` to retrieve every field
2. Verify the issue type is `Bug` — if not, stop and report:
   ```
   Error: OCPBUGS-12345 is a Story, not a Bug. This skill only clones bugs.
   ```
3. Store the full issue response for field extraction

### Phase 2: Resolve Target Version

1. Extract the project key from the source issue
2. Normalize the user-provided version string:
   - `4.19` → `openshift-4.19`
   - `openshift-4.19` → `openshift-4.19` (already normalized)
   - Apply project-specific normalization from the `jira-conventions` skill when the project matches a known convention
3. Call `getJiraIssueTypeMetaWithFields` with the project key and Bug issue type ID to fetch available versions from the `fixVersions` or Target Version (`customfield_10855`) field's `allowedValues`
4. Match the normalized version string against available versions to get the version ID
5. If no match found, list available versions and stop:
   ```
   Error: Version "openshift-4.19" not found in project OCPBUGS.

   Available versions (most recent):
   - openshift-4.18
   - openshift-4.17
   - openshift-4.16
   ```

### Phase 3: Build Clone Payload

Extract fields from the source bug and build the creation payload. Copy every field that Jira's manual clone copies.

**Fields to copy (when present on source):**

| Category | Fields |
|---|---|
| Core | `summary`, `description`, `priority` |
| Classification | `components`, `labels`, `fixVersions`, `versions` (Affects Versions) |
| People | `assignee` |
| Hierarchy | `parent` |
| Security | `security` |
| Release Notes | Release Note Type (`customfield_10785`), Release Note Text (`customfield_10783`) |
| Other custom fields | All `customfield_*` values present on the source, except those in the exclude list |

**Fields to modify:**

| Field | Rule |
|---|---|
| `summary` | If not already versioned, prepend `[openshift-X.Y] ` where X.Y is the target version. If already has a version tag like `[openshift-4.18]`, replace it with the target version. |
| Target Version (`customfield_10855`) | Set to the resolved target version ID from Phase 2 |
| `fixVersions` | Set to the target version if the source had fixVersions |
| `labels` | Merge source labels with `ai-generated-jira` |
| `security` | Preserve source value; if absent, set to `{"name": "Red Hat Employee"}` |

**Fields to exclude (not cloneable / must reset):**

- `status`, `resolution`, `statuscategorychangedate`
- `created`, `updated`, `creator`, `reporter` (set by Jira automatically)
- `comment`, `worklog`, `attachment`, `issuelinks`
- `votes`, `watches`, `aggregatetimespent`, `timetracking`
- `subtasks`
- `project` (derived from the source — clone stays in the same project)
- Any field whose value is `null` on the source

**Building `additional_fields`:**

Collect all custom fields (`customfield_*`) from the source that are not in the exclude list and not null. Place them in the `additional_fields` parameter of `createJiraIssue`. Include `security`, `parent`, `fixVersions`, and `versions` here as well.

### Phase 4: Confirm (interactive mode only)

If `--interactive` was passed, display a summary and ask for confirmation:

```
Clone summary:
  Source:  OCPBUGS-12345 — "API returns 500 on invalid input"
  Clone:   "[openshift-4.19] API returns 500 on invalid input"
  Project: OCPBUGS
  Version: openshift-4.19
  Components: Backend, API
  Priority: High
  Assignee: jsmith
  Release Note: Bug Fix — "Previously, the API returned..."

  Links to create:
  - New bug depends on OCPBUGS-12345
  - New bug clones OCPBUGS-12345

Proceed? (yes/no)
```

If not interactive (the default), skip this phase entirely.

### Phase 5: Create Clone

Call `createJiraIssue` with:
- `cloudId`: `redhat.atlassian.net`
- `projectKey`: extracted from source issue
- `issueTypeName`: `Bug`
- `summary`: modified summary from Phase 3
- `description`: source description
- `contentFormat`: `markdown`
- `additional_fields`: all other fields assembled in Phase 3

If creation fails with a field-related error (e.g., a custom field not valid for this project):
1. Remove the offending field from `additional_fields`
2. Log a warning about the skipped field
3. Retry creation

### Phase 6: Create Links

Make two `createIssueLink` calls:

1. **Depend link** — new bug depends on the original:
   ```
   type: "Depend"
   inwardIssue: <source-key>     (is depended on by)
   outwardIssue: <new-key>       (depends on)
   ```

2. **Cloners link** — new bug clones the original:
   ```
   type: "Cloners"
   inwardIssue: <source-key>     (is cloned by)
   outwardIssue: <new-key>       (clones)
   ```

Both calls use `cloudId: redhat.atlassian.net`.

### Phase 7: Return Result

```
Cloned: OCPBUGS-67890
Source: OCPBUGS-12345
Title:  [openshift-4.19] API returns 500 on invalid input
URL:    https://redhat.atlassian.net/browse/OCPBUGS-67890

Links created:
- OCPBUGS-67890 depends on OCPBUGS-12345
- OCPBUGS-67890 clones OCPBUGS-12345

Fields cloned: summary, description, priority (High), components (Backend, API),
  labels (regression, ai-generated-jira), assignee (jsmith),
  release note type (Bug Fix), release note text, security (Red Hat Employee)
```

If any fields were skipped due to errors, append:
```
Warnings:
- Skipped customfield_10999: not valid for this project
```

## Custom Fields (redhat.atlassian.net)

| Field | ID | Type |
|---|---|---|
| Target Version | `customfield_10855` | Array of objects `[{"id": "VERSION_ID"}]` |
| Release Note Type | `customfield_10785` | Object `{"value": "Bug Fix"}` |
| Release Note Text | `customfield_10783` | String |
| Epic Name | `customfield_10011` | String |

## Error Handling

| Scenario | Action |
|---|---|
| Source issue not found | `Error: OCPBUGS-99999 not found. Verify the issue key.` |
| Source is not a Bug | `Error: OCPBUGS-123 is a <type>, not a Bug. This skill only clones bugs.` |
| Target version not found | List available versions, suggest closest match |
| Custom field rejected on create | Remove field, warn, retry |
| MCP permission error | `Error: Permission denied. Verify you have create-issue access to <project>.` |
| Link creation fails | Warn but don't fail — the clone was already created |

## Usage Examples

```bash
# Clone a bug for a new release (non-interactive, default)
/jira:clone-bug OCPBUGS-12345 4.19

# Clone with full version string
/jira:clone-bug OCPBUGS-12345 openshift-4.19

# Interactive mode — review before creating
/jira:clone-bug OCPBUGS-12345 4.19 --interactive
```

## See Also

- `/jira:create` — Create new Jira issues from scratch
- `/jira:clone-from-github` — Clone GitHub issues into Jira
- `/jira:create-release-note` — Generate release notes for a bug
