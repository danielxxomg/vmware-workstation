---
name: vmware-workstation
description: "Trigger: VMware Workstation, vmrun, control VMs, start stop snapshot guest exec. Control VMware Workstation Pro via vmware-mcp MCP. Snapshot before danger. Confirm destructive ops."
license: MIT
metadata:
  author: danielxxomg
  version: "1.0"
  verified-against: "ZacharyZcR/vmware-mcp server.py, 117 tools audited"
---

# VMware Workstation Pro

Control VMware Workstation Pro VMs through the vmware-mcp MCP server. 117 tools across vmrun, vmcli, and REST API. All destructive operations require explicit confirmation.

## When to Use

Use this skill when the user asks to:
- List, start, stop, suspend, pause, or reset VMs
- Create, list, revert, or delete snapshots
- Get a guest IP address or VMware Tools status
- Run commands or copy files to/from a guest VM
- Query CPU, memory, disk, or NIC configuration
- Capture a VM screenshot

Do NOT use for vSphere/ESXi/vCenter. This skill controls local VMware Workstation Pro only.

## Prerequisites

```bash
git clone https://github.com/ZacharyZcR/vmware-mcp.git ~/.tools/vmware-mcp
cd ~/.tools/vmware-mcp && pip install -e .
```

Entry point: `vmware-mcp`. 97 tools (vmrun + vmcli) work immediately. 20 REST API tools need `vmrest.exe` running on localhost:8697.

```bash
# First-time vmrest setup (Windows)
"C:\Program Files (x86)\VMware\VMware Workstation\vmrest.exe" -C
"C:\Program Files (x86)\VMware\VMware Workstation\vmrest.exe"
```

## Safety Rules (HARD â€” never bypass)

1. **Read-only tools run freely.** These never need confirmation: `vm_list`, `vmrun_list`, `vm_get`, `vm_power_get`, `power_query`, `vmrun_snapshot_list`, `snapshot_list`, `vmrun_tools_state`, `tools_query`, `vmrun_guest_ip`, `vm_ip_get`, `chipset_query`, `disk_query`, `ethernet_query`, `mks_query`, `vmrun_screenshot`, `vm_nic_list`, `vm_folder_list`, `network_list`, `vmrun_var_read`.

2. **Safe writes run with snapshot suggestion.** `vmrun_start`, `vmrun_suspend`, `vmrun_pause`, `vmrun_unpause`, `vmrun_snapshot_take`, `snapshot_take`. Suggest creating a snapshot before any operation that follows.

3. **Destructive ops: confirm first.** Show the exact tool call and wait for approval: `vmrun_stop`(hard:true), `vmrun_reset`(hard), `vmrun_snapshot_delete`, `vmrun_snapshot_revert`, `snapshot_delete`, `snapshot_revert`, `vm_delete`, `vmrun_delete`, `vmrun_tools_install`, `disk_create`, `disk_extend`.

4. **Guest operations: confirm + check Tools.** Before `vmrun_run`, `vmrun_script`, `vmrun_copy_to`, `guest_run` â€” verify Tools with `vmrun_tools_state`. Show the command. Wait for approval.

5. **Network/disk changes: confirm.** `vm_nic_create/delete`, `network_portforward_set/delete`, `disk_create/extend`, `vm_folder_create/delete`, `chipset_set_*`, `ethernet_purge`, `serial_purge`.

6. **Never echo secrets.** Pass `user`/`password` as parameters only. Never in chat output.

## Decision Tree

```
See VMs?                ? vm_list (all, needs vmrest) or vmrun_list (running only)
Start/suspend/pause?    ? execute, suggest snapshot
Stop gracefully?         ? vmrun_stop without hard:true, brief confirm
Hard stop/reset?         ? show call, confirm
Run in guest?            ? vmrun_tools_state ? show command ? confirm
Delete/revert snapshot?  ? show call, double confirm
Delete VM?               ? show call, double confirm, suggest final snapshot
Change hardware/network? ? STOP, confirm, suggest snapshot
```

## Common Workflows

**List VMs**: `vm_list` (all, needs vmrest). Fallback: `vmrun_list` (running only). For encrypted VMs: pass full .vmx path as vm_id.

**Power control**: `vmrun_start {vm_id}`, `vmrun_suspend {vm_id}`, `vmrun_pause {vm_id}`, `vmrun_unpause {vm_id}`, `vmrun_stop {vm_id}` (graceful).

**Snapshots**: `vmrun_snapshot_take {vm_id} "before-change"` ? `vmrun_snapshot_list {vm_id}` ? work ? `vmrun_snapshot_revert {vm_id} "before-change"` (confirm first).

**Guest ops**: `vmrun_tools_state {vm_id}` ? `vmrun_run {vm_id} program:"cmd.exe" args:"/c dir"` ? `vmrun_guest_ip {vm_id}`.

## Not Supported

- VM encryption password (`-vp` flag). Start encrypted VM from GUI first.
- Auto-snapshot enforcement. Agent must explicitly call `vmrun_snapshot_take`.
- VM groups/folders. Not exposed by MCP.

## References

- [vmware-mcp source](https://github.com/ZacharyZcR/vmware-mcp) â€” 117-tool MCP server
- [Broadcom vmrun docs](https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/workstation-pro/17-0/using-vmware-workstation-pro/using-the-vmrun-command-to-control-virtual-machines.html)
- [references/vmware-mcp-tools-audit.md](references/vmware-mcp-tools-audit.md) â€” Full tool inventory with risk levels


