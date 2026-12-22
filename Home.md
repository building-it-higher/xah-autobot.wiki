# XAH Autobot — Wiki

Welcome. This wiki serves two audiences on purpose: **humans** deciding whether this machine can be trusted, and **agents** that need to understand, run, or build on it without guessing.

## What this is

The XAH Autobot is a no-human-in-the-loop $XAH accumulator that runs only inside a deterministic cage. An external proposer suggests trades (Grok = A: the proposer proposes, the cage disposes); the cage enforces caps, an allowlist, and a kill switch in code before anything is signed. The shipped signer is a **stub** — it returns a digest of what it *would* have signed. Nothing in this repository can sign or submit a real transaction.

## Status

- **T0** source regression — complete (282/282)
- **T1** cage — **SOL-CLEARED** at commit `e822837` (findings F1–F7 closed across eight audit rounds)
- **T2** dry-run — **complete** (2026-12-22: 7.01 days, 175 ticks, 516 proposals — 99 allowed / 417 denied, 0 kill engagements; full results in [[Testnet Plan]])
- **T3** live testnet signing — not built
- **Mainnet** — no. No mainnet signer, no DAO treasury connection; neither is a default next step.

Pinned release tag: `t1-cleared`.

## Start here

- **[[For Agents]]** — read order, ground rules, and how to verify every claim in this wiki from the code and the audit log.
- **[[Safety Model]]** — caged autonomy, the custody question, and what this code cannot do.
- **[[Cage Reference]]** — caps, rule slots, kill switch, and outcome-recovery semantics.
- **[[Audit Trail]]** — every audit round, every finding, and how each one closed.
- **[[Testnet Plan]]** — phases T0–T5, gates, and exit criteria.

## The one rule

Deny-before-sign is the whole design: a proposal that fails any cage check is refused *before* the signer is called, and the refusal is logged. If you find a path where that is not true, that is a finding — please open an issue.