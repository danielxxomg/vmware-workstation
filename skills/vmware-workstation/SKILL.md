---
name: vmware-workstation
description: "Trigger: VMware Workstation, vmrun, control VMs, start VM, stop VM, snapshot, guest exec, copy to VM. Control VMware Workstation Pro VMs via vmware-mcp MCP. Snapshot before danger. Confirm destructive ops."
license: MIT
metadata:
  author: gentleman-programming
  version: "1.0"
---

## When to Use

Use this skill when the user asks to:
- List, start, stop, suspend, reset, or pause VMware Workstation VMs
- Create, list, revert, or delete VM snapshots
- Get a guest VM's IP address
- Run commands or scripts inside a guest VM
- Copy files to or from a guest VM
- Query VM power state, tools status, or hardware config
- Inspect VM CPUs, memory, disks, NICs, or shared folders
- Capture a VM screenshot

Do NOT use for vSphere/ESXi/vCenter (use `vmware-aiops` or `vmware-monitor`).

## Prerequisites

This skill requires **ZacharyZcR/vmware-mcp** installed as an MCP server.

```bash
git clone https://github.com/ZacharyZcR/vmware-mcp.git ~/.tools/vmware-mcp
cd ~/.tools/vmware-mcp
pip install -e .
```

Verify the MCP server is available in the agent's MCP configuration. In OpenCode, add:

```jsonc
{
  "mcp": {
    "vmware": {
      "type": "local",
      "command": ["python", "-m", "vmware_mcp.server"],
      "enabled": true
    }
  }
}
```

The vmrun.exe and vmcli.exe tools work immediately. REST API tools (`vm_list`, `vm_get`) require `vmrest.exe` running on localhost:8697 with credentials in env vars `VMWARE_USERNAME` and `VMWARE_PASSWORD`.

## Hard Safety Rules

**These rules CANNOT be bypassed.**

1. **Confirm before destruction.** Before `vmrun_stop` (hard), `vmrun_reset` (hard), `vmrun_snapshot_delete`, `vmrun_snapshot_revert`, `vm_delete`, `vm_nic_delete`, `disk_create`, `disk_extend`, `ethernet_purge`, `serial_purge`, `sata_purge`, or `nvme_purge` — show the exact command and ask for explicit confirmation.
2. **Snapshot before danger.** Before any destructive operation or guest command execution, suggest creating a snapshot. Use `vmrun_snapshot_take` with a descriptive name like `before-{action}-{timestamp}`.
3. **Prefer soft stop.** Use `vmrun_stop` without `hard: true` for graceful shutdown. Only use hard stop when the VM is unresponsive.
4. **Check Tools first.** Before guest operations (`vmrun_run`, `vmrun_copy_to`, `guest_run`), verify VMware Tools are running with `vmrun_tools_state`.
5. **Never share secrets.** Never include VM encryption passwords, guest credentials, or host paths in skill output. Pass them as tool parameters only when the operation requires them.
6. **No network or disk changes without approval.** Adding/removing NICs, changing port forwards, creating/extending disks, or modifying shared folders requires explicit user confirmation.

## Safe Operations (no confirmation needed)

These are always safe and can run without asking:

| Tool | Purpose |
|------|---------|
| `vmrun_list` | List running VMs |
| `vm_list` | List all VMs (needs vmrest) |
| `vmrun_snapshot_list` | List snapshots |
| `vmrun_tools_state` | Check VMware Tools |
| `vmrun_guest_ip` | Get guest IP |
| `vm_power_get` / `power_query` | Query power state |
| `vm_get` | Get VM config details |
| `chipset_query` | Query CPU/memory |
| `disk_query` / `ethernet_query` | Query hardware |
| `mks_query` | Query display state |

## Decision Tree

```
User asks to see VMs?           → vm_list (all) or vmrun_list (running only)
User asks to start/stop/suspend? → show plan, confirm if destructive, then execute
User asks to run in guest?       → check Tools first, then vmrun_run
User asks to change hardware?    → STOP, ask confirmation, suggest snapshot
User asks to delete/revert snap? → STOP, ask confirmation twice
```

## Common Workflows

### List and inspect VMs

```
→ vm_list              (all VMs, needs vmrest)
→ vm_get {vm_id}       (details for one VM)
→ vm_power_get {vm_id} (check if running)
```

### Safe VM control

```
→ vmrun_start {vm_id} gui:false          (headless start)
→ vmrun_suspend {vm_id}                  (pause to disk)
→ vmrun_stop {vm_id} hard:false          (graceful shutdown)
```

### Snapshot workflow

```
→ vmrun_snapshot_take {vm_id} "before-change"
→ vmrun_snapshot_list {vm_id}
→ vmrun_snapshot_revert {vm_id} "before-change"   ← CONFIRM FIRST
```

### Guest operations

```
→ vmrun_tools_state {vm_id}              (verify Tools running)
→ vmrun_run {vm_id} program:"cmd.exe" args:"/c dir"
→ vmrun_copy_to {vm_id} host_path:"C:\file.txt" guest_path:"C:\file.txt"
→ vmrun_guest_ip {vm_id}
```

## Troubleshooting

- **"A password is required"**: The VM is encrypted. Start it via VMware GUI first, or remove encryption from VM Settings.
- **Guest operations fail**: VMware Tools must be installed and running in the guest. Check with `vmrun_tools_state`.
- **REST API tools return errors**: `vmrest.exe` may not be running. Start it: `"C:\Program Files (x86)\VMware\VMware Workstation\vmrest.exe"`.
- **VM not found by ID**: Try passing the full `.vmx` path as `vm_id`. IDs only work when vmrest is running.

## References

- [ZacharyZcR/vmware-mcp](https://github.com/ZacharyZcR/vmware-mcp) — MCP server source and tool list
- [Broadcom vmrun docs](https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/workstation-pro/17-0/using-vmware-workstation-pro/using-the-vmrun-command-to-control-virtual-machines.html) — Official vmrun reference
