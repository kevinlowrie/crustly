# Actual-binary MCP paginated discovery regression

Run with a real Crustly binary:
    python3 -I -B tests/mcp_pagination.py --binary BINARY --artifacts NEW_PRIVATE_DIR

A real stdio server returns two canonical tools in two tools/list pages. The
actual binary must send the opaque nextCursor back as params.cursor exactly
once and advertise both tools in its real request to a deterministic fake
loopback model. The control returns the same tools in a single page.

Both cases require initialized before discovery and a successful fake completion.
Missing setup, unreached handshake, timeout or incomplete cleanup is a fixture
error, never semantic RED. No tool invocation or auto-approval occurs here.
HOME/CODEX_HOME remain unchanged; credential env is scrubbed, explicit private
fixture dirs and a fresh loopback-only namespace prevent external provider calls.
The frozen published startup helper is imported by relative path unchanged.

This is a native-client discovery component regression. It proves no HTTP bridge,
gateway authorization, task admission, MetaClaw/caller-callee composition, tool
invocation, provider connection or deployment. It does not implement pagination.
