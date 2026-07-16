---
name: patch-ironic-image
description: Patch Ironic container images in OCP release payloads with Gerrit code review changes using patch-ironic-image
---

# patch-ironic-image

Patches a Python-based Ironic component image from an OCP release payload with one or more Gerrit code review changes, verifies the patch, and pushes the result to a Quay.io repository.

Wraps the [patch-ironic-image](https://github.com/elfosardo/patch-ironic-image) tool.

---

## Phase 0 — Bootstrap Tools

### Step 0: Ensure oc is Available

Check if `oc` is on `$PATH`. If not, download it to the local working directory:

```bash
OC_BIN=$(command -v oc 2>/dev/null || echo "")
if [ -z "${OC_BIN}" ]; then
  OC_DIR=".work/patch-ironic-image/bin"
  mkdir -p "${OC_DIR}"
  if [ ! -x "${OC_DIR}/oc" ]; then
    curl -sL "https://mirror.openshift.com/pub/openshift-v4/clients/ocp/stable/openshift-client-linux.tar.gz" \
      | tar xz -C "${OC_DIR}" oc
  fi
  OC_BIN="${OC_DIR}/oc"
fi
```

Use `${OC_BIN}` (or just `oc` if it was already on PATH) for all subsequent `oc` commands.

Verify the other required tools are present:

```bash
command -v podman >/dev/null || { echo "podman is required but not found. Install it first."; exit 1; }
command -v git >/dev/null || { echo "git is required but not found. Install it first."; exit 1; }
command -v curl >/dev/null || { echo "curl is required but not found. Install it first."; exit 1; }
```

---

## Phase 1 — Input Parsing and Gerrit Resolution

### Step 1: Parse Arguments

Extract the following from the user's input:

| Argument | Required | Default |
|---|---|---|
| `--build` | Yes | — |
| `--gerrit` | Yes (unless `--patch-file`) | — |
| `--patch-file` | Future | — |
| `--pull-secret` | No | Prompt user |
| `--push-secret` | No | Prompt user |
| `--quay-repo` | No | Prompt user |
| `--tag` | No | Auto-generate |
| `--gerrit-instance` | No | `review.opendev.org` |
| `--create-release` | No | `false` |

If `--patch-file` is provided, stop with this message:
> Local patch file support requires an upstream enhancement to patch-ironic-image. For now, please upload your patch to Gerrit and use `--gerrit`. Track progress at https://github.com/elfosardo/patch-ironic-image

### Step 2: Parse Gerrit Change Identifiers

Each `--gerrit` value can be in one of these formats. Parse accordingly:

**Format A — Human-readable Gerrit URL:**
```
https://review.opendev.org/c/openstack/ironic/+/930000
https://review.opendev.org/c/openstack/ironic/+/930000/3
```
Regex: `https?://([^/]+)/c/([^/]+/[^/]+)/\+/(\d+)(?:/(\d+))?`
- Group 1: Gerrit instance (e.g., `review.opendev.org`)
- Group 2: Project (e.g., `openstack/ironic`)
- Group 3: Change number
- Group 4: Patchset number (optional — if absent, use current/latest)

**Format B — Gerrit REST API patch URL:**
```
https://review.opendev.org/changes/openstack%2Fironic~930000/revisions/3/patch?zip
```
Regex: `https?://([^/]+)/changes/([^~]+)~(\d+)/revisions/(\d+)/patch`
- Group 1: Gerrit instance
- Group 2: URL-encoded project (decode `%2F` → `/`)
- Group 3: Change number
- Group 4: Patchset number

**Format C — Plain change number:**
```
930000
```
Uses the `--gerrit-instance` value (default `review.opendev.org`). Must query the API to discover the project name.

### Step 3: Query Gerrit REST API

For each parsed change, fetch details from the Gerrit API:

```bash
curl -s "https://${GERRIT_INSTANCE}/changes/${CHANGE_NUMBER}?o=CURRENT_REVISION" | tail -n +2 | jq .
```

**IMPORTANT:** Gerrit REST API responses are prefixed with `)]}'\n` as XSS protection. The `tail -n +2` strips this prefix before JSON parsing.

From the response, extract:
- `project` — OpenStack project name (e.g., `openstack/ironic`)
- `subject` — Change subject line
- `status` — Must not be `ABANDONED` (warn if `MERGED` — still valid for testing specific versions)
- `_number` — Change number
- `current_revision` — SHA of the current patchset
- `revisions[current_revision]._number` — Current patchset number
- `revisions[current_revision].ref` — Git refspec (e.g., `refs/changes/00/930000/3`)

If a specific patchset was provided in the URL (Format A with group 4, or Format B), use that patchset instead of the current one. Query the specific revision:

```bash
curl -s "https://${GERRIT_INSTANCE}/changes/${CHANGE_NUMBER}/revisions/${PATCHSET}" | tail -n +2 | jq .
```

### Step 4: Construct Refspecs

For each change, construct the git refspec:

```
refs/changes/${CHANGE_NUMBER % 100, zero-padded to 2 digits}/${CHANGE_NUMBER}/${PATCHSET}
```

Example: change 930000, patchset 3 → `refs/changes/00/930000/3`

Validate that this matches the `ref` field from the Gerrit API response.

---

## Phase 2 — Auto-detect Component

The target OCP component is detected automatically from the patch content. No `--component` flag is needed.

### Step 5: Get Diff Content

For each Gerrit change, fetch the raw diff:

```bash
curl -s "https://${GERRIT_INSTANCE}/changes/${CHANGE_NUMBER}/revisions/${PATCHSET}/patch" | base64 -d
```

This returns the full diff in `git diff` format.

### Step 6: Extract Project and Component

**Method A — From Gerrit API (preferred):** The `project` field from the Step 3 API response directly gives the OpenStack project name (e.g., `openstack/ironic`).

**Method B — From diff file paths (fallback, required for local patches):**
1. Extract file paths from `diff --git a/{path} b/{path}` lines
2. The top-level directory in each changed file path is the Python package name
3. Map the package name to the OpenStack project:
   - `ironic/` → `openstack/ironic`
   - `ironic_python_agent/` → `openstack/ironic-python-agent`
   - `ironic_lib/` → `openstack/ironic-lib`
   - `sushy/` → `openstack/sushy`
   - `ironic_inspector/` → `openstack/ironic-inspector`
   - `metalsmith/` → `openstack/metalsmith`

### Step 7: Map to OCP Component

Look up the OpenStack project in the component map (see `references/component-map.md`):

| OpenStack Project | OCP Component |
|---|---|
| `openstack/ironic` | `ironic` |
| `openstack/ironic-python-agent` | `ironic-agent` |
| `openstack/ironic-lib` | `ironic` |
| `openstack/sushy` | `ironic` |
| `openstack/ironic-inspector` | `ironic` |
| `openstack/metalsmith` | `ironic` |

To discover the actual component names in a release, run:
```bash
oc adm release info ${RELEASE_PULLSPEC} -a ${PULL_SECRET} | grep -i ironic
```

**If all changes map to the same OCP component:** use it and confirm with the user:
> Detected component `ironic` from project `openstack/ironic`. Proceeding.

**If changes map to different components:** inform the user:
> The provided changes target multiple OCP components (`ironic` and `ironic-agent`). Each component must be patched separately. Please run the command once per component.

**If the project is not in the map:** ask the user to identify the component. Suggest discovery:
```bash
oc adm release info ${RELEASE_PULLSPEC} -a ${PULL_SECRET} | grep -i ironic
```

---

## Phase 3 — Collect Remaining Inputs and Resolve Images

### Step 8: Resolve Release Pullspec

If `--build` is a short version (e.g., `4.18.0`), resolve to a full pullspec:

```bash
# Try stable release first
RELEASE_PULLSPEC="quay.io/openshift-release-dev/ocp-release:${BUILD_VERSION}-x86_64"

# Verify it exists
oc adm release info "${RELEASE_PULLSPEC}" -a "${PULL_SECRET}" > /dev/null 2>&1
```

If verification fails, the value might be a nightly name. Try the CI registry:
```bash
RELEASE_PULLSPEC="registry.ci.openshift.org/ocp/release:${BUILD_VERSION}"
```

If `--build` already looks like a full pullspec (contains `/` and `:`), use it directly.

### Step 9: Collect Pull Secret

If `--pull-secret` was not provided, prompt:
> Please provide the path to your OCP pull secret file (download from https://console.redhat.com/openshift/install/pull-secret):

Validate:
```bash
test -f "${PULL_SECRET}" && jq empty "${PULL_SECRET}" 2>/dev/null
```

This file is the standard Red Hat pull secret (`{"auths": {"quay.io": {...}, "registry.redhat.io": {...}, ...}}`). It is used:
- As `--authfile` for `podman build` (pulling the OCP base image)
- As `-a` for `oc adm release info` (resolving component pullspecs)

### Step 10: Collect Push Secret

If `--push-secret` was not provided, prompt:
> Please provide the path to your Quay.io push credentials file. This is the same format as a pull secret (`{"auths": {"quay.io": {"auth": "..."}}}`) but with your personal Quay.io credentials.
>
> To create one:
> 1. Go to https://quay.io → Account Settings → Generate Encrypted Password (or create a Robot Account)
> 2. Save as: `{"auths": {"quay.io": {"auth": "base64(username:token)"}}}`

Validate:
```bash
test -f "${PUSH_SECRET}" && jq -e '.auths["quay.io"]' "${PUSH_SECRET}" > /dev/null 2>&1
```

This file is used as `--authfile` for `podman push`.

### Step 11: Collect Quay Destination

If `--quay-repo` was not provided, prompt:
> Where should the patched image be pushed? Provide a quay.io repository (e.g., `quay.io/youruser/ironic-image`):

### Step 12: Generate Image Tag

If `--tag` was not provided, auto-generate from the OCP version and change numbers:

```
{ocp-version}-cr{change1}[-cr{change2}...]
```

Example: `4.18.0-cr930000-cr830553`

### Step 13: Resolve Component Pullspec

Get the full pullspec for the target component within the release:

```bash
COMPONENT_PULLSPEC=$(oc adm release info "${RELEASE_PULLSPEC}" \
  --image-for="${OCP_COMPONENT}" \
  -a "${PULL_SECRET}")
```

This returns a pullspec like `quay.io/openshift-release-dev/ocp-v4.0-art-dev@sha256:abc...`

If this fails, the component may not exist in the release. List available components:
```bash
oc adm release info "${RELEASE_PULLSPEC}" -a "${PULL_SECRET}" | grep -i ironic
```

---

## Phase 4 — Prepare and Build

### Step 14: Set Up Working Directory

```bash
WORK_DIR=".work/patch-ironic-image/${OCP_COMPONENT}-${TAG}"
TOOL_DIR=".work/patch-ironic-image/tool"
mkdir -p "${WORK_DIR}"
```

### Step 15: Clone or Update patch-ironic-image Tool

```bash
if [ -d "${TOOL_DIR}/.git" ]; then
  git -C "${TOOL_DIR}" pull --ff-only
else
  git clone https://github.com/elfosardo/patch-ironic-image.git "${TOOL_DIR}"
fi
```

### Step 16: Prepare Build Files

Copy the tool files into the working directory:

```bash
cp "${TOOL_DIR}/Dockerfile.patch" "${WORK_DIR}/"
cp "${TOOL_DIR}/patch-image.sh" "${WORK_DIR}/"
cp "${TOOL_DIR}/Makefile" "${WORK_DIR}/"
cp "${TOOL_DIR}/ubi9.repo" "${WORK_DIR}/"
```

**Workaround — setuptools compatibility**: The upstream `patch-image.sh` uses `setup.py sdist` for REBUILD operations, which fails with newer setuptools versions due to PEP 639 license format changes in `pyproject.toml`. Patch the script to use `pip install` instead:

```bash
sed -i 's|SKIP_GENERATE_AUTHORS=1 SKIP_WRITE_GIT_CHANGELOG=1 ${PYTHON_VERSION} setup.py sdist|# setuptools compat workaround|; s|${PYTHON_VERSION} -m pip install --prefix /usr dist/\*.tar.gz|${PYTHON_VERSION} -m pip install --prefix /usr --no-deps .|' \
  "${WORK_DIR}/patch-image.sh"
```

This replaces the `setup.py sdist` + `pip install dist/*.tar.gz` two-step with a direct `pip install --no-deps .` from the checkout. The `--no-deps` flag avoids pulling dependencies that are already present in the base image.

### Step 17: Generate config.txt

Write `config.txt` in the working directory:

```
CONTAINER_TAG=${QUAY_REPO}:${TAG}
MY_IMAGE=${COMPONENT_PULLSPEC}
```

### Step 18: Generate patch-list.txt

For each Gerrit change, write one line to `patch-list.txt`. Choose the operation type:

**REBUILD** — Clones the project source at the change's commit, builds and installs the full Python package. Use this as the default for most changes.
```
REBUILD ${PROJECT} ${REFSPEC}
```
Example: `REBUILD openstack/ironic refs/changes/00/930000/3`

**PATCH** — Downloads and applies a diff directly to the installed Python packages. Faster but may miss setup.py/dependency changes.
```
PATCH ${PROJECT} https://${GERRIT_INSTANCE}/changes/${URL_ENCODED_PROJECT}~${CHANGE_NUMBER}/revisions/${PATCHSET}/patch?zip
```
Example: `PATCH openstack/sushy https://review.opendev.org/changes/openstack%2Fsushy~830553/revisions/13/patch?zip`

**When to use REBUILD vs PATCH:**
- Default to REBUILD — it produces a cleaner result and handles setup.py/dependency changes
- Use PATCH when applying a small diff to a dependency that doesn't need a full reinstall
- For non-opendev.org Gerrit instances, REBUILD won't work because `patch-image.sh` hardcodes `https://opendev.org/` for git clone. Use PATCH instead.

URL-encode the project name for PATCH URLs: replace `/` with `%2F`.

### Step 19: Show Plan and Confirm

Before building, display a summary to the user:

```
Build Plan:
  Base image:   ${COMPONENT_PULLSPEC}
  Output:       ${QUAY_REPO}:${TAG}
  Component:    ${OCP_COMPONENT}
  Release:      ${BUILD_VERSION}

  Changes:
    #930000 (openstack/ironic) — REBUILD — "Fix BMC credential handling"
    #830553 (openstack/sushy)  — PATCH   — "Handle Redfish session timeout"

  Generated config.txt:
    CONTAINER_TAG=${QUAY_REPO}:${TAG}
    MY_IMAGE=${COMPONENT_PULLSPEC}

  Generated patch-list.txt:
    REBUILD openstack/ironic refs/changes/00/930000/3
    PATCH openstack/sushy https://review.opendev.org/changes/openstack%2Fsushy~830553/revisions/13/patch?zip
```

Ask the user to confirm before proceeding.

### Step 20: Run the Build

```bash
cd "${WORK_DIR}"
REGISTRY_AUTH_FILE="${PULL_SECRET}" make build
```

The `REGISTRY_AUTH_FILE` environment variable tells podman which auth file to use for registry operations. This allows `make build` to pull the OCP base image from `quay.io/openshift-release-dev/` using the pull secret credentials without modifying the upstream Makefile.

**If the build fails**, analyze the podman output for common issues:
- **Patch conflict**: The patch doesn't apply cleanly to the installed version. The base image may contain a different version than expected. Suggest trying REBUILD instead of PATCH, or a different patchset.
- **Network error**: Cannot reach Gerrit or opendev.org. Check connectivity.
- **Missing dependencies**: A REBUILD may require packages not available in the base image. Suggest adding them to the Dockerfile.
- **Python version mismatch**: The `PYTHON_VERSION` build arg defaults to `python3.12`. If the base image uses a different Python, override with `--build-arg PYTHON_VERSION=python3.X`.

---

## Phase 5 — Verify

### Step 21: Verify Image Was Built

```bash
podman images "${QUAY_REPO}:${TAG}" --format "{{.ID}} {{.Size}}"
```

### Step 22: Verify Patch Application

**For REBUILD operations** — check that the package version/source differs from the base:

```bash
# Base image package info
BASE_PKG=$(podman run --rm --entrypoint="" "${COMPONENT_PULLSPEC}" \
  pip3 show "${PYTHON_PACKAGE}" 2>/dev/null | grep -E "^(Version|Location):")

# Patched image package info
PATCHED_PKG=$(podman run --rm --entrypoint="" "${QUAY_REPO}:${TAG}" \
  pip3 show "${PYTHON_PACKAGE}" 2>/dev/null | grep -E "^(Version|Location):")

echo "Base:    ${BASE_PKG}"
echo "Patched: ${PATCHED_PKG}"
```

For REBUILD, the version or egg-info metadata should differ.

**For PATCH operations** — spot-check that modified files contain expected changes. Use the Gerrit files endpoint to identify what changed:

```bash
curl -s "https://${GERRIT_INSTANCE}/changes/${CHANGE_NUMBER}/revisions/${PATCHSET}/files" \
  | tail -n +2 | jq 'keys[]' -r
```

Then check a modified file exists in the image:

```bash
podman run --rm --entrypoint="" "${QUAY_REPO}:${TAG}" \
  python3 -c "import ${PYTHON_PACKAGE}; print('import OK')"
```

### Step 23: Smoke Test

Run a basic import test to ensure the patched package doesn't have import errors:

```bash
podman run --rm --entrypoint="" "${QUAY_REPO}:${TAG}" \
  python3 -c "import ${PYTHON_PACKAGE}; print('${PYTHON_PACKAGE} imported successfully')"
```

Present all verification results to the user. If any checks fail, ask whether to proceed with pushing.

---

## Phase 6 — Push and Report

### Step 24: Push to Quay

```bash
REGISTRY_AUTH_FILE="${PUSH_SECRET}" podman push "${QUAY_REPO}:${TAG}"
```

### Step 25: Create Custom Release Payload (Optional)

If `--create-release` was specified:

```bash
RELEASE_TAG="${TAG}-release"
oc adm release new \
  --from-release="${RELEASE_PULLSPEC}" \
  --to-image="${QUAY_REPO}:${RELEASE_TAG}" \
  "${OCP_COMPONENT}=${QUAY_REPO}:${TAG}" \
  -a "${PULL_SECRET}"
```

Then push the release payload:

```bash
REGISTRY_AUTH_FILE="${PUSH_SECRET}" podman push "${QUAY_REPO}:${RELEASE_TAG}"
```

### Step 26: Report Results

Print a summary:

```
Patched image built and pushed successfully.

  Image:     ${QUAY_REPO}:${TAG}
  Component: ${OCP_COMPONENT}
  Release:   ${BUILD_VERSION}
  Changes:
    - #930000 (openstack/ironic) patchset 3 — "Fix BMC credential handling"
      https://review.opendev.org/c/openstack/ironic/+/930000/3
    - #830553 (openstack/sushy) patchset 13 — "Handle Redfish session timeout"
      https://review.opendev.org/c/openstack/sushy/+/830553/13

  Verification: PASSED
```

If `--create-release` was not used, also print usage instructions:

```
To create a custom release payload with this patched component:

  oc adm release new \
    --from-release=${RELEASE_PULLSPEC} \
    --to-image=${QUAY_REPO}:${TAG}-release \
    ${OCP_COMPONENT}=${QUAY_REPO}:${TAG} \
    -a ${PULL_SECRET}

To use the custom release with openshift-install:

  openshift-install create cluster --release-image ${QUAY_REPO}:${TAG}-release
```

If `--create-release` was used:

```
Custom release payload: ${QUAY_REPO}:${RELEASE_TAG}

To create a cluster with this release:

  openshift-install create cluster --release-image ${QUAY_REPO}:${RELEASE_TAG}

To upgrade an existing cluster to this release:

  oc adm upgrade --to-image=${QUAY_REPO}:${RELEASE_TAG} --allow-explicit-upgrade --force
```
