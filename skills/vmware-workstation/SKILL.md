---
name: vmware-workstation
description: "Trigger: VMware Workstation, vmrun, control VMs, start stop snapshot guest exec. Control VMware Workstation Pro via vmware-mcp MCP (117 tools). Snapshot before danger. Confirm destructive ops."
license: MIT
metadata:
  author: gentleman-programming
  version: "1.0"
  verified-against: "ZacharyZcR/vmware-mcp server.py — 117 tools audited 2026-05-22"
---

## When to Use

This skill activates when the user asks to interact with VMware Workstation Pro VMs.

**Triggers**: list VMs, start VM, stop VM, suspend VM, restart VM, snapshot, revert snapshot, guest IP, run command in VM, copy file to VM, VMware Tools status, VM power state, screenshot VM.

**Do NOT use for**: vSphere/ESXi/vCenter (use vmware-aiops), networking-only (vmware-nsx), storage-only (vmware-storage).

## Prerequisites

MCP server: ZacharyZcR/vmware-mcp must be installed.

```bash
git clone https://github.com/ZacharyZcR/vmware-mcp.git ~/.tools/vmware-mcp
cd ~/.tools/vmware-mcp && pip install -e .
```

Entry point after install: `vmware-mcp`.

**OpenCode config**:
```json
{"mcp":{"vmware":{"type":"local","command":["vmware-mcp"],"enabled":true}}}
```

**Claude Code**:
```bash
claude mcp add vmware-mcp -- vmware-mcp
```

**Without vmrest**: 97 tools (vmrun + vmcli) work immediately.
**With vmrest running**: 117 tools total (+20 REST API tools). Start it:
```bash
"C:\Program Files (x86)\VMware\VMware Workstation\vmrest.exe" -C   # config
"C:\Program Files (x86)\VMware\VMware Workstation\vmrest.exe"      # start
```

## Hard Safety Rules

1. **Confirm destruction.** Before: vm_delete, vmrun_delete, vmrun_stop(hard), vmrun_reset(hard), vmrun_snapshot_delete, vmrun_snapshot_revert, snapshot_delete, snapshot_revert, vmrun_kill, guest_kill, vmrun_tools_install, disk_create, disk_extend, chipset_set_*, ethernet_purge, serial_purge, sata_purge, nvme_purge, vm_folder_delete, network_portforward_delete — show the exact call and ask.

2. **Confirm guest execution.** Before vmrun_run, vmrun_script, guest_run — show program + args. Guest ops need user/password for Windows guests with authentication.

3. **Snapshot before danger.** Suggest vmrun_snapshot_take(vm_id, "before-{action}") before destructive ops.

4. **Prefer soft stop.** Use vmrun_stop(vm_id) without hard:true. Only hard:true when unresponsive.

5. **Check Tools first.** Always vmrun_tools_state(vm_id) before vmrun_run, vmrun_copy_to, guest_run, etc.

6. **Never leak secrets.** Pass user/password only as tool params. Never echo in chat.

## Read-Only Tools (no confirmation needed)

| Tool | Source | What |
|------|--------|------|
| vm_list | REST | All VMs (needs vmrest) |
| vmrun_list | vmrun | Running VMs only |
| vm_get | REST | VM config |
| vm_power_get | REST | Power state |
| power_query | vmcli | Power state |
| vmrun_snapshot_list | vmrun | Snapshots |
| snapshot_list | vmcli | Snapshots |
| vmrun_tools_state | vmrun | Tools status |
| tools_query | vmcli | Tools status |
| vmrun_guest_ip | vmrun | Guest IP |
| vm_ip_get | REST | Guest IP (needs vmrest) |
| chipset_query | vmcli | CPU/memory |
| disk_query | vmcli | Disks |
| ethernet_query | vmcli | NICs |
| mks_query | vmcli | Display |
| vm_nic_list | REST | NICs (needs vmrest) |
| vm_folder_list | REST | Shared folders (needs vmrest) |
| network_list | REST | Networks (needs vmrest) |
| vmrun_screenshot | vmrun | Screenshot |

## Safe Write (no confirmation, suggest snapshot)

vmrun_start, vmrun_suspend, vmrun_pause, vmrun_unpause, vmrun_snapshot_take, snapshot_take.

## Destructive (MUST confirm)

| Tool | What | Level |
|------|------|:-----:|
| vmrun_stop(hard:true) | Force off | Confirm |
| vmrun_stop(hard:false) | Graceful shutdown | Brief confirm |
| vmrun_reset | Reboot | Confirm |
| power_stop, power_reset | vmcli stop/reset | Confirm |
| vmrun_snapshot_revert | Revert snap | Double confirm |
| snapshot_revert | Revert (vmcli) | Double confirm |
| vmrun_snapshot_delete | Delete snap | Double confirm |
| snapshot_delete | Delete (vmcli) | Double confirm |
| vm_delete, vmrun_delete | Delete VM | Double confirm |
| vmrun_run, guest_run | Guest exec | Confirm |
| vmrun_kill, guest_kill | Kill process | Confirm |
| vmrun_copy_to | Write to guest | Confirm |
| vm_nic_create/delete | Modify NICs | Confirm |
| disk_create/extend | Modify disks | Confirm |
| vm_folder_create/delete | Shared folders | Confirm |
| network_portforward_set/delete | Port forwards | Confirm |

## Common Workflows

### List and inspect
```
vm_list → all VMs [{id, path}]. Use id as vm_id for subsequent calls.
Fallback (no vmrest): vmrun_list → only running VMs.
Fallback (encrypted VM): pass full .vmx path as vm_id.
```

### Power control
```
vmrun_start {vm_id}            # headless by default
vmrun_suspend {vm_id}          # save to disk
vmrun_pause {vm_id}            # pause execution
vmrun_unpause {vm_id}          # resume
vmrun_stop {vm_id}             # graceful shutdown (no hard:true)
```

### Snapshot safety net
```
vmrun_snapshot_take {vm_id} "before-change"
vmrun_snapshot_list {vm_id}
... do work ...
vmrun_snapshot_revert {vm_id} "before-change"   ← CONFIRM
```

### Guest ops (Tools required)
```
vmrun_tools_state {vm_id}     → verify installed + running
vmrun_run {vm_id} program:"cmd.exe" args:"/c dir"
vmrun_copy_to {vm_id} host_path:"C:\file.txt" guest_path:"C:\file.txt"
vmrun_guest_ip {vm_id}        → IP if Tools running
```

## Decision Tree
```
See VMs?        → vm_list (all) or vmrun_list (running)
Start/stop?     → show plan, confirm if destructive
Run in guest?   → tools_state first, then confirm command
Change hardware? → STOP, confirm, suggest snapshot
Delete/revert?  → STOP, double confirm
```

## Not Supported
- VM encryption password (-vp flag): start VM from GUI first
- Auto-snapshot: must be requested explicitly via vmrun_snapshot_take
- VM groups/folders: not exposed by MCP

## Verified Against
All tool names verified against ZacharyZcR/vmware-mcp server.py (commit db28d09).
Full audit: docs/mcp-tools-audit.md

## References
- [vmware-mcp source](https://github.com/ZacharyZcR/vmware-mcp) — MCP server, 117 tools
- [vmrun docs](https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/workstation-pro/17-0/using-vmware-workstation-pro/using-the-vmrun-command-to-control-virtual-machines.html) — Official reference
- [docs/mcp-tools-audit.md](docs/mcp-tools-audit.md) — Full tool inventory with risk levels
