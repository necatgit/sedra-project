# 2026-12-15: public testnet report, not passed (no outside participant)

*Superseded 2026-12-16:* criterion 7 was met one day after the window, and the report is corrected to **passed, with
criterion 7 met one day late**: [updates/2026-12-16-criterion-7-met.md](2026-12-16-criterion-7-met.md). This post stays
as written on 2026-12-15.

The two weeks after the merged-mining activation on the public testnet ended on 2026-12-15 at 08:56:26 UTC. The
report is published: [research/0013-public-testnet-report.md](../research/0013-public-testnet-report.md) (#13).

## Result

**Not passed**, because criterion 7 failed: nobody outside this project ran a node or mined and reported back. The
Sedra team decides whether that changes anything. Everything else:

| # | Criterion (short) | Result |
|---|---|---|
| 1 | Activation without a split; self-parent ban | PASS (after-ban test run 2026-12-15: an `SDM1` block was rejected) |
| 2 | Merged-mined and native blocks side by side | PASS (868,551 native, 336,980 merged-mined after activation) |
| 3 | Old nodes follow, then stop | PASS (old Go node stopped at the first merged-mined block) |
| 4 | Fresh node syncs after activation | PASS (8 min 5 s, 2026-12-04) |
| 5 | Pool pays both coins | PASS (this project's own test miners) |
| 6 | Go `sedrawallet` sends and receives | PASS |
| 7 | An outside participant | **FAIL** |
| 8 | Two weeks without a consensus failure; problems fixed | PASS with open items: no consensus failure in 14 days; three pool problems still have an unknown cause |
| 9 | (proposed addition) ZKas and Sedra in one Kaspa coinbase | PASS (167,035 shared parents; not one of the eight accepted criteria) |

## The bad news in it

- Merged mining stopped for about 85 hours in total, a quarter of the two weeks, the longest stretch 43 hours. Every
  one of these was a problem with the single testnet pool or its machines, not with the nodes: a frozen pool template,
  automatic update restarts, a weekly disk trim that stalled the Kaspa testnet node, out-of-memory errors in the pool.
  Most are fixed; three causes are still unknown.
- The pool classified about 140,000 ZKas blocks as orphaned that were not (it looked them up after the node had pruned
  them). No miner lost anything on the testnet, but the same stall on mainnet would lose real rewards; this is open
  work in the pool.
- All mining came from this project's CPU miners. No real GPU miner was tested.

## What this does NOT mean

- It does not schedule anything on mainnet. Any mainnet plan is decided with the Sedra team, and only after this
  report has been read.
- "Not passed" here is about missing outside participation, not about a consensus failure; none was found.
- Testnet coins have no value.
