# Actual-binary MCP tool-result RED specification

This standalone generic fixture runs actual Crustly, a deterministic loopback
fake model and one real stdio MCP subprocess in a fresh loopback-only network
namespace. There is no production authorization or inference.

Cases:
- isError:true result with text must be recorded as a failed native tool outcome.
- isError:false with the same text must remain a successful tool outcome.
- No-auto-approve default control must issue zero tools/call operations and
  record the approval refusal as failed. It must not bypass the native default.

The owner explicitly permits --auto-approve ONLY in the first two standalone
cases to invoke exactly one deterministic side-effect-free fake MCP probe.
No builtin command/provider tool is requested or executed. This permission
does not apply to the callee, C2, bridge, real authority or production policy.

Evidence includes actual stdio methods/args, fake model requests and the actual
native SQLite messages.tool_log success/failure marker. This checks the native
ToolResult/record path, not JSON echo or model text guessed from an error string.
MCP tools/list schema, initialized ordering, exact invocation count, natural
native exit, child cleanup and model shutdown are prerequisites. Setup errors,
missing log/handshake or timeouts are not semantic RED. Credential env is
scrubbed; HOME/CODEX_HOME are preserved and explicit fixture dirs are used.

The fake model deliberately does not authenticate its synthetic key; custom
model M forwarding is a separately recorded component gap, never qualified here.
No HTTPS bridge, MetaClaw, HGL, scope/grant, real model/provider or deployment is
claimed. Frozen min3/R9 fixtures and published PR1 remain unchanged.

Run:
    python3 -I -B tests/mcp_tool_result.py --binary BINARY --artifacts NEW_PRIVATE_DIR

No production isError implementation before independent RED review. Native
pagination (including bounds) and the real stdio/HTTPS bridge remain required.
