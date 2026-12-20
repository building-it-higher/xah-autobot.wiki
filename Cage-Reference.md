# Cage Reference

The contract implemented by `bin/autobot_cage.py`, per Cage Spec v0.1
(approved 2026-12-14) as revised by the SOL audit rounds. Cleared at
`e822837eebc4d62ea8b37241a58252f574ace22b`. If this page and the code
ever disagree, the code wins.

## Network lock

- Network: `xahau-testnet` only, NetworkID **21338**, required in the
  cage config, the policy, and the transaction itself.

## Approved ceilings

Config and policy may only **tighten** these values, never raise them:

| Limit | Ceiling |
|---|---|
| Fee cap | 100,000 drops |
| Per-transaction spend (XAH) | 25 XAH |
| Rolling-24h spend (XAH) | 100 XAH |
| Quote maximum age | 300 seconds |
| Balance evidence maximum age | 300 seconds |
| Offer maximum expiry | 86,400 seconds (24h) |
| Auto-trip failure streak | 3 consecutive validated failures |

The 25 / 100 XAH values are testnet starting points that mirror the
base skill's defaults. They are **not** DAO risk parameters.

## Balance floor

After any transaction, the wallet must stay at or above:

- the Xahau base reserve: **1 XAH**, plus
- **0.2 XAH** per owned object (a resting offer is an owned object),
  plus
- any configured extra floor (default 0).

The floor applies to every fee-bearing transaction, and it counts all
outstanding commitments a balance view does not yet reflect — pending
spend and the owner-reserve increases of claims already made against
that view — not just the current proposal's debit.

## Transaction types

The cage narrows the inherited allowlist to: `Payment`,
`OfferCreate`, `OfferCancel`, `ClaimReward`, `TrustSet`. Everything
else is denied, including `AccountSet`, `Remit`, `URIToken*`,
`Import`, and `SetHook`. No memos, no paths, no partial-payment
flags. In practice `TrustSet` has no enabled route, because no rule
slot permits it.

## Rule slots

The decision layer may only invoke a named slot that is ON. The
shipped default config has **every slot OFF**, no bot account, no
sweep address, and no accumulate asset — such a cage denies
everything.

| Slot | Name | May invoke | Notes |
|---|---|---|---|
| R1 | Scheduled buy | `OfferCreate`, `OfferCancel` | Fixed amount at or better than the limit price from the current quote |
| R2 | Dip buy | `OfferCreate`, `OfferCancel` | **Off — no approved parameters** |
| R3 | Claim & stack | `ClaimReward` | Claim when due; claims spend nothing beyond the fee |
| R4 | Sweep out | `Payment` | Accumulated XAH above a threshold to the ONE configured sweep address — the only Payment slot |

Off by design in v0.1: leverage, margin, arbitrary DeFi, LP/AMM,
multi-hop swaps, any destination outside the allowlist, any asset
outside the spend limits.

## Offer rules (venue rule)

An accumulation offer may only be placed when:

- Direction is explicit in the configuration (spend asset →
  accumulate asset, as canonical asset IDs). If the accumulate asset
  is unset, every `OfferCreate` is denied.
- The offer price is at or better than the rule's limit price,
  derived from a trusted quote record and **recorded** at decision
  time.
- Price comparison is **exact** — fraction arithmetic on the decimal
  strings, cross-multiplied, no division rounding — against amounts
  validated as ledger-representable on the wire (mantissa and
  exponent bounds checked on the unrounded value).
- Asset identity is canonical: the exact currency string (full
  40-hex for nonstandard codes) plus issuer — never a display label.
- The quote is fresh (≤ 300 seconds old) and bound to the network,
  the book, the asset IDs, and an observation ID.
- The offer carries an expiry, and the expiry is ≤ 24h from the
  decision time.

## Evidence, not assertions

The evaluation context may only *reference* trusted evidence by ID
(observation, ledger index, trigger). Raw caller-supplied quote,
balance, or clock values are denied. The cage is constructed with a
trusted evidence reader and a trusted clock; the rule slot is
established by the trusted trigger record, and the context's slot
must match it. One-shot triggers bind the exact proposal digest and
are consumed by a successful claim; recurring triggers bind the
specific evidence observation for the decision. The transaction is
snapshotted after envelope verification, and every later check — and
the signer — works on the snapshot only.

