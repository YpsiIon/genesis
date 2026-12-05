# Whiteboard

The board is the founder's view of the venture: one screen, no scrolling through chats. The Director rewrites `genesis/board.json` after every decision; any renderer can draw it.

## Layout

```
┌─────────────────────────────────────────────────────────────┐
│ ROADMAP  0 ── 1 ── 2 ── 3 ── 4 ── 5    (current phase lit)  │
├──────────────┬───────────────────────────┬──────────────────┤
│ AGENTS       │ DECISIONS                 │ NEXT ACTIONS     │
│ status +     │ latest D-records with     │ owner · due      │
│ current task │ verdict and confidence    │                  │
├──────────────┼───────────────────────────┼──────────────────┤
│ HANDOFF FLOW │ OPEN QUESTIONS            │ RISKS            │
│ who → who    │ blocking / non-blocking   │ likelihood×impact│
└──────────────┴───────────────────────────┴──────────────────┘
```

## Renderers

- **Static HTML:** [`board/index.html`](../board/index.html) renders the example venture. Open it in a browser.
- **Claude whiteboard / Miro / FigJam:** ask the Director to "draw the board" from `board.json` with your whiteboard tool of choice; the JSON maps one-to-one to sections and sticky notes.

The schema is in [`schemas/board.schema.json`](../schemas/board.schema.json).
