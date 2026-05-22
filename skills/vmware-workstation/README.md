# vmware-workstation

[![Install on skills.sh](https://img.shields.io/badge/skills.sh-install-00ADD8?style=flat&logo=skillshare&logoColor=white)](https://skills.sh/gentleman-programming/vmware-workstation)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform: Windows](https://img.shields.io/badge/platform-Windows%2011-0078D6?logo=windows)](https://www.microsoft.com/windows)

**Agent Skill for VMware Workstation Pro** — safe, confirmation-gated VM control via Claude Code and OpenCode.

## What it does

Gives AI coding agents safe, structured access to VMware Workstation Pro VMs through the [ZacharyZcR/vmware-mcp](https://github.com/ZacharyZcR/vmware-mcp) MCP server. The skill enforces:

- ✅ **Safe by default**: listing, inspecting, querying — always allowed
- ⚠️ **Confirmation-gated**: stop, revert, delete, hardware changes — must ask first
- 🛡️ **Snapshot-before-danger**: suggests snapshots before destructive operations
- 🔧 **Guest operations**: run commands, copy files, get IP (when VMware Tools is active)

## Install

```bash
npx skills add gentleman-programming/vmware-workstation
```

Then install the MCP backend:

```bash
git clone https://github.com/ZacharyZcR/vmware-mcp.git ~/.tools/vmware-mcp
cd ~/.tools/vmware-mcp && pip install -e .
```

And add to your OpenCode or Claude Code config:

```jsonc
{
  "mcp": {
    "vmware": {
      "type": "local",
      "command": ["vmware-mcp"],
      "enabled": true
    }
  }
}
```

**Claude Code**:
```bash
claude mcp add vmware-mcp -- vmware-mcp
```

## Requirements

| Component | Version |
|-----------|---------|
| VMware Workstation Pro | 17+ |
| Python | 3.10+ |
| vmrest.exe (for REST API tools) | Bundled with Workstation |
| vmrun.exe / vmcli.exe | Bundled with Workstation |

## Example prompts

```
"list my VMs"
"start the Ubuntu VM headless"
"create a snapshot called before-update on Windows 11"
"what's the IP of the dev VM?"
"run 'systemctl status nginx' in the Ubuntu VM"
"copy deploy.sh to the VM's /tmp directory"
```

## Security model

| Operation | Requires confirmation? |
|-----------|----------------------|
| List VMs, snapshots, power state | No |
| Start, suspend, pause | No |
| Create snapshot | No |
| Graceful stop (soft) | Yes |
| Hard stop, hard reset | Yes |
| Revert/delete snapshot | Yes |
| Run commands in guest | Yes |
| Modify network, disks, NICs | Yes |
| Delete VM | Yes |

## License

MIT — see [LICENSE](LICENSE) file.

## Credits

- MCP backend: [ZacharyZcR/vmware-mcp](https://github.com/ZacharyZcR/vmware-mcp)
- Skill format: inspired by [zw008/VMware-AIops](https://github.com/zw008/VMware-AIops)
- Tool audit: [docs/mcp-tools-audit.md](../../docs/mcp-tools-audit.md) — 117 tools verified against real MCP
