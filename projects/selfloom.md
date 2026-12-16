# selfloom — local-first MCP memory server in Rust

**Repo:** [vvvvvivekkk/selfloom](https://github.com/vvvvvivekkk/selfloom) · **Last commit:** Oct 2026 · **Tier:** Strong small systems project

## Intro
One small Rust binary (`loom`, ~1.8 MB release) that gives Claude Desktop, Claude Code, Cursor, Zed or any MCP client a shared, persistent memory: plain markdown files, every write a git commit, searched with SQLite FTS5, exposed over the Model Context Protocol. Point two AI tools at the same vault and what one learns, the other knows.

## Tech stack
Rust (~1,100 lines: `cli.rs`, `vault.rs`, `memory.rs`, `index.rs`, `mcp.rs`), bundled SQLite FTS5, git, JSON-RPC over stdio (hand-written MCP server), launchd plist and systemd unit installers, example configs for Claude Desktop and Claude Code plus a `CLAUDE.md` nudge snippet.

## Architecture
Vault layout: `namespaces/<ns>/{facts,rules,incidents,skills}/*.md` with YAML frontmatter, `.selfloom/config.toml`, `.selfloom/index.sqlite`. CLI: `init`, `write`, `search`, `serve`. MCP tools: `search`, `read_memory`, `write_memory`, `list_namespaces`. Each write → markdown file → git commit → FTS5 index update.

## Strengths
- Tiny, dependency-free, local-first, human-readable and versioned: the same philosophy as [LLM Wiki V3](llm-wiki-v3.md) in a shippable form.
- Implements the MCP protocol directly instead of using an SDK.

## Limitations
Keyword search only (FTS5, no embeddings); no tests in the repo; no conflict handling if two clients write at once; distribution (Homebrew, `cargo install`) not done yet.

## Real brief
"Wrote selfloom, a 1.8 MB Rust MCP server that gives Claude Desktop/Code and other MCP clients a shared local memory stored as git-versioned markdown with SQLite FTS5 search, implementing the MCP JSON-RPC protocol by hand."
**Pairing tip:** present selfloom and LLM Wiki V3 together: one is the principled research design, the other the minimal shippable tool.
