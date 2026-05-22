# VMware Workstation MCP Tools Audit

> Auto-generated from `ZacharyZcR/vmware-mcp` server.py tool definitions (commit db28d09).
> Audit date: 2026-05-22
> Total tools: 117 (20 REST API + 54 vmrun + 43 vmcli)

## Risk Levels

| Level | Meaning | Confirmation Required? |
|-------|---------|----------------------|
| `read-only` | No state changes, safe to call anytime | No |
| `safe-write` | Changes VM state but recoverable (start, pause, snapshot create) | No (suggest snapshot before) |
| `guest-execution` | Runs inside guest OS, needs VMware Tools | Yes (show exact command) |
| `sensitive` | Modifies shared folders or devices | Yes |
| `network-sensitive` | Modifies NICs, networks, port forwards | Yes |
| `destructive` | Destroys data, can't be undone easily | Yes (double confirm) |

## REST API Tools (requires vmrest.exe on localhost:8697)

| Tool | Params (required) | Params (optional) | Risk | Needs |
|------|-------------------|-------------------|------|-------|
| `vm_list` | — | — | read-only | vmrest |
| `vm_get` | vm_id | — | read-only | vmrest |
| `vm_create` | vm_id, name | — | destructive | vmrest |
| `vm_delete` | vm_id | — | destructive | vmrest |
| `vm_update` | vm_id | cpu, memory | destructive | vmrest |
| `vm_power_get` | vm_id | — | read-only | vmrest |
| `vm_power_set` | vm_id, state | — | destructive | vmrest |
| `vm_nic_list` | vm_id | — | read-only | vmrest |
| `vm_nic_create` | vm_id, type | — | network-sensitive | vmrest |
| `vm_nic_delete` | vm_id, index | — | network-sensitive | vmrest |
| `vm_ip_get` | vm_id | — | read-only | vmrest |
| `vm_folder_list` | vm_id | — | read-only | vmrest |
| `vm_folder_create` | vm_id, folder_id, host_path | flags | sensitive | vmrest |
| `vm_folder_delete` | vm_id, folder_id | — | sensitive | vmrest |
| `network_list` | — | — | read-only | vmrest |
| `network_create` | name, type | — | network-sensitive | vmrest |
| `network_portforward_list` | vmnet | — | read-only | vmrest |
| `network_portforward_set` | vmnet, protocol, port, guest_ip, guest_port | — | network-sensitive | vmrest |
| `network_portforward_delete` | vmnet, protocol, port | — | network-sensitive | vmrest |

## VMRUN Tools (works without vmrest, needs vmrun.exe)

| Tool | Params (required) | Params (optional) | Risk | Needs |
|------|-------------------|-------------------|------|-------|
| `vmrun_list` | — | — | read-only | vmrun |
| `vmrun_start` | vm_id | gui | safe-write | vmrun |
| `vmrun_stop` | vm_id | hard | soft=safe-write, hard=destructive | vmrun |
| `vmrun_reset` | vm_id | hard | soft=destructive, hard=destructive | vmrun |
| `vmrun_suspend` | vm_id | hard | safe-write | vmrun |
| `vmrun_pause` | vm_id | — | safe-write | vmrun |
| `vmrun_unpause` | vm_id | — | safe-write | vmrun |
| `vmrun_clone` | vm_id, dest_path | clone_type, snapshot, clone_name | destructive | vmrun |
| `vmrun_upgrade` | vm_id | — | destructive | vmrun |
| `vmrun_delete` | vm_id | — | destructive | vmrun |
| `vmrun_snapshot_list` | vm_id | show_tree | read-only | vmrun |
| `vmrun_snapshot_take` | vm_id, name | — | safe-write | vmrun |
| `vmrun_snapshot_delete` | vm_id, name | delete_children | destructive | vmrun |
| `vmrun_snapshot_revert` | vm_id, name | — | destructive | vmrun |
| `vmrun_file_exists` | vm_id, path | user, password | guest-execution | Tools |
| `vmrun_dir_exists` | vm_id, path | user, password | guest-execution | Tools |
| `vmrun_ls` | vm_id, path | user, password | guest-execution | Tools |
| `vmrun_mkdir` | vm_id, path | user, password | guest-execution | Tools |
| `vmrun_rmdir` | vm_id, path | user, password | guest-execution | Tools |
| `vmrun_rm` | vm_id, path | user, password | guest-execution | Tools |
| `vmrun_rename` | vm_id, old_path, new_path | user, password | guest-execution | Tools |
| `vmrun_copy_to` | vm_id, host_path, guest_path | user, password | guest-execution | Tools |
| `vmrun_copy_from` | vm_id, guest_path, host_path | user, password | guest-execution | Tools |
| `vmrun_temp_file` | vm_id | user, password | guest-execution | Tools |
| `vmrun_run` | vm_id, program | args, no_wait, interactive, user, password | guest-execution | Tools |
| `vmrun_script` | vm_id, interpreter, script | no_wait, user, password | guest-execution | Tools |
| `vmrun_ps` | vm_id | user, password | guest-execution | Tools |
| `vmrun_kill` | vm_id, pid | user, password | guest-execution | Tools |
| `vmrun_shared_enable` | vm_id | — | sensitive | vmrun |
| `vmrun_shared_disable` | vm_id | — | sensitive | vmrun |
| `vmrun_shared_add` | vm_id, name, host_path | — | sensitive | vmrun |
| `vmrun_shared_remove` | vm_id, name | — | sensitive | vmrun |
| `vmrun_shared_set` | vm_id, name, host_path | writable | sensitive | vmrun |
| `vmrun_device_connect` | vm_id, device | — | sensitive | vmrun |
| `vmrun_device_disconnect` | vm_id, device | — | sensitive | vmrun |
| `vmrun_var_read` | vm_id, var_type, name | user, password | read-only | vmrun |
| `vmrun_var_write` | vm_id, var_type, name, value | user, password | destructive | vmrun |
| `vmrun_screenshot` | vm_id, output_path | — | safe-write | vmrun |
| `vmrun_keystrokes` | vm_id, keystrokes | — | guest-execution | vmrun |
| `vmrun_tools_install` | vm_id | — | destructive | vmrun |
| `vmrun_tools_state` | vm_id | — | read-only | vmrun |
| `vmrun_guest_ip` | vm_id | wait | read-only | vmrun |
| `vmrun_host_networks` | — | — | read-only | vmrun |
| `vmrun_portforward_list` | network | — | read-only | vmrun |
| `vmrun_portforward_set` | network, protocol, host_port, guest_ip, guest_port | description | network-sensitive | vmrun |
| `vmrun_portforward_delete` | network, protocol, host_port | — | network-sensitive | vmrun |

