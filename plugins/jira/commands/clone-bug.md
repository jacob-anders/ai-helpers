---
description: Clone a Jira bug for a different release version with dependency linking
argument-hint: "<source-key> <target-version> [--interactive]"
---

## Name
jira:clone-bug

## Synopsis
```
/jira:clone-bug <source-key> <target-version> [--interactive]
```

## Description
Clones an existing Jira bug for a different release version. Copies all fields (including release notes), updates the target version, and creates "depends on" and "clones" links between the new and original bugs.

Runs non-interactively by default. Pass `--interactive` to review before creation.

## Implementation

Load and execute the [clone-bug skill](../skills/clone-bug/SKILL.md).

## Arguments

- **source-key** *(required)* — Jira issue key to clone (e.g., `OCPBUGS-12345`)
- **target-version** *(required)* — Target release version (e.g., `4.19` or `openshift-4.19`)
- **--interactive** *(optional)* — Review and confirm before creating

## Examples

```bash
/jira:clone-bug OCPBUGS-12345 4.19
/jira:clone-bug OCPBUGS-12345 openshift-4.19
/jira:clone-bug OCPBUGS-12345 4.19 --interactive
```

## See Also
- `/jira:create` — Create new Jira issues
- `/jira:clone-from-github` — Clone GitHub issues into Jira
