# Changelog

## v1.0.0 — 2026-05-22

### Initial public release

- Agent Skill for VMware Workstation Pro control via [ZacharyZcR/vmware-mcp](https://github.com/ZacharyZcR/vmware-mcp) MCP server
- 117 tools audited and verified against real MCP (`vmware-mcp-tools-audit.md`)
- Confirmation-gated destructive operations: double confirm for delete/revert, single confirm for stop/guest exec
- Snapshot-before-danger instruction pattern
- Read-only tools run freely without confirmation
- Compatible with Claude Code and OpenCode
- Installable via `npx skills add danielxxomg/vmware-workstation`
- Structure follows top skills.sh patterns: single SKILL.md + references/
