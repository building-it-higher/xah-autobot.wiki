# Safety Model

## The problem this answers

The base layer of this repo — the Xahau Agent Skill — is propose-only:
an agent drafts a transaction, and a human approves every single one
with a tap in Xaman. That is a good custody model, and it does not
scale to a bot that is supposed to act on its own.

Forking a propose-only skill into an autonomous trader is therefore a
**custody question first**, not a strategy question. The moment no
human taps, something else has to hold the line. In this project, that
something is the cage.

## Caged autonomy

The bot may act without a human **only** inside a hard cage enforced
in deterministic code:

- A proposer — a human, Grok, or any agent — may only *propose*. The
  decision layer invokes named rule slots with explicit parameters;
  it has no other authority.
- The cage *disposes*. Every proposal passes every cage check, in a
  fixed order, before a signer is ever called. Any check that fails,
  is missing, is corrupt, or is ambiguous denies the proposal. Fail
  closed, always.
- The wallet balance is the ultimate cap: a dedicated hot wallet only
  ever holds the amount explicitly put at risk. It is never a DAO
  treasury wallet and never anyone's personal wallet.

## Deny-before-sign

The core invariant: a proposal that fails any check is refused
**before** the signer is called. The test suites assert this directly
— the stub signer counts its calls, and every denial case requires
that count to be zero. The T2 dry-run preserves the same evidence in
its audit log: every denial verdict carries `signer_calls: 0`.

## The kill switch

- A manual kill — a local switch file plus a cage-policy flag. Either
  engaged means no signing, no exceptions. The decision layer cannot
  clear it; clearing requires a human operator action outside the bot
  process, and the clearing is itself logged.
- Auto-trip: the cage engages the kill itself, and logs the reason,
  on — a validated-failure streak of 3, a corrupt spend ledger, a
  corrupt or unreadable policy, a daily-cap breach attempt, an
  attempt to sign a transaction whose hash differs from its envelope,
  or a wallet balance below the reserve floor.
- Corrupt state fails closed: missing or invalid persisted state
  blocks evaluation instead of being treated as a fresh start.
- While killed, reads, logging, and reporting still run. Signing does
  not.

## What this code cannot do

As shipped, the code in this repo:

- **Cannot sign.** The only signer is a stub that returns
  `STUBSIG:` plus the transaction digest. It holds no key material
  and produces nothing a ledger would accept.
- **Cannot submit.** The cage contains no network or submission path.
- **Cannot hold keys.** There is no seed or private-key handling
  anywhere in the cage. (In the future testnet-signing phase, a
  wallet key would live in the environment only at runtime — never in
  chat, the repo, a policy file, or a log.)
- **Cannot touch mainnet.** Network is locked to xahau-testnet
  (NetworkID 21338) in code and in policy.
- **Cannot reach a treasury.** No DAO treasury is connected, and no
  DAO mandate exists.

## The gates around the code

The cage is one layer. The process around it is the other:

- **Staged phases** (see [[Testnet Plan]]): each phase needs the
  owner's explicit word before it starts.
- **Independent audit between phases:** the cage went to an external
  auditor (SOL) after it was built, and T2 did not start until the
  verdict was filed, every finding was closed, and the owner ruled.
  The full history is on the [[Audit Trail]] page.
- **T3 — live testnet signing — is not built.** Building the signing
  path requires its own separate go-ahead.
- **Mainnet is not a config flip.** It would require a DAO mandate —
  a proposal and vote naming the treasury wallet, the amount at risk,
  caps, allowlists, rule slots, the operator, and reporting — plus a
  legal review. Neither exists, and mainnet is not the default next
  step.
