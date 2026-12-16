# Claude Video Editor — agentic short-form video pipeline

**Repo:** [vvvvvivekkk/claude-video_editor](https://github.com/vvvvvivekkk/claude-video_editor) · **Last commit:** Oct 2026 · **Tier:** Interesting agent-workflow project

## Intro
Raw talking-head video in, finished Reel/Short out. Claude Code authors the cuts, ffmpeg renders, Claude authors motion graphics (HyperFrames), ffmpeg composites, and captions are burned in.

## Pipeline
0. Optional reference reel and frame sampling so Claude can "see" the footage
1. **Cut:** transcribe → Claude writes `cuts.json` → ffmpeg renders `edited-master.mp4`
2. **Motion (optional):** HyperFrames overlay with style blocks, named motion moves, transcript-anchored timing and safe zones
3. **Caption:** TikTok-style burned-in captions

Implemented as Claude Code sub-agents in `.claude/agents/` (editor, beat-syncer, broll-curator, focus-director, motion-director, sound-designer, reviewer) and slash commands in `.claude/commands/` (brief, cuts, beats, broll, caption, color, music, punch, export…), plus Node scripts.

## Strengths
A practical multi-agent workflow with a reviewer agent; uses deterministic tools (ffmpeg) for rendering and the LLM only for decisions.

## Limitations
The motion stage is adapted from a third-party guide (credited in the README). It needs Claude Code to run, so it's not a standalone app; no measurement of edit quality or time saved.

## Real brief
"Designed a Claude Code multi-agent pipeline (editor, beat-sync, b-roll, motion, sound, reviewer agents) that turns raw talking-head footage into captioned short-form videos with ffmpeg."
