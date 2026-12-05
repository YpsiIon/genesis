<div align="center">

# GENESIS

**An AI studio that takes an idea to a brand, project or company.**

A Director agent that decides, five specialists that collaborate through structured handoffs, a phased roadmap with real go / kill gates, and a whiteboard that shows the whole venture on one screen.

![license](https://img.shields.io/badge/license-MIT-green) ![claude](https://img.shields.io/badge/built%20for-Claude-D97757) ![claude code](https://img.shields.io/badge/Claude%20Code-subagents-black) ![format](https://img.shields.io/badge/format-Markdown%20%2B%20JSON-blue) ![status](https://img.shields.io/badge/status-usable-brightgreen)

<img src="docs/assets/board.png" alt="GENESIS board for the fictional venture Tidepool" width="860">

<sub>The board of <b>Tidepool</b>, a fictional venture built end to end with GENESIS. See <a href="examples/tidepool"><code>examples/tidepool</code></a>.</sub>

</div>

---

## The idea

Ask one AI chat to "help me start a company" and you get a long, agreeable conversation that forgets its own decisions. Real ventures are built by people with different jobs who push back on each other, and by someone who has to make the call.

GENESIS reproduces that structure with Claude:

- 🧭 **A Director that decides.** It routes work, resolves conflicts between specialists and writes every decision down with its reasons, confidence and what would reopen it.
- 🧩 **Specialists with one job each:** Market, Brand, Product, Operations, Launch.
- 🔁 **Agents that talk to each other.** Through small handoff packets (`request`, `delivery`, `question`, `objection`), not one shared chat. Operations can object to Brand; the Director has to resolve it.
- 🗺️ **A roadmap with gates.** Six phases from Discover to Launch. Each ends with `go`, `iterate`, `pivot` or `kill`.
- 🧱 **A whiteboard.** One `board.json` the Director keeps updated, rendered as a dashboard or drawn on any whiteboard tool.

Everything is plain Markdown and JSON: you can read it, version it in git and run it in Claude Code or Claude Projects.

## The team

| Agent | Owns | Delivers |
|---|---|---|
| 🧭 [**Director**](agents/director.md) | State, roadmap, decisions, board | Briefs, handoffs, Decision Records, gate verdicts |
| 🔎 [**Market**](agents/market.md) | Evidence | Audience segments, competitor map, ranked gaps, saturation signal |
| 🎨 [**Brand**](agents/brand.md) | Identity | Positioning, 3 directions, naming shortlist, references |
| 📦 [**Product**](agents/product.md) | Offer | MVP scope, pricing, validation experiments with thresholds |
| ⚙️ [**Operations**](agents/operations.md) | Feasibility | Unit economics, budget, suppliers, legal checklist, risks |
| 🚀 [**Launch**](agents/launch.md) | Customers | Channel bets, launch sequence, content pillars, metrics |

## How it works

```mermaid
flowchart LR
    F([Founder]) <--> D{{Director}}
    D <-->|handoffs| M[Market]
    D <-->|handoffs| B[Brand]
    D <-->|handoffs| P[Product]
    D <-->|handoffs| O[Operations]
    D <-->|handoffs| L[Launch]
    P -.->|question| O
    O -.->|objection| B
    D --> S[(genesis/ · state · decisions · handoffs · roadmap · board)]
    S --> W[[Whiteboard]]
```

```mermaid
flowchart LR
    G0[0 Discover] -->|gate| G1[1 Define] -->|gate| G2[2 Design] -->|gate| G3[3 Validate] -->|gate| G4[4 Build] -->|gate| G5[5 Launch]
    G3 -.->|pivot| G1
```

Details: [how it works](docs/how-it-works.md) · [handoff protocol](docs/handoff-protocol.md) · [decision gates](docs/decision-gates.md) · [whiteboard](docs/whiteboard.md)

## Quick start

**Claude Code** (agents delegate to each other automatically):

```bash
git clone https://github.com/YpsiIon/genesis my-venture && cd my-venture
mkdir -p .claude/agents genesis/decisions genesis/handoffs
cp agents/*.md .claude/agents/
claude
```

```
> Use the director agent. New venture: <your idea in one sentence>. Start phase 0.
```

**Claude Projects** (one long-lived chat per agent): paste each file from [`agents/`](agents) into its own project and pass handoffs between them. Step by step in [docs/setup.md](docs/setup.md).

## What a decision looks like

From the example venture, [D-003](examples/tidepool/genesis/decisions/D-003.md):

> **Question:** Which identity direction do we take into validation?
> **Options:** A "eco activist" (crowded: 5 of 9 competitors) · **B "calm utility"** (unoccupied space, cheaper single-colour print) · C "playful chemistry" (distinctive, but undercuts trust)
> **Decision:** B, name *Tidepool*. **Confidence:** high.
> **Revisit if:** waitlist ads cost more than 1,50 € per sign-up after 300 € spend.

## Repository layout

```
genesis/
├── agents/          # Director + 5 specialists (Claude Code subagent format)
├── templates/       # brief, handoff, decision record, roadmap
├── schemas/         # JSON Schemas for handoffs and the board
├── board/           # Static whiteboard renderer
├── examples/
│   └── tidepool/    # A fictional venture, phases 0–3, with real artifacts
└── docs/
```

## Roadmap

- [x] Director + 5 specialist agents
- [x] Handoff protocol, decision records, gates
- [x] Board schema and static renderer
- [x] End-to-end example venture
- [ ] Board renderer that reads `board.json` from disk and live-reloads
- [ ] Optional agents: Legal, Fundraising, Hiring
- [ ] MCP server exposing the shared state to any client

## Contributing

Ideas for new specialist agents, better gate criteria or another worked example are very welcome. Open an issue describing the venture type and what the current agents miss.

## License

MIT — see [LICENSE](LICENSE).
