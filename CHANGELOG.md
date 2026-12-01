# Changelog

All notable changes to this project will be documented in this file.

## [0.0.2] - 2026-12-01

### Changed
- Migrate to MCP Python SDK 2: `FastMCP` (from `mcp.server.fastmcp`, removed in 2.x) replaced with `MCPServer` from `mcp.server.mcpserver`; server is now constructed with `version=VERSION` so initialize reports this package's version. Tool decorators (`@mcp.tool()`) and the stdio `mcp.run(transport="stdio")` entrypoint are unchanged.
- Require `mcp>=2,<3` (previously `mcp>=1.0,<2`).

## [0.0.1] - 2025-12-22

### Added
- Initial release of Yandex Mail MCP Server
- List folders with decoded Russian names (IMAP UTF-7)
- Search emails with IMAP queries (FROM, SUBJECT, UNSEEN, etc.)
- Cyrillic/UTF-8 search support
- Read email content (text/HTML body)
- Download attachments to disk
- Send emails (plain text or HTML)
- Move emails between folders
- Delete emails (move to Trash)
- Behavioral tests with pytest

### Documentation
- README with installation and usage instructions
- Claude Desktop setup guide (CLAUDE_DESKTOP.md)
- Example environment configuration (.env.example)
