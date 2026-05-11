# Lightning Network

**Status:** Reading / exploring
**Why:** Bitcoin layer-2 — fast, cheap, programmable payments. Side interest, separate from agent-todo.

## What It Is

Lightning is a layer on top of Bitcoin where two parties open a *payment channel*
(a multi-sig anchored on-chain) and then transact off-chain at near-zero cost.
When they're done, the final state settles on-chain.

```
Alice  ←→  [channel]  ←→  Bob  ←→  [channel]  ←→  Charlie
```

Payments route across the graph of channels.

## Building Blocks

- **Channel** — funded by an on-chain transaction; can hold capacity in either direction
- **Invoice** — a request to be paid (`lnbc100u1pjk...`); contains amount, expiry, and a payment hash
- **HTLC** — Hashed Time-Locked Contract; the cryptographic primitive that makes hop-by-hop routing trustless
- **Node** — a computer running a Lightning implementation (LND, Core Lightning, Eclair)

## Where Grey Could Go Next

(no tasks added yet — Grey wants the plan first)

- Read *Mastering the Lightning Network* (free online)
- Spin up a signet Lightning node (no real funds at risk)
- Open one channel to a public node
- Generate and pay an invoice end-to-end

## Connection to agent-todo

None directly. But if Grey ever wants the agent to handle goals *about* Lightning
("learn how channels work this week"), the agent will use this file as context.
