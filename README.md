# Ivan Plankin

I build and harden Rust systems where AI agents meet stateful protocols.
The hard part starts after the demo: dependencies change, state becomes
partial, and recovery still has to work.

## Selected work

- **[telegram-personal-mcp](https://github.com/Stranmor/telegram-personal-mcp)** —
  lets an MCP host recover exact Telegram context, move attachments through a
  local workspace, and prepare replies behind human approval.
- **[terminal-interop](https://github.com/Stranmor/terminal-interop)** — opens
  files produced by agents in the current terminal—over SSH or inside
  multiplexers—and returns control to the caller.
- **[hermes-tdata](https://github.com/Stranmor/hermes-tdata)** — reads authorized
  local Telegram Desktop `tdata` and converts it to `grammers` session data
  without Qt or C++ dependencies. It reads local files only and includes no
  network client.
- **[d2-mcp-rs](https://github.com/Stranmor/d2-mcp-rs)** — renders and validates
  D2 diagrams through a bounded MCP server without exposing a pass-through
  shell command.

## Selected merged upstream contributions

- **OpenTUI** — contributed fixes for transparent-background rendering and
  shifted-uppercase keyboard input
  ([#478](https://github.com/anomalyco/opentui/pull/478),
  [#487](https://github.com/anomalyco/opentui/pull/487)).
- **oh-my-openagent** — added `file://` prompt URI support
  ([#2262](https://github.com/code-yeongyu/oh-my-openagent/pull/2262)).
- **Antigravity Manager** — kept older configs readable after a schema change
  and made the Claude mapper honor client-supplied `max_tokens`
  ([#772](https://github.com/lbjlaq/Antigravity-Manager/pull/772),
  [#843](https://github.com/lbjlaq/Antigravity-Manager/pull/843)).

I help teams and open-source maintainers design, repair, and harden AI
infrastructure around partial state, recovery, and protocol edge cases.
Contact me via
[stranmor.com](https://stranmor.com/).
