---
description: Clone a Jira bug for one or more release versions with dependency linking
argument-hint: "<source-key> <target-version(s)> [--interactive]"
---

## Name
jira:clone-bug

## Synopsis
```
/jira:clone-bug <source-key> <target-version> [--interactive]
/jira:clone-bug <source-key> <start-end> [--interactive]
```

## Description
Clones an existing Jira bug for one or more release versions. Copies all fields (including release notes), updates the target version, and creates "depends on" and "clones" links between each clone and the original bug.

Supports single version (`4.19`) or a range (`4.18-4.20`) which creates one clone per minor version.

Runs non-interactively by default. Pass `--interactive` to review before creation.

## Implementation

Load and execute the [clone-bug skill](../skills/clone-bug/SKILL.md).

## Arguments

- **source-key** *(required)* — Jira issue key to clone (e.g., `OCPBUGS-12345`)
- **target-version** *(required)* — Single version (`4.19`) or range (`4.18-4.20`)
- **--interactive** *(optional)* — Review and confirm before creating

## Examples

```bash
/jira:clone-bug OCPBUGS-12345 4.19
/jira:clone-bug OCPBUGS-12345 4.18-4.20
/jira:clone-bug OCPBUGS-12345 4.18-4.20 --interactive
```

## See Also
- `/jira:create` — Create new Jira issues
- `/jira:clone-from-github` — Clone GitHub issues into Jira
