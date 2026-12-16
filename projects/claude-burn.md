# Claude Burn — Chrome extension for claude.ai

**Repo:** [vvvvvivekkk/claude-burn](https://github.com/vvvvvivekkk/claude-burn) · **Last commit:** Oct 2026 · **Tier:** Fun, technically interesting side project

## Intro
A Manifest V3 Chrome extension that adds a Colab-style runner bar (elapsed time, token count, tokens/sec, shimmer on each streaming delta), a floating character that reacts to Claude's state (idle, thinking, streaming, tool use, done), and a session-total ticker. No API keys; nothing leaves the browser.

## How it works
`injected/fetch-tap.js` wraps `fetch` in the page to read the server-sent-event stream → `content/bridge.js` relays events → `overlay/overlay.js` drives the runner bar and `character.js` with an SVG engine or an optional Live2D engine → `background/sw.js` keeps session totals → `options/popup` toggles features.

## Strengths
Real browser-extension engineering: page-context injection, SSE parsing, message passing across extension contexts, pluggable render engines.

## Limitations
Depends on claude.ai's private stream format, so any site change can break it. Token counts are estimates.

## Real brief
"Built a Manifest V3 extension that taps claude.ai's streaming responses in-page to show live tokens/sec, elapsed time and session usage, with an animated reactive overlay."
