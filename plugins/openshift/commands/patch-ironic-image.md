---
description: Patch an Ironic container image in an OCP release payload with Gerrit changes or local patches
argument-hint: "--build <version> --gerrit <change> --pull-secret <path> --push-secret <path> [--quay-repo <repo>] [--tag <tag>]"
---

## Name
openshift:patch-ironic-image

## Synopsis
```
/openshift:patch-ironic-image --build <version> --gerrit <change-url-or-number> [--gerrit <change2>] [options]
/openshift:patch-ironic-image --build <version> --patch-file <path> [options]
```

## Description

Patches an Ironic or ironic-adjacent container image in an OCP release payload with one or more changes from Gerrit code reviews. Useful for testing upstream Ironic fixes against a specific OpenShift release without waiting for the full CI pipeline.

The command wraps the [patch-ironic-image](https://github.com/elfosardo/patch-ironic-image) tool, which handles the container build mechanics. This command adds:

- Automatic resolution of the component image pullspec from an OCP release
- Auto-detection of the target OCP component from Gerrit change file paths
- Gerrit URL parsing (multiple formats supported)
- Post-build verification that the patch was applied
- Push to the user's Quay.io repository

Supported components are Python-based Ironic ecosystem packages: `ironic`, `sushy`, `ironic-python-agent`, `ironic-lib`, `ironic-inspector`, `metalsmith`. Go-based OCP components are not supported (they require a full rebuild from source).

All patches must be in `git diff` format (unified diff with `a/`/`b/` path prefixes), which is what Gerrit produces natively.

## Prerequisites

The following must be installed on the system:

1. **Podman**: Required to build and push container images
   - Verify with: `podman version`

2. **Git**: Required by the patch-ironic-image tool to fetch changes
   - Verify with: `git --version`

3. **curl**: Required to query the Gerrit API and download tools
   - Verify with: `curl --version`

4. **Make**: Required by the patch-ironic-image tool
   - Verify with: `make --version`

The following are downloaded automatically by the skill if not found on `$PATH`:

4. **OpenShift CLI (`oc`)**: Downloaded from mirror.openshift.com to `.work/patch-ironic-image/bin/`

The following credential files must be provided:

5. **OCP Pull Secret** (`--pull-secret`): Required to pull component images from the release registry
   - Download from: https://console.redhat.com/openshift/install/pull-secret
   - Standard Red Hat auth file format: `{"auths": {"quay.io": {"auth": "..."}, ...}}`

6. **Quay.io Push Secret** (`--push-secret`): Required to push the patched image to your personal Quay.io repository
   - Generate at: https://quay.io → Account Settings → Generate Encrypted Password (or use a Robot Account)
   - Same format as pull secret: `{"auths": {"quay.io": {"auth": "base64(user:token)"}}}`
   - The robot account must have **Write** permission on the target repository

## Implementation

This command delegates to the `patch-ironic-image` skill. Use the skill instructions to execute the full workflow.

## Arguments

### Required

- `--build <version-or-pullspec>`: The OCP release to patch against. Accepts:
  - Short version: `4.18.0` (resolves to `quay.io/openshift-release-dev/ocp-release:4.18.0-x86_64`)
  - Nightly name: `4.18.0-0.nightly-2025-01-15-000000`
  - Full pullspec: `quay.io/openshift-release-dev/ocp-release:4.18.0-x86_64`

- One of the following patch sources:
  - `--gerrit <url-or-number>`: A Gerrit change URL or number. Can be repeated for multiple changes. Supported URL formats:
    - `https://review.opendev.org/c/openstack/ironic/+/930000`
    - `https://review.opendev.org/c/openstack/ironic/+/930000/3` (specific patchset)
    - `930000` (plain change number, uses default Gerrit instance)
  - `--patch-file <path>`: Path to a local patch file in `git diff` format (future — not yet supported by the upstream tool)

### Optional

- `--pull-secret <path>`: Path to the OCP pull secret JSON file (Red Hat format). Prompted if omitted.
- `--push-secret <path>`: Path to a Quay.io auth file for pushing (same format as pull secret, with your personal Quay.io credentials). Prompted if omitted.
- `--quay-repo <repo>`: Destination repository for the patched image (e.g., `quay.io/myuser/ironic-image`). Prompted if omitted.
- `--tag <tag>`: Image tag for the patched image. Auto-generated as `{ocp-version}-cr{change1}[-cr{change2}]` if omitted.
- `--gerrit-instance <url>`: Gerrit server URL. Default: `review.opendev.org`.
- `--create-release`: Also produce a custom OCP release payload with the patched component via `oc adm release new`.

## Examples

### Patch ironic with a single Gerrit change

```
/openshift:patch-ironic-image --build 4.18.0 --gerrit https://review.opendev.org/c/openstack/ironic/+/930000
```

### Patch with multiple changes and explicit Quay destination

```
/openshift:patch-ironic-image --build 4.18.0-0.nightly-2025-01-15-000000 --gerrit 930000 --gerrit 830553 --quay-repo quay.io/myuser/ironic-image
```

### Patch with a specific patchset and custom tag

```
/openshift:patch-ironic-image --build 4.18.0 --gerrit https://review.opendev.org/c/openstack/ironic/+/930000/3 --tag my-test-fix
```

### Patch and create a full custom release payload

```
/openshift:patch-ironic-image --build 4.18.0 --gerrit 930000 --create-release --pull-secret ~/pull-secret.json --push-secret ~/quay-auth.json --quay-repo quay.io/myuser/ironic-image
```

### Local patch file (future)

```
/openshift:patch-ironic-image --build 4.18.0 --patch-file ./my-fix.patch --tag test-fix-1
```

## See Also

- [patch-ironic-image tool](https://github.com/elfosardo/patch-ironic-image)
- `/openshift:ironic-status` — Check status of Ironic baremetal nodes
- `/openshift:create-cluster` — Create an OCP cluster from a release image
