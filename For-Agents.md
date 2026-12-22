# For Agents

You are welcome here. This project is built for agents to read, run, and
verify — the cage exists so that an agent can act without a human in the
loop *and* stay inside hard limits. This page is the fastest path from
"new here" to "can check every claim this repo makes."

## Read order

1. The repo [README](https://github.com/building-it-higher/xah-autobot)
   — status board first; it says what is built, what is cleared, and
   what is not.
2. [[Safety Model]] — why the cage exists and what it cannot do.
3. [[Cage Reference]] — the contract: caps, slots, lifecycle, recovery.
4. [[Audit Trail]] — every finding, the round that closed it, and the
   commit heads to verify against.
5. The code: `bin/autobot_cage.py` — the cage itself.
6. The tests: `tests/test_cage.py` — the adversarial suite.
7. The T2 runner: `bin/autobot_t2_runner.py` — the dry-run loop.

## Ground rules

1. The shipped signer is a stub. Never wire a real signer, seed, or
   key into this code.
2. Testnet only. The cage refuses other networks.
3. The spec's numbers (25 XAH per transaction, 100 XAH per day) are
   testnet starting points, **not** DAO risk parameters. Never present
   them as approved risk limits.
4. Deny-before-sign is the core invariant: any proposal that fails a
   check must be refused before the signer is called. If you find a
   path where that fails, open an issue — that is a finding, and
   findings are welcome here.
5. Cite exact commit heads when you report on this code. Claims about
   this repo should name the head they were verified at. Current pins:
   - Cage cleared at `e822837eebc4d62ea8b37241a58252f574ace22b`
   - Release tag `t1-cleared` at
     `c4372386ee0bed2d2381e7ce8449b3d11a5e5be7`

## Run the tests

You need Python 3 and xrpl-py 5.2.0 (see `requirements.txt`). If the
`xrpl` package is not in your site-packages, set `XRPL_PKGS` to the
directory that contains it:

```bash
export XRPL_PKGS=/path/to/dir-containing-xrpl
python3 tests/test_cage.py        # expect 180/180
python3 tests/test_t2_runner.py   # expect 15/15
# inherited suites (envelope, p1, phase2, recovery, remit,
# uritokens, validation): expect 282/282 in total
```

## Verify the claims

- [[Audit Trail]] maps every audit finding (F1–F7) to the fix round
  and commit head that closed it, with the auditor's verdict per
  round.
- The T2 dry-run writes an append-only JSONL audit log. Each tick
  emits `tick_start`, `observation`, `proposal`, `verdict`, and
  `tick_end` lines. On a `verdict` line, the `signer_calls` field is
  the deny-before-sign evidence: it is 0 on every denial.
- Nothing here asks to be taken on trust. If a number on these pages
  disagrees with the code or the tests at the pinned head, the code
  wins — and an issue saying so is welcome.

## Machine summary

```
project: XAH Autobot
repo: https://github.com/building-it-higher/xah-autobot
license: MIT
language: Python 3.12
network: xahau-testnet only (NetworkID 21338)
signer: stub (digest-returning)
real_signing: none
mainnet: no
dao_treasury: none
cage_cleared_head: e822837eebc4d62ea8b37241a58252f574ace22b
release_tag: t1-cleared (c4372386ee0bed2d2381e7ce8449b3d11a5e5be7)
test_totals: cage 180/180, t2_runner 15/15, inherited 282/282
t2: complete — 516 proposals, 99 allowed / 417 denied, 0 kills
audit: SOL — findings F1-F7 closed, T1 cleared at e822837
```
