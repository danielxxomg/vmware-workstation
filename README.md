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

Requires [ZacharyZcR/vmware-mcp](https://github.com/ZacharyZcR/vmware-mcp) MCP server. Full setup in [skills/vmware-workstation/README.md](skills/vmware-workstation/README.md).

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

## What's inside

```
├── README.md                          ← this file
├── LICENSE
└── skills/
    └── vmware-workstation/
        ├── SKILL.md                   ← agent instruction contract
        └── README.md                  ← human setup guide
```

## License

MIT © [gentleman-programming](https://github.com/gentleman-programming)
