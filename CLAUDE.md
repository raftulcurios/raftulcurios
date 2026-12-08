# Raftul Curios — site magazin + agenți ruflo

Static shop site (index.html + pages), published by GitHub Pages from main. Paul writes Romanian; site copy is Romanian.

## Efficient agents — applies to every conversation and every agent

Use as many agents as the task has genuinely separate parts; the goal is that no
token is spent twice, not fewer agents.

1. **Context pack once.** Before spawning, the lead gathers the shared context a
   single time — relevant files with line ranges, key facts, constraints from this
   file — and writes it as one compact brief (≤ ~1 page). Every agent gets that
   brief instead of exploring the repo itself.
2. **Same prefix, cached.** Every agent prompt starts with the identical brief,
   then its role, then its own task — so parallel agents reuse the prompt cache.
   Pass only the agent file's role, rules and output format (skip its examples,
   `npx claude-flow` hook lines and memory/MCP sections).
3. **Disjoint scopes.** Each agent owns distinct files or a distinct question; no
   two agents read the same files or run the same searches. Name the exact paths.
4. **Right model per role.** `haiku` for finding/listing/grepping, `sonnet` for
   analysis, review, tests and web research; the main model only for design
   decisions, writing code and the final merge.
5. **Structured, short output.** Each agent returns ≤ ~300 words: findings as
   bullets with `file:line`, confidence, and what it did *not* check. No restating
   the task, no pasted file contents. Pipelines hand the next agent this summary,
   never raw transcripts.
6. **Stop when answered.** Agents stop as soon as their question is answered;
   no exhaustive sweeps "just in case", no agents re-checking other agents unless asked.
7. **Web once, share it.** Search only when the answer is not in the repo. One
   agent (or the lead) does the research and the results go into the brief; others
   don't repeat it. Snippets before full scrapes, at most 2–3 pages per question;
   Playwright only to click, fill or screenshot.
8. **No orchestration overhead.** Agents are Claude Code subagents; ruflo MCP tools
   (swarm_init, hive-mind, neural, memory, autopilot) and the ruflo daemon add
   tokens without doing work — use them only when I ask, and stop the daemon
   (`npx ruflo@3.53.0 daemon stop`). Turn the `claude-flow` server off in `/mcp`
   when ruflo isn't in use.
9. **No re-reading.** Don't re-read files already read in the conversation; read
   only the needed line ranges of large files.

## Ruflo agents — usable in any conversation (laptop, web or phone)

Agent definitions are in `.claude/agents/` and command recipes in `.claude/commands/`.
They are plain Markdown, so they work even where the ruflo MCP server or CLI
cannot run (e.g. a cloud session started from the phone):

- `/ruflo <agent> <task>` — e.g. `/ruflo planner what should be added for a
  fully accurate financial picture`. Claude reads the agent file and runs it as
  a subagent with that file as its instructions.
- `/ruflo auto <task>` — picks the agents and their models from the task's
  complexity (simple / medium / complex tiers in `.claude/commands/ruflo.md`).
- `/ruflo swarm <task>` — first lists the top candidate agents for the task plus
  2 complementary ones and waits for the user's pick; then runs the chosen agents
  in parallel (fan-out), each with its own role, and merges one prioritised report.
- Agents available: a subset of the ruflo 3.53.0 agent files, copied from Paul's local SDA copy (`ls .claude/agents/*/`),
  grouped as `core`, `sparc`, `swarm`, `testing`, `consensus`, `github`, `optimization`,
  `v3` (security, DDD, memory), `templates`, `sublinear`, `flow-nexus`, `analysis`,
  `architecture`, `development`, `devops`, `documentation`, `data`, `specialized`,
  `goal`, `payments`, `sona`, `custom`, `browser`. Coder/researcher/reviewer/tester
  are `/sparc:*` commands, not agent files. Any role name also works as a custom agent.
- Agent files mention `npx claude-flow@v3alpha …` hooks; those are optional — skip
  them when the CLI is unavailable and do the work directly.

### Coordination

| Pattern | Flow | Use when |
|---------|------|----------|
| Pipeline | A → B → C | Sequential dependencies (feature dev) |
| Fan-out | Lead → A, B, C → Lead | Independent parallel work (research, review) |
| Supervisor | Lead ↔ workers | Ongoing coordination (complex refactor) |

- Read-only research agents may run in parallel; only one agent writes to a given file.
- Give every writing agent a non-overlapping file scope (or an isolated worktree).
- Swarm for 3+ files, new features, cross-module refactors, security or performance;
  not for 1–2 line fixes, docs or config tweaks.

| Task | Agents |
|------|--------|
| Bug fix | researcher, coder, tester |
| Feature | architect, coder, tester, reviewer |
| Refactor | architect, coder, reviewer |
| Security | security-architect, auditor |
