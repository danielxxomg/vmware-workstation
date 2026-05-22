# vmware-workstation

[![Install on skills.sh](https://img.shields.io/badge/skills.sh-install-00ADD8?style=flat&logo=skillshare&logoColor=white)](https://skills.sh/gentleman-programming/vmware-workstation)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform: Windows](https://img.shields.io/badge/platform-Windows%2011-0078D6?logo=windows)](https://www.microsoft.com/windows)

**Agent Skill: VMware Workstation Pro control for AI coding agents.**

Gives Claude Code and OpenCode safe, confirmation-gated access to VMware Workstation Pro VMs — list, start, stop, snapshot, guest exec, file copy, and more.

## Quick Install

```bash
npx skills add gentleman-programming/vmware-workstation
```

Then install the MCP backend:

```bash
git clone https://github.com/ZacharyZcR/vmware-mcp.git ~/.tools/vmware-mcp
cd ~/.tools/vmware-mcp && pip install -e .
```

Add to OpenCode (`opencode.json`):

```json
{"mcp":{"vmware":{"type":"local","command":["vmware-mcp"],"enabled":true}}}
```

Or Claude Code:
```bash
claude mcp add vmware-mcp -- vmware-mcp
```

**97 tools work immediately** (vmrun + vmcli). For all 117, start `vmrest.exe` on localhost:8697.

## Requirements

| Component | Version |
|-----------|---------|
| VMware Workstation Pro | 17+ |
| Python | 3.10+ |
| vmrun.exe / vmcli.exe | Bundled |
| vmrest.exe (REST API) | Bundled |

## Example

```
> list my VMs
→ vm_list → found: Windows 11 x64, Ubuntu 24.04

> start the Ubuntu VM headless
→ vmrun_start ubuntu gui:false → started

> create a snapshot called before-update on Windows 11
→ vmrun_snapshot_take "windows-11" "before-update" → OK

> run 'systemctl status nginx' in Ubuntu
→ checking VMware Tools... OK
→ vmrun_run ubuntu program:"/bin/bash" args:"-c 'systemctl status nginx'"
→ active (running)
```

## Verified against real MCP

All tool names and parameters verified against [ZacharyZcR/vmware-mcp](https://github.com/ZacharyZcR/vmware-mcp) `server.py` — 117 tools audited. Full inventory: [skills/vmware-workstation/references/mcp-tools-audit.md](skills/vmware-workstation/references/mcp-tools-audit.md).

| Audit finding | Status |
|---------------|--------|
| All tool names match real MCP | ✅ 117/117 |
| Risk levels verified per tool | ✅ |
| Guest exec requires VMware Tools check | ✅ Documented |
| Destructive ops require confirmation | ✅ Double-confirm for delete/revert |

## What's inside

```
├── README.md
├── LICENSE
└── skills/
    └── vmware-workstation/
        ├── SKILL.md                   ← agent instruction contract
        └── references/
            └── mcp-tools-audit.md     ← 117-tool inventory with risk levels
```

## License

MIT © [gentleman-programming](https://github.com/gentleman-programming)
