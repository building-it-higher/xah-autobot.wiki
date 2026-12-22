# Testnet Plan

Goal: prove the cage, not the strategy — show that the bot acts only
inside the cage, halts when it should, and produces a complete audit
record, on xahau-testnet with free funds. Testnet only, throughout.

## Phases

| Phase | What it is | Status |
|---|---|---|
| T0 | Source regression — the inherited suites, unmodified | **Done** (2026-12-14) — 282/282 green |
| T1 | The cage + adversarial unit tests: no network, no key, stub signer counts its calls and must stay at zero in every denial case | **Done** — built, then SOL-cleared at `e822837` after eight fix rounds (see [[Audit Trail]]) |
| T2 | Dry-run loop: the decision layer proposes against live testnet quotes; cage verdicts are logged; the stub signer records what it *would* have signed | **Done** (2026-12-22) — exit criteria met; results below |
| T3 | Live testnet signing: a dedicated faucet-funded testnet hot wallet, key in the environment only, small caps | Not built — requires the owner's separate word |
| T4 | Report proof: daily and weekly reports generated purely from the audit log; a second reader reconstructs balances and trades from the log plus the ledger and must match the bot's report exactly | Not started |
| T5 | Gate review: an inventory of the testnet evidence goes to the owner | Not reached |

## T2 exit criteria

The dry run runs until **both** are true:

- at least **7 days** elapsed, and
- at least **50 proposals** logged

— whichever completes later. At exit, the denial mix is reviewed:
which checks denied, how often, and whether every denial happened
before the signer (the log's `signer_calls` field is the evidence —
0 on every denial).

One design note for the exit review: in a dry run nothing is ever
submitted, so reservations are never released by outcomes. Allowed
volume front-loads each rolling-24h cap window and cap denials grow
inside it. That is expected behavior of the cage under dry-run
conditions, and it is part of what the denial-mix review weighs.

## T2 results (final)

Run window: tick 1 on 2026-12-15 21:41 UTC → tick 175 on
2026-12-22 21:50 UTC — 7.01 days, 175 hourly ticks. Both exit
criteria met (≥7 days, ≥50 proposals).

| | |
|---|---|
| Proposals | 516 — 99 allowed, 417 denied |
| Signer calls | 99 stub signatures — exactly one per allowed proposal, zero on denials |
| Kill engagements | 0 |
| Read-failure ticks | 3, never consecutive |

Denial mix — 740 denial entries across the 417 denied verdicts (a
verdict can carry more than one):

| Denial reason | Entries |
|---|---|
| Rolling-24h cap (>100 XAH) | 402 |
| Per-tx cap (>25 XAH) | 136 |
| Offer price worse than limit price | 132 |
| Stale quote | 35 |
| Offer direction mismatch | 34 |
| Duplicate tx refused | 1 |

Read the mix honestly: the rolling-cap dominance is a dry-run
artifact. In T2 nothing is ever submitted, so reservations never
release — no honest outcomes exist to free them — and the daily
cap fills early in each rolling window and stays full. A phase
with live outcomes would show a different mix. What this run
proves is cage discipline under a week of live testnet reads:
every denial happened before the signer, and the signer was
called exactly once per allowed proposal. It does not evaluate
proposer quality — the proposer was the deterministic rule-slot
stand-in, not a discretionary model.

## T3 drills (planned, not built)

When T3 is authorized, its first trades are an R3 claim (when due),
an R1 scheduled buy against a counterparty account we control, and an
R4 sweep to an allowlisted test address we control — plus three
drills mid-run:

- a live kill-switch drill,
- a corrupt-ledger drill (the bot must fail closed, not reset
  itself),
- an ambiguous-outcome drill: interrupt after submit; resume and
  reconcile must resolve the reservation and never double-sign.

## The audit gate

SOL is looped in as auditor at the audit stage of each phase: after
T1 was built and green locally, the cage code, tests, and report went
to SOL **before** T2 began. No T2 or T3 step starts until the
relevant verdict is filed and any findings are closed or ruled on by
the owner. A verdict is evidence, not authorization — the owner's
word gates each next phase.

## Exit criteria for the testnet phase as a whole

- T1 suite: 100% deny-before-sign.
- Zero out-of-cage signatures across T2 + T3, verified from the audit
  log and the hot wallet's ledger history.
- Kill-switch and corrupt-state drills both halt signing and log.
- Report reconstruction (T4) matches exactly.
- Any failure resets the phase it occurred in, after a fix and a
  retest.

## Out of scope for the whole testnet phase

Mainnet anything. DAO treasury anything. Announcing anything. Grok
discretion beyond the approved ruling (Grok = A: Grok proposes, the
deterministic rules dispose). Mainnet is not the default next step
after T5 — it needs a DAO mandate (see [[Safety Model]]) and a
separate ruling.