## VMCLI Tools (works without vmrest, needs vmcli.exe)

> 43 tools covering snapshots, guest ops, MKS/screenshots, chipset, disk, network, serial, SATA, NVMe, VProbes, power, and config.
> Full list at [SKILL.md](../SKILL.md) and `ZacharyZcR/vmware-mcp` `src/vmware_mcp/server.py` lines 143-224.

### Most relevant VMCLI tools

| Tool | Params (required) | Params (optional) | Risk | Needs |
|------|-------------------|-------------------|------|-------|
| `power_query` | vm_id | — | read-only | vmcli |
| `power_start` | vm_id | — | safe-write | vmcli |
| `power_stop` | vm_id | — | destructive | vmcli |
| `power_pause` | vm_id | — | safe-write | vmcli |
| `power_unpause` | vm_id | — | safe-write | vmcli |
| `power_reset` | vm_id | — | destructive | vmcli |
| `power_suspend` | vm_id | — | safe-write | vmcli |
| `snapshot_list` | vm_id | — | read-only | vmcli |
| `snapshot_take` | vm_id, name | — | safe-write | vmcli |
| `snapshot_revert` | vm_id, name | — | destructive | vmcli |
| `snapshot_delete` | vm_id, name | delete_children | destructive | vmcli |
| `chipset_query` | vm_id | — | read-only | vmcli |
| `disk_query` | vm_id | — | read-only | vmcli |
| `ethernet_query` | vm_id | — | read-only | vmcli |
| `mks_query` | vm_id | — | read-only | vmcli |
| `mks_screenshot` | vm_id, output_path | — | safe-write | vmcli |
| `tools_query` | vm_id | — | read-only | vmcli |
| `tools_install` | vm_id | — | destructive | vmcli |
| `guest_run` | vm_id, program | args, user, password | guest-execution | Tools |
| `guest_ls` | vm_id, path | user, password | guest-execution | Tools |
| `guest_copy_to` | vm_id, host_path, guest_path | user, password | guest-execution | Tools |
| `guest_copy_from` | vm_id, guest_path, host_path | user, password | guest-execution | Tools |

## Not supported by this MCP

| Feature | Reason |
|---------|--------|
| VM encryption password (`-vp` flag) | MCP's vmrun wrapper doesn't pass `-vp`. Workaround: start VM from GUI first. |
| VM inventory scanning (.vmx discovery) | Only REST API (`vm_list`) provides this. vmrun can only list running VMs. |
| Auto-snapshot before operations | MCP doesn't enforce this. The SKILL.md instructs the agent to suggest it. |
| VM groups / folders | Not exposed by MCP. |
