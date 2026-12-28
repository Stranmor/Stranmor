# Ivan Plankin

Principal Systems & AI Infrastructure Engineer building fault-tolerant agent runtimes, durable execution primitives, and stateful protocol boundaries in **Rust**, **TypeScript**, and **PostgreSQL**.

Most agent demos fail at the same boundary: exclusive sessions collide, processes hang mid-mutation, partial writes leave ambiguous state, and retries corrupt external systems. My work focuses on deterministic recovery, fail-closed transport supervision, and reproducible chaos verification.

## Flagship Open-Source Systems

| Repository | Stack | Focus & Guarantees |
| --- | --- | --- |
| [**mcp-stdio-supervisor**](https://github.com/Stranmor/mcp-stdio-supervisor) | Rust&nbsp;·&nbsp;Tokio | Multi-client Unix-socket broker & loopback Streamable HTTP facade for stateful MCP servers; non-blocking `RwLock` control-plane cache, fail-closed `readOnlyHint` replay, `/proc`-verified daemon recycling, `zeroize` secret isolation. |
| [**durable-effects**](https://github.com/Stranmor/durable-effects) | TS&nbsp;·&nbsp;PostgreSQL | Two-phase external effects gateway with lease-guarded readback-first reconciliation, attempt fencing, cronless epoch-fenced scheduler, L4 HTTP/2 failover proxy, and 1,500-day deterministic chaos simulator (DST). |
| [**telegram-personal-mcp**](https://github.com/Stranmor/telegram-personal-mcp) | Rust&nbsp;·&nbsp;MTProto | Bounded personal-account Telegram MCP server with SHA-256 attachment caching, persistent SQLite send ledger, and human-approved mutation gates. |
| [**hermes-tdata**](https://github.com/Stranmor/hermes-tdata) | Rust&nbsp;·&nbsp;[crates.io](https://crates.io/crates/hermes-tdata) | Pure Rust parser for local Telegram Desktop `tdata` storage with `grammers` session conversion; zero C++/Qt dependencies, offline-only. |
| [**terminal-interop**](https://github.com/Stranmor/terminal-interop) | Rust&nbsp;·&nbsp;TUI&nbsp;·&nbsp;SSH | Neutral contracts and reference tooling for same-terminal artifact handoff, live capability negotiation, and TUI-safe previews across SSH and multiplexers. |
| [**d2-mcp-rs**](https://github.com/Stranmor/d2-mcp-rs) | Rust&nbsp;·&nbsp;MCP | Hardened MCP server for validating, formatting, and bounded rendering of D2 diagrams without shell pass-through or symlink/local-import escapes. |

**Additional open-source tooling:** [opencode-mem](https://github.com/Stranmor/opencode-mem) (PostgreSQL + `pgvector` hybrid memory MCP) · [codex-secret-handoff-mcp](https://github.com/Stranmor/codex-secret-handoff-mcp) (blind local secret handoff MCP) · [media-studio](https://github.com/Stranmor/media-studio) (Rust + KDE Dolphin `systemd` user-service media converter) · [local-archive-firefox](https://github.com/Stranmor/local-archive-firefox) (Rust/WASM Firefox local Telegram exporter).

## Selected Merged Upstream Contributions

- [**anomalyco/opentui**](https://github.com/anomalyco/opentui) — Fixed transparent-background rendering and shifted-uppercase keyboard input handling ([#478](https://github.com/anomalyco/opentui/pull/478), [#487](https://github.com/anomalyco/opentui/pull/487)).
- [**code-yeongyu/oh-my-openagent**](https://github.com/code-yeongyu/oh-my-openagent) — Added `file://` prompt URI support ([#2262](https://github.com/code-yeongyu/oh-my-openagent/pull/2262)).
- [**lbjlaq/Antigravity-Manager**](https://github.com/lbjlaq/Antigravity-Manager) — Preserved backward config compatibility across schema changes and honored client-supplied `max_tokens` in the Claude mapper ([#772](https://github.com/lbjlaq/Antigravity-Manager/pull/772), [#843](https://github.com/lbjlaq/Antigravity-Manager/pull/843)).

## Contact

Architecture notes, production systems, and direct contact at [**stranmor.com**](https://stranmor.com/) · [Telegram](https://t.me/Stranmor) · `stranmor@gmail.com`.
