# Security Policy

## Scope

This Agent Skill controls **VMware Workstation Pro** running on the local machine through the [ZacharyZcR/vmware-mcp](https://github.com/ZacharyZcR/vmware-mcp) MCP server.

## Review Before Installing

Read [skills/vmware-workstation/SKILL.md](skills/vmware-workstation/SKILL.md) before installing. This skill instructs AI agents to execute commands on your local hypervisor. Understand what operations are allowed and which require confirmation.

## Credential Safety

- **Never paste credentials in chat prompts.** Pass `user` and `password` parameters only through MCP tool arguments.
- **Never store VMware encryption passwords in this skill.** The skill does not support encrypted VM passwords (`-vp` flag). Start encrypted VMs from the VMware Workstation GUI instead.
- **vmrest credentials** (if using REST API tools) should be set as environment variables, never hardcoded in configuration files committed to version control.

## Destructive Operations

This skill enforces confirmation gates for destructive operations:

- **Double confirmation**: VM deletion, snapshot deletion, snapshot revert
- **Single confirmation**: hard stop, hard reset, guest command execution, file writes to guest, NIC/disk/network changes
- **Snapshot suggestion**: before any destructive operation, the agent is instructed to suggest creating a snapshot

These gates depend on the AI agent respecting the skill instructions. No technical enforcement exists — the skill is an instruction contract, not a permission system.

## Reporting a Vulnerability

Report security issues via:

- [GitHub Issues](https://github.com/danielxxomg/vmware-workstation/issues)
- [GitHub Security Advisories](https://github.com/danielxxomg/vmware-workstation/security/advisories)

Please include:
- Affected version
- Steps to reproduce
- Impact assessment

## Supported Versions

| Version | Supported |
|---------|-----------|
| 1.0.x   | ✅ |
