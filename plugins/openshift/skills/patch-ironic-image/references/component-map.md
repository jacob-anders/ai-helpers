# Ironic Component Map

Mapping from OpenStack project names and Python package names to OCP release payload component tags.

## Mapping Table

| OpenStack Project | Python Package | OCP Component | Notes |
|---|---|---|---|
| `openstack/ironic` | `ironic` | `ironic` | Main Ironic service |
| `openstack/ironic-python-agent` | `ironic_python_agent` | `ironic-agent` | IPA ramdisk agent |
| `openstack/ironic-lib` | `ironic_lib` | `ironic` | Shared library, installed in ironic |
| `openstack/sushy` | `sushy` | `ironic` | Redfish library used by ironic |
| `openstack/ironic-inspector` | `ironic_inspector` | `ironic` | Inspector runs inside ironic container |
| `openstack/metalsmith` | `metalsmith` | `ironic` | Provisioning library |

## Auto-detection Algorithm

1. Fetch the diff content from the Gerrit change (or read local patch file)
2. Extract file paths from `diff --git a/{path} b/{path}` lines
3. The top-level directory in each path is the Python package name (e.g., `ironic/conductor/manager.py` -> package `ironic`)
4. Map the Python package name to the OpenStack project using the table above
5. Map the OpenStack project to the OCP component

If the Gerrit API was queried, the `project` field in the response (e.g., `openstack/ironic`) can also be used directly for lookup.

## Discovering Components in a Release

To find ironic-related component tags in an OCP release:

```bash
oc adm release info <release-pullspec> -a <pull-secret> | grep -i ironic
```

To get the full pullspec for a specific component:

```bash
oc adm release info <release-pullspec> --image-for=ironic -a <pull-secret>
```

## Extending This Map

When adding support for a new Python-based component:

1. Identify the OpenStack project name (e.g., `openstack/new-project`)
2. Identify the Python package name used in imports (check `setup.cfg` or `setup.py` in the project)
3. Find the OCP component tag that contains this package (use the discovery commands above)
4. Add a row to the mapping table
