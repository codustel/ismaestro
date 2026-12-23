---
name: ismaestro
description: Token-saving model orchestration for Claude Code. Opus 5.6 (medium effort) designs, decides and reviews; Sonnet 5.6 executes each pass in a fresh session; Haiku handles rare wide explorations; targeted lookups stay inline. Use at the start of any multi-step development task, when planning who does what, before spawning a subagent or a new session, or when the user asks to cut token usage without losing quality.
---

# Ismaestro

Run every development task as a loop. Each model does what it does best, at the lowest price that keeps quality.

Models: Opus 5.6 (`claude-opus-5-6`), Sonnet 5.6 (`claude-sonnet-5-6`), Haiku 5.5 (`haiku`). Use these exact versions. Where a tool only takes an alias (`opus`, `sonnet`), the pins in Setup make it resolve to 5.6.

```
1 Design (Opus, medium) → 2 Targeted search (Opus, inline grep) → 3 Wide exploration (Haiku, rare)
→ 4 Execution (Sonnet, fresh session) → 5 Review (Opus, diff only) → next pass
```

## Roles

| Step | Who | Does | Never |
|---|---|---|---|
| 1 Design | Main session, Opus, effort `medium` | Understands the request, designs, decides, writes the handoff file | Run at effort `high` or above |
| 2 Targeted search | Main session (Opus) itself, inline `grep` / `Read` with `offset`/`limit` | Locates a known symbol, file or line | Spawn a subagent for it |
| 3 Wide exploration | One Haiku subagent, read-only | Sweeps many files or an unknown location, returns a short summary | Review code, judge quality, decide |
| 4 Execution | New Sonnet session, effort `medium` | Implements one pass from the handoff file, runs tests, commits on its branch | Redesign the plan on its own |
| 5 Review | Main session, Opus | Reads the diff only, checks it against the plan, merges or sends back | Re-read whole files the diff does not touch |

## Rules

1. **Search inline first.** If you know roughly where to look, use `grep` then `Read` with a range. A subagent reloads the whole system context; inline lookups cost a fraction of that.
2. **Call the Haiku explorer only for wide sweeps** — more than ~10 files to scan, or a location you cannot guess. Give it a narrow scope and ask for ≤ 10 lines back. Keep its prompt under 100K tokens of context.
3. **One pass, one fresh Sonnet session.** Write a handoff file first (goal, files to read, decisions, tests to run, done criteria) and give the session a short prompt that points to it. Start it with model `claude-sonnet-5-6` (alias `sonnet` only if the tool accepts nothing else). A fresh session resends far less context per turn than a long one.
4. **Review the diff, not the project.** `git diff <base>...<branch>` is the review input. Escalate to a full read only for a file the diff changes in a way you cannot judge from the hunk.
5. **Escalate design back to Opus.** If Sonnet hits an architecture question, a bug that survives two attempts, a data migration or a security concern, it stops and reports; the main session decides.
6. **Never start a session or subagent on Opus at effort `high` or above.** Set model and effort explicitly every time.

## Setup (once)

- `~/.claude/settings.json`: `"model": "claude-opus-5-6"`, `"effortLevel": "medium"` (and the same effort under `modelSettings` if you set one there).
- Same file, pin the aliases: `"env": { "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-opus-5-6", "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-5-6" }`.
- Install the explorer agent: copy `agents/explorer.md` to `~/.claude/agents/`.

## Estimated savings (vs everything on Opus at high effort, API prices)

| Step | Saving |
|---|---|
| 1 Opus medium instead of high | ~30 % |
| 2 Inline search instead of a subagent | ~90 % on that search |
| 3 Haiku instead of Opus for exploration | ~97 % |
| 4 Sonnet instead of Opus for execution | ~50 % |
| 5 Diff-only review | ~85 % on review |
| **Per pass, typical mix** | **40–60 %** |

These are estimates from public per-token prices, not measurements. Your mix of design, search and execution changes the total.
