# Mark Lee

Data and agent engineer in Taiwan. I build memory and harness tooling for coding
agents and write about what works and what breaks at
[blog.mklee.org](https://blog.mklee.org).

## Maintaining

**[openclaw-workspace-template](https://github.com/kindomLee/openclaw-workspace-template)**:
a workspace template that gives coding agents persistent memory, a
self-improvement loop and scheduled maintenance. It runs with Claude Code
(default), OpenClaw, or the Codex CLI in interactive mode, and is extracted from
the workspace my own agent works in every day.

- Hybrid memory search: BM25 with jieba tokenization for Chinese, recency decay
  and entry-type boosts, plus an optional local dense + rerank stage
- Cron → flag → session hook pipeline: background checks never wake the model;
  the next session picks up what they found
- Self-improvement: corrections and errors are logged, and the ones that recur
  are promoted into rules
- Cross-repo dispatch: hand a task to another repository with `claude -p`,
  under that repository's own instructions and hooks
- End-to-end smoke test of every job, hook and installer, run in CI on Ubuntu
  and macOS

First release March 2026, latest
[v3.1.0](https://github.com/kindomLee/openclaw-workspace-template/releases).
MIT licensed; [contributions welcome](https://github.com/kindomLee/openclaw-workspace-template/blob/main/CONTRIBUTING.md).

## Upstream

- **openclaw/openclaw**: reported that ACP-bound threads swallowed `/acp`
  management commands ([#66298](https://github.com/openclaw/openclaw/issues/66298))
  and proposed a fix in [#66407](https://github.com/openclaw/openclaw/pull/66407).
  The maintainers shipped the fix in v2026.4.25, crediting the report in the
  changelog.

## Writing

Selected posts on agent memory and tooling. They are written in Traditional
Chinese; the titles below are translated.

- [OpenClaw memory management: from zero to a self-iterating architecture](https://blog.mklee.org/posts/openclaw-memory-architecture/) (Feb 2026)
- [A Context Tree for agent memory: from journal sprawl to two layers](https://blog.mklee.org/posts/context-tree-agent-memory/) (Mar 2026)
- [Hybrid memory search: treating journal search as a ranking problem](https://blog.mklee.org/posts/2026-04-10-hybrid-memory-search/) (Apr 2026)
- [Three ideas borrowed from the OpenAI Agents SDK for our Claude Code workspace template](https://blog.mklee.org/posts/2026-04-16-workspace-template-v3-openai-sdk-borrowings/) (Apr 2026)
- [The PR was closed, but the fix landed on main: my first contribution to a large OSS project](https://blog.mklee.org/posts/2026-04-27-pr-closed-but-shipped/) (Apr 2026)
- [Adversarial review is no rubber stamp: two rounds with opposite results](https://blog.mklee.org/posts/adversarial-review-ground-truth/) (Jul 2026)
- [A day of tuning memory search that ended at the limits of measurement](https://blog.mklee.org/posts/memory-search-bench-resolution/) (Oct 2026)
