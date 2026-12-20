# Audit Trail

The cage was audited by SOL (external auditor) across nine review
rounds: the original T1 submission and eight fix rounds. Eight
verdicts were REVISE; the ninth cleared T1. Every round below names
the pinned commit head the verdict covers — verify any claim on this
page against that head.

## Rounds

| Round | Head | SOL verdict |
|---|---|---|
| T1 | `ad6f783` | REVISE — findings F1–F7 raised |
| Fix round 1 | `d923bfd` | REVISE |
| Fix round 2 | `8b6d0d7` | REVISE — F7 closed |
| Fix round 3 | `1bf803b` | REVISE — F5, F6 closed |
| Fix round 4 | `51ec768` | REVISE — F3 closed |
| Fix round 5 | `a3dbe08` | REVISE — F1, F2 closed |
| Fix round 6 | `b00e92d` | REVISE — F4 point 2 closed |
| Fix round 7 | `9109807` | REVISE — F4 narrowed to one replay regression |
| Fix round 8 | `e822837` | **CLEARED — F4 closed; T1 cleared for the stub-only testnet cage** |

Full heads: T1 `ad6f78394d1c49a7f6295f654782214f01121873` ·
fix 1 `d923bfd26485cf4c40a38c6ad7b8a6bd85bd86ba` ·
fix 2 `8b6d0d770af43a65074f2d0e6a582170e6bef663` ·
fix 3 `1bf803b5f64a42dc8ed07ffb2786128dfd2d1348` ·
fix 4 `51ec7681ce2c3d36fecf653d489e8b43534565ff` ·
fix 5 `a3dbe08978d0d4bcefad695bb206b07a620e7101` ·
fix 6 `b00e92dd09ba0fd71228cc29cc5506a5a9d7acd5` ·
fix 7 `9109807f2d5fb0109a892c5446d32d1366ab3b95` ·
fix 8 `e822837eebc4d62ea8b37241a58252f574ace22b`.

No inherited files were modified in any round — every fix landed in
`bin/autobot_cage.py` and `tests/test_cage.py` only.

## Findings

| Finding | What it was | Closed |
|---|---|---|
| F1 | Offer price and balance checks accepted caller-supplied context — quote and balance evidence was not bound to the bot account, network, ledger, or freshness, so the cage could authorize on caller assertions alone | Fix round 5 verdict |
| F2 | Digest claim and spend reservation were separate operations — concurrent evaluations could both reach the signer, and a crash could leave no durable record that the signer was called | Fix round 5 verdict |
| F3 | Missing or invalid persisted state was treated as fresh state, restoring authority; outcome updates were unlocked and could leave a threshold failure streak recorded without the kill engaged | Fix round 4 verdict |
| F4 | The balance floor omitted costs and commitments — fee-only transactions were exempt, and a new offer's owner reserve and concurrent debits against the same balance view were not counted. Point 1: outcome ordering/recovery (a third failure's kill could be missed, or a newer kill cleared, by a crash mid-outcome). Point 2: the stored reserve-release proof was not bound to the claim ID and digest | Point 2: fix round 6 verdict. Point 1: fix round 8 verdict |
| F5 | The venue rule accepted non-finite timestamps and measured offer expiry from the wrong clock, and asset identity used display labels that distinct currency codes can collide into | Fix round 3 verdict |
| F6 | Configuration could relax the approved limits — ceilings were defaults config could exceed, slot activation accepted any truthy value, and a cage could be built on a policy that never passed the policy loader | Fix round 3 verdict |
| F7 (P2) | Some evaluations left no final audit record — the final audit append's result was ignored, and some error paths raised before any final record was written | Fix round 2 verdict |

## After the clearance

| Head | What it is |
|---|---|
| `f876d87` | T2 dry-run runner (`bin/autobot_t2_runner.py` + its tests) |
| `c437238` | Release polish — Autobot README and status board; tag `t1-cleared` points here |

## Evidence note — read this before citing the numbers

SOL's reviews were source reviews: he verified the pinned diffs,
both files' Git blob hashes, and Python syntax at each head. He did
**not** independently rerun the test suites — xrpl-py 5.2.0 was
unavailable in his environment — so the test totals (cage 180/180,
inherited 282/282 at clearance) are **team-run evidence**, reported
to him and recorded in his verdicts as such.

One pre-existing threaded test (an F1 overlapping-evaluations case)
flaked intermittently during rounds 7–8: at the cleared head the
team reported 180/180 on 10 of 14 full-suite runs and 179/180 on
four, every miss in that same test. Its cause remains unverified;
SOL recorded that the flake does not establish an F1 control failure
and did not change any verdict.
