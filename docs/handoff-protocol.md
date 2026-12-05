# Handoff protocol

A handoff is the only way agents exchange work. It lives in `genesis/handoffs/H-NNN.md` (human-readable, from [`templates/handoff.md`](../templates/handoff.md)) and can be validated against [`schemas/handoff.schema.json`](../schemas/handoff.schema.json).

## Types

| Type | Sent by | Meaning |
|---|---|---|
| `request` | director → specialist | "Do this, here is what I need back." |
| `delivery` | specialist → director | "Done. Here are facts, assumptions, recommendation, confidence." |
| `question` | specialist → specialist | "I need one fact from your domain to continue." The Director is copied. |
| `objection` | any → director | "This decision or deliverable conflicts with my domain." Forces a decision. |

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> open: request created
    open --> in_progress: agent picks it up
    in_progress --> delivered: delivery written
    in_progress --> blocked: question / objection raised
    blocked --> in_progress: answered
    delivered --> accepted: director checks criteria
    delivered --> rejected: specific reason given
    rejected --> in_progress
    accepted --> [*]
```

## Rules of a good handoff

1. **One goal.** Two goals = two handoffs.
2. **Minimal context.** Link files; never paste the whole state.
3. **Acceptance criteria up front.** The receiver knows what "done" means before starting.
4. **Facts ≠ assumptions ≠ opinions.** The response separates them.
5. **Confidence is mandatory**, with the signal that would change it.

## Agent-to-agent conversations

Specialists can ask each other questions directly, which is how the "chats talk to each other". Example from the demo venture:

> **H-007 · question · product → operations**
> Goal: confirm the gross margin of the refill pouch at 6,90 € with the current supplier quote.
>
> **H-008 · delivery · operations → product (cc director)**
> Unit cost 2,35 € incl. packaging and shipping share; margin 66 %. Above the 60 % target. Confidence: medium (quote valid 30 days).

The Director sees both and only steps in if they disagree or a decision is needed.
