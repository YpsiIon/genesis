# Setup

GENESIS is plain Markdown and JSON, so it runs anywhere Claude can read files. Pick the mode that fits how you work.

## Mode A · Claude Code (fully automatic)

The agents in [`/agents`](../agents) use Claude Code's subagent format, so the Director can delegate on its own.

```bash
git clone https://github.com/YpsiIon/genesis my-venture
cd my-venture
mkdir -p .claude/agents && cp agents/*.md .claude/agents/
mkdir -p genesis/decisions genesis/handoffs
claude
```

Then:

```
> Use the director agent. New venture: refillable home cleaning products sold by subscription. Start phase 0.
```

The Director writes the brief, sends handoffs to `market`, reviews the deliveries, runs the gate and updates `genesis/`.

## Mode B · Claude Projects (one chat per agent)

Good if you prefer separate, long-lived conversations you can revisit.

1. Create one Claude Project per agent (`GENESIS · Director`, `GENESIS · Market`, …).
2. Paste the matching file from `/agents` into the project instructions.
3. Add `templates/` and your current `genesis/state.json` to the project knowledge.
4. Agents "talk" by passing handoff packets: copy the handoff from one chat into the next. The Director's project holds the decisions and the board.

## Mode C · Single chat (quick start)

Paste `agents/director.md` into a chat and ask it to play every role in turn, writing a handoff before switching. Less rigorous, but fine for a first afternoon with an idea.

## Tips

- Keep `state.json` small. If the Director starts copying whole deliverables into it, ask it to link instead.
- Commit `genesis/` to git after every gate. The history of decisions is the most valuable thing the studio produces.