## Claim → sign → outcome lifecycle

1. **Claim.** The transaction digest and its budget are claimed
   atomically before any signer call. Claim and spend reservation
   are one journaled transaction: an fsynced journal intent precedes
   the reservation, the claim write completes it, and any partial
   state found on load blocks evaluation until an operator resolves
   it.
2. **Handoff.** Immediately before the signer call, under the cage
   lock, the kill state is re-checked and the claim moves to
   `active`. The lock is held continuously from that re-check through
   the signer invocation and result verification — a kill recorded
   before the call prevents it; a kill attempted during the call
   takes effect only after it completes. The signer's returned token
   must equal `STUBSIG:` + the snapshot digest; a mismatch is an
   uncertain outcome.
3. **States.** A claim is `claimed` (reserved, pre-handoff),
   `active` (handoff in progress), `unresolved` (outcome or
   completion uncertain, awaiting reconciliation), `completed`, or
   `released`.
4. **Signer exceptions.** Only a dedicated pre-result failure from
   the signer releases a claim. Any other signer exception leaves
   the claim `unresolved` — retained, never auto-released.
5. **Reconciliation.** Operator-only, with authority verified at
   construction time (a caller-supplied boolean is not authority),
   bound to the exact claim ID, reservation ID, and expected status.
   Reconciliation refuses `active` claims. Claims record their owner
   (process ID + per-instance token); a claim owned by a live
   instance stays fenced, an abandoned one is reconcilable.
6. **Usability.** A result is only *usable* when its terminal
   completion record and audit records persisted. If completion
   recording fails, the authorization fact stands but the token is
   withheld and the claim and reservation are retained as
   `unresolved`.

## The outcome transaction

Validated outcomes (success / failure) update the failure streak and
possibly the kill switch. That update is a recoverable transaction:

- Before either the claims document or the state file is written, a
  durable **outcome intent** is journaled with the full snapshot —
  including the absolute `streak_after` and `kill_after` values and
  the intent's `base_seq` (the count of outcomes applied when it was
  journaled).
- Recovery runs before authorization — at load, at evaluation start,
  and inside the locked claim section — and applies a pending intent
  **exactly once** (an applied-outcome ID check prevents a second
  application).
- Replay semantics, as cleared by SOL:
  - An already-engaged kill and its reason are **preserved**; replay
    never clears or overwrites them (kill merges by OR).
  - At the matching sequence (`outcome_seq == base_seq`), the
    journaled streak applies absolutely — a recovered **success
    resets the streak to zero**, a failure sets its recorded value.
  - If the sequence has genuinely moved on, a stale success does not
    reset the streak, a failure keeps the monotonic maximum, and the
    ordering anomaly is written to the audit log — visible, not
    silent.
  - The immediate apply inside `record_outcome` keeps absolute
    semantics; monotonicity governs replay only.
- An intent journaled by pre-round-8 code (no `base_seq`) fails
  validation, so recovery blocks — fail-closed rather than misapply.

## Reservations

- Spend is reserved atomically with the claim, before signing, via
  the rolling-24h spend tracker.
- An ambiguous outcome stays pending. Reservations are never
  auto-released.
- A pending offer's owner-reserve commitment is released only on
  **reflection evidence**: a later balance view, at a higher ledger
  index, whose owner count covers the claim's recorded
  owner-count-at-decision plus its offer objects — or on resolution
  of the claim itself. A newer ledger index alone releases nothing,
  and aggregate counts cannot clear another claim's reserve: proof is
  per-claim.

## Config and policy: strictest of both

- Config and policy are deep-copied and frozen at construction;
  mutating the caller's objects afterwards has no effect.
- Effective fee cap and spend limits are the **strictest** of cage
  config and policy. Effective transaction types are the
  **intersection** of the cage's narrowed list and the policy's
  allowed list.
- Limit-table entries that normalize to the same canonical asset
  collide to the **minimum** value per field, regardless of order.
- Slot activation accepts booleans only. Missing mandatory policy
  fields are rejected.
- Initialization runs under the cage lock, refuses over any
  pre-existing state, writes the init marker last, and binds the
  initialized state to the configured bot account and network —
  re-validated on every evaluation.
