# Ismaestro

**Fewer tokens, same quality.** A Claude Code skill that runs your work as a loop of three models, each doing what it does best at the best price.

![The Ismaestro loop](assets/cycle-x-en.png)

| Step | Who | Estimated saving* |
|---|---|---|
| 1 Design | Opus 5.6, medium effort | ~30 % |
| 2 Targeted search | Opus 5.6 itself, inline `grep` / `Read`, no subagent | ~90 % |
| 3 Wide exploration | Haiku subagent, rare | ~97 % |
| 4 Execution | Sonnet 5.6, fresh session | ~50 % |
| 5 Review | Opus 5.6, diff only | ~85 % |
| **Per pass** | | **40–60 %** |

\* vs running everything on Opus 5.6 at high effort, from public API prices. Estimates, not measurements.

## Install

```bash
git clone https://github.com/codustel/ismaestro.git
mkdir -p ~/.claude/skills ~/.claude/agents
cp -R ismaestro/skills/ismaestro ~/.claude/skills/
cp ismaestro/agents/explorer.md ~/.claude/agents/
```

Then set the main session to Opus at medium effort in `~/.claude/settings.json`:

```json
{
  "model": "claude-opus-5-6",
  "effortLevel": "medium",
  "env": {
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-opus-5-6",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-5-6"
  }
}
```

Restart Claude Code. The skill loads when you start a multi-step task, or ask for it with `/ismaestro`.

## No-install version

Paste this at the start of a session, or in `~/.claude/CLAUDE.md`:

```
Work in this loop to save tokens without losing quality:
1. You (Opus 5.6, medium effort) design, decide and review. Never run at high effort.
2. Targeted lookups: you do them yourself with grep/Read inline, never a subagent.
3. Wide exploration (many files, unknown location): one Haiku subagent, read-only, find and summarize only, never review or decide.
4. Execution: hand each pass to a fresh Sonnet 5.6 session (medium effort) with a short handoff file.
5. Review: read the diff only, then merge. Next pass starts again at step 1.
```

## Disclaimer

Independent project, not affiliated with or endorsed by Anthropic. Claude and Claude Code are trademarks of Anthropic.

## License

MIT — by [Ismaël Belaaouad](https://www.linkedin.com/in/ismael-belaaouad), [codustel.ai](https://codustel.ai).
