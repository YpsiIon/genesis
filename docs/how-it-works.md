# How GENESIS works

GENESIS is a **studio of AI agents** that takes an idea to launch. It is not a single long chat: each specialist works in its own context, and they collaborate through small, structured messages and a shared state on disk.

```mermaid
flowchart TB
    F([Founder]) <--> D{{DIRECTOR}}
    D -- handoff --> M[MARKET]
    D -- handoff --> B[BRAND]
    D -- handoff --> P[PRODUCT]
    D -- handoff --> O[OPERATIONS]
    D -- handoff --> L[LAUNCH]
    M -. question .-> B
    P -. margin check .-> O
    O -. objection .-> D

    subgraph S[Shared state · genesis/]
      ST[(state.json)]
      DR[(decisions/)]
      HO[(handoffs/)]
      RM[(roadmap.md)]
      BD[(board.json)]
    end

    D <--> S
    M & B & P & O & L --> HO
    BD --> W[[Whiteboard]]
```

## Three building blocks

**1. Agents with one job each.** Every agent has a narrow mandate, a fixed deliverable format and explicit limits (e.g. `market` never recommends a brand direction). Narrow agents produce sharper work and are easy to audit. See [`/agents`](../agents).

**2. Handoffs instead of shared chat history.** Agents talk through handoff packets: goal, minimal context, expected output, acceptance criteria. A handoff can be a `request`, a `delivery`, a `question` to another agent or an `objection`. This keeps each context small and makes the conversation between agents readable afterwards. See [handoff protocol](handoff-protocol.md).

**3. A Director that decides.** Specialists recommend; the Director decides, writes a Decision Record and updates the roadmap and the board. Conflicts between agents are surfaced, not averaged away. See [decision gates](decision-gates.md).

## Why not one big agent?

| One big chat | GENESIS |
|---|---|
| Context fills up with everything | Each agent sees only what it needs |
| Decisions buried in the conversation | Every decision is a file with reasons and a revisit trigger |
| The model agrees with itself | Agents can object to each other; the Director must resolve it |
| Hard to resume after a week | `state.json` + board show exactly where you are |
