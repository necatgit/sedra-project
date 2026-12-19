# Public testnet report: merged mining on the Sedra testnet

Dated report for [#13](https://github.com/necatgit/sedra-project/issues/13), filled from
[testnet/PASS-REPORT-TEMPLATE.md](../testnet/PASS-REPORT-TEMPLATE.md). End numbers read 2026-12-15 13:15-13:45 UTC;
raw outputs in [research/archive/2026-12-15-0013-testnet-end-check-raw.md](archive/2026-12-15-0013-testnet-end-check-raw.md).

| | |
|---|---|
| Status | **Final**, 2026-12-15; *corrected 2026-12-16 (criterion 7, see [Corrections](#corrections))*; **accepted by the Sedra team 2026-12-19: the testnet counts as passed** ([Summary](#summary)) |
| Issue | [#13](https://github.com/necatgit/sedra-project/issues/13) |
| Criteria | SIP-0003 §3, the eight criteria the Sedra team accepted as a starting checklist (Q51), plus criterion 9 as a proposed addition (2026-11-25); the summary table quotes them word for word. *Update 2026-12-19:* the Sedra team counts criterion 9 as a pass criterion. Criterion 9 is shown as a proposed addition; whether it counts is the Sedra team's call |
| Node release | sedra-rusty [`sedra-v0.2.0-testnet.1`](https://github.com/necatgit/sedra-rusty/releases/tag/sedra-v0.2.0-testnet.1) (release commit `24511407`, signed tag; [SHA256SUMS](../release/v0.2.0-testnet.1-SHA256SUMS): archive `a32f8cd9…`, `kaspad` `c0e0d23d…`; rebuilt byte-identical on two machines) |
| Pool | Miningcore branch `sedra-merged-mining`: `0609e26d` at activation; `9b2a546d` from 2026-12-02 21:09 UTC; `6367c829` from 2026-12-14 12:34 UTC; `4e8f0e60` from 2026-12-14 15:06 UTC. Public endpoint `stratum+tcp://puddlepool.com:15555` |
| Parent network | Kaspa testnet-10 (one upstream rusty-kaspa node run by this project, `kaspad 2.1.0` on 2026-12-15) |
| Chain | sedra-testnet-10, fresh from genesis (Q52) |
| Launch | 2026-11-27 10:00:00 UTC, DAA 0 |
| Ban start | DAA 172,800, reached 2026-11-29 ~08:52 UTC |
| Activation | DAA 345,600, reached 2026-12-01 08:56:26 UTC; first merged-mined block `b4731002b65135caffa88cf8f1573f2e6afbfe4614328e1de3112aebf866e511`, DAA 347,731, 2026-12-01 09:30:52 UTC |
| End | 2026-12-15 08:56:26 UTC, 14.0 days after activation (seed1 and seed2 at virtual DAA 1,549,976, same sink `aa5b703c…`, same pruning point `11c61aac…`, monitor 08:56:22 UTC) |
| Nodes in the monitor | seed1 (this project, puddlepool.com:22211, sedra-rusty 0.2.0-testnet.1); seed2 (this project, rented server, same release); old-go (this project, Go sedrad v2.0.0, control node without merged mining) |

## Summary

| # | Criterion (SIP-0003 §3, word for word) | Result |
|---|---|---|
| 1 | Activation at the announced DAA score without a split among upgraded nodes; the self-parent ban starts `2 × finality_depth` earlier, as specified (SIP-0001 §4.5, §5). | PASS |
| 2 | Merged-mined and natively mined blocks side by side, accepted by every upgraded node. | PASS (the nodes accepted every block; the pool did not produce merged blocks for ~85 h in total, see 2 and 8) |
| 3 | Old nodes behave as predicted: before activation they follow the chain, after it they reject merged-mined blocks and stop following (only possible if Go nodes can join, see 4.2). | PASS |
| 4 | A node started from scratch after activation syncs, including the pruning proof with merged-mined headers. | PASS |
| 5 | A pool pays both coins correctly (Kaspa testnet coins and Sedra testnet coins) and per-miner addresses work. | PASS (this project's own test miners) |
| 6 | Wallets: the Go `sedrawallet` sends and receives (tested on devnet 2026-11-10, repeated here in public). | PASS |
| 7 | At least one participant outside this project runs a node or mines, and reports what they saw. | ~~FAIL~~ **PASS, met 2026-12-16**, one day after the two-week window (corrected 2026-12-16, see 7) |
| 8 | At least two weeks after activation without a consensus failure. Every problem found is fixed and re-tested. | PASS, with open items (no consensus failure in 14 days; three causes still Unknown, see 8) |
| 9 | *Proposed addition (2026-11-25, Nec), not part of the eight criteria the Sedra team accepted:* one Kaspa testnet-10 coinbase carries both a ZKas and a Sedra commitment, as the mainnet pool would after activation. Both auxiliary chains accept blocks from the same parent work, neither commitment disturbs the other, and no share is credited twice. ZKas runs as a private test chain for the testnet pool only. Reason: this combination was never tested against real nodes (SIP-0001 §9, correction of 2026-11-25). | PASS (proposed addition, not one of the eight accepted criteria) |

~~Overall: **NOT PASSED**, because criterion 7 failed (nobody outside the project took part), unless the Sedra team
agrees otherwise.~~

*Corrected 2026-12-16:* all eight accepted criteria are now met: criterion 7 on 2026-12-16, one day after the two
weeks ended, and criterion 8 with open items. Overall: **PASSED, with criterion 7 met one day late.** Whether the late
date counts is the Sedra team's call, as it is for criterion 9. The consensus side (criteria 1-4, 6) behaved as
designed; the problems found were in the pool and the hosts, not in the nodes.

*Update 2026-12-19:* the Sedra team accepted the late date for criterion 7 and counts criterion 9 as a pass criterion,
so the testnet counts as **passed**. The team notes that this concerns the result only: it does not set a mainnet
activation date, which this project and the Sedra team agree together.

## 1. Activation without a split; ban start

- **Activation (Verified):** DAA 345,600 reached 2026-12-01 08:56:26 UTC. No merged-mined block below it (monitor:
  `merged rows below 345600: 0`). seed1 and seed2 stayed on one chain: same sink at every check of the activation run
  (e.g. 09:53:37 and 09:57:33 UTC). The monitor asks seed2 for a reference chain block of seed1 every minute
  (`agreement.csv`): from the activation to the end seed2 was asked 19,801 times and missed once (Verified, monitor
  file read 2026-12-15). That one recorded
  "miss" on 2026-12-04 (DAA 605,064) was a monitor artifact after a one-block reorg at the tip; it is explained and
  excluded in section 8 (both seeds had the same sink at every poll).
- **Ban start (Verified):** DAA 172,800 reached 2026-11-29 ~08:52 UTC; at or after it no block with an `SDM1`
  coinbase commitment is on the chain (status page: `sdm1_blocks_after_ban_start` empty, 2026-12-14 23:36 UTC).
- **Ban test, after the ban start (Verified, 2026-12-15 07:22 UTC):** one native block whose own coinbase carries a
  well-formed `SDM1` commitment, mined with the kit's `sedra-testnet-miner --sdm1 --blocks 1` (binary SHA-256
  `2e5c332a…8e28`, from sedra-rusty `3c06131`) and submitted to seed1 at virtual DAA 1,544,353. Result: `block REJECTED:
  daa 1544353 Reject(BlockInvalid)`; seed1 log: `Validation failed for block 6317a2a91d8a99c833ac1dc5d14814fab190d53ef2438d1df1d1b0622411d1aa:
  coinbase carries a merged-mining (SDM1) commitment` (the message of `CoinbaseCarriesMergeMiningCommitment`,
  `consensus/core/src/errors/block.rs`). Afterwards seed1 `GetBlock 6317a2a9…` returns no block, and seed1 and seed2
  went on together (monitor). Refused at submission, so never relayed.
  **Not shown:** the before-ban half (an `SDM1` block accepted before DAA 172,800); it can no longer be done on this
  chain.
- Evidence: [activation post](../updates/2026-12-01-testnet-activation.md) (activation and ban start), monitor
  `agreement.csv`, status page, ban test output in the [end-check evidence](archive/2026-12-15-0013-testnet-end-check-raw.md).
- Result: PASS (activation, agreement and the after-ban rejection Verified; the before-ban half not shown).

## 2. Merged-mined and native blocks side by side

- Blocks from the activation to the end (monitor `blocks.csv`, by block time, 2026-12-01 08:56:26 to 2026-12-15
  08:56:26 UTC): **native 868,551, merged-mined 336,980** (Verified). All time to the end: native 1,214,199, merged-mined
  336,980. Per day (merged / native, status page, UTC days; 12-15 not shown):

  | Day | Merged | Native | | Day | Merged | Native |
  |---|---|---|---|---|---|---|
  | 12-01 | 12,743 | 74,046 | | 12-08 | 9,770 | 77,936 |
  | 12-02 | 30,006 | 56,353 | | 12-09 | **0** | 86,363 |
  | 12-03 | 31,478 | 54,777 | | 12-10 | 23,302 | 63,774 |
  | 12-04 | 31,254 | 55,233 | | 12-11 | 32,542 | 53,920 |
  | 12-05 | 32,329 | 54,096 | | 12-12 | 25,343 | 60,968 |
  | 12-06 | 32,244 | 54,185 | | 12-13 | 32,331 | 54,040 |
  | 12-07 | 8,265 | 73,475 | | 12-14 | 23,126 | 60,091 |

- **Gaps without merged blocks (Verified, monitor `blocks.csv`, gaps over 30 min):** 12-01 09:47-14:36 (no miner at
  the pool after the activation check, until this project's operator miner started), 12-07 00:19-04:06,
  **12-07 08:34 - 12-08 06:12 (21.6 h)**, **12-08 11:43 - 12-10 06:57 (43.2 h)**, 12-12 06:34-11:49, 12-14 00:22-05:24,
  12-14 07:42-09:22; none after 12-14 09:22 up to the end. About 85 h in all, roughly a quarter of the 14 days. All were pool or host problems
  (section 8); merged mining depended on one pool run by this project.
- Share per coinbase tag: all merged-mined blocks carry the testnet pool's tag (`sedra-testnet-pool`, 324,733 on
  2026-12-14 23:36 UTC); native
  blocks carry no tag except one. Largest share of merged blocks: 100 % one pool, by design of this test.
- Merged-mined blocks below the activation score: 0 (Verified).
- Every upgraded node agrees: see criterion 1.
- Difficulty when merged mining started and stopped: **not measured** (SIP-0001 §8 "difficulty swings" remains open).
- Evidence: monitor `blocks.csv`, status page `blocks_per_day`.
- Result: PASS for what the criterion asks (both kinds accepted by every upgraded node). The gaps are recorded as pool
  failures in section 8.

## 3. Old nodes

- Old nodes observed: one, Go sedrad v2.0.0 (old-go), run by this project.
- Before the first merged-mined block: old-go followed the chain (`has_reference_chain: True`, same DAA as seed1 at
  09:30 UTC on 2026-12-01).
- First miss: old-go stopped at DAA 347,731, the first merged-mined block's DAA; its first missed reference block is
  DAA 347,824 (monitor). It stayed at 347,731 to the end (monitor 2026-12-15 08:56:22 UTC); from the activation to the end
  it was asked 19,781 times and had the reference chain block 36 times, all before the first merged-mined block.
- After: old-go kept running, reported 2 peers at first; seed1 and seed2 went from 2 peers to 1 after the split
  (Inferred: old-go is no longer a useful peer). old-go logged no ban; it kept dropping the upgraded nodes with `pruning point proof validation failed: block … level is
  0 when it's expected to be …` (2,835 times between 2026-12-10 10:54 UTC, where its log now starts, and the end).
  Inferred: it rejects their pruning proof, which contains merged-mined headers, as predicted for an old node.
- Ban-test block: the after-ban `SDM1` block was refused by seed1 at submission and never relayed, so old-go never saw it (see 1).
- Evidence: activation check 2026-12-01, monitor `nodes.csv`, `agreement.csv`.
- Result: PASS.

## 4. Fresh node after activation

- First pruning point above the activation score: `9a1618951e75a1b32345caecdc9d88ac95b0d5d130b0e7e4e03798bc965c8a9b`,
  blue score 432,000, DAA 432,189, block time 2026-12-02 08:50:03 UTC; both seeds reported it. (The pruning point
  before it is the activation block itself, with no merged-mined header in its proof, so the run waited for this one.)
- Fresh node: 2026-12-04 21:07:52 UTC, release `sedra-v0.2.0-testnet.1` checked with `sha256sum -c`, empty data
  directory, only the two public seeds as peers. Headers proof received 21:07:57 (51,967 headers, 9,544 unique), 251
  levels validated, pruning point set 21:08:09, UTXO set (432,034 UTXOs) 21:12:10, IBD completed 21:15:57: **8 min
  5 s**. No ERROR or WARN line in the log.
- Merged-mined headers in the proof: 738 of the 2,102 level-0 headers (**Inferred** from seed1's `blocks.csv` for the
  2,102 blocks up to the pruning point; the node does not log header kinds).
- Agreement afterwards (Verified): 21:17 UTC the fresh node's sink was a merged-mined chain block of seed1, same pruning
  point as both seeds.
- Found on the way: GUIDE §4 used `--addpeer=puddlepool.com:22211`, but kaspad accepts IPs only; fixed in the GUIDE the
  same night.
- Evidence: node log (sanitized), monitor files, status page criterion 4.
- Result: PASS.

## 5. Pool payouts, per-miner addresses

- Test miners: three, all run by this project (single-thread CPU miners): `.operator` (since 2026-12-01 14:36 UTC,
  pays to the pool's own addresses), `.testminer` (its own `kaspatest:` and `a=sedratest:` addresses), `.noaux` (its own
  Kaspa address, no `a=`). `.actcheck` was the activation check's miner (2026-12-01, 20 min). None counts for
  criterion 7.
- Sedra payout: 5,878.64032922 SDR to `.testminer`, 2026-12-02 21:30 UTC, tx
  `9286dddf27efc550933874573dfbf5aff5e76193756841b3274e37183a5da5e2`; the node's balance for the address equals it.
- Kaspa TN10 payouts: 251.41861453 KAS to `.testminer` (tx `ec4b0235c8a95cdc03c52640e7ca892329297f9858ccdbbd6fadcc8c489d3ad9`)
  and 388.18982067 KAS to `.noaux` (tx `50797777bf06b445f8b7c6a514c58c2b82db04bb4d60384dc8b3c8ac3bd9f48a`); node
  balances equal the payments.
- PPLNS: each payment equals the miner's credited balance; over many blocks the three equal miners got close to thirds
  (KAS 225 blocks: 34.6 / 30.1 / 35.3 %; Sedra 155 blocks: 34.5 / 32.2 / 33.3 %); no block handed out more than its
  reward (0 of 233 KAS, 0 of 163 Sedra).
- A login without `a=`: `.noaux`'s Sedra share was **held** for its Kaspa address (unclaimed), not paid to anyone else
  (65 held entries, 14,599.44 SDR by 2026-12-02 21:40 UTC).
- ZKas: no miner logs in with a ZKas address, so every ZKas reward is held as unclaimed by design; the empty ZKas
  ledger is expected (checked 2026-12-14 16:15 UTC).
- Fixed on the way (section 8): Sedra aux pool without share copies (until 2026-12-01 15:57); Kaspa TN10 blocks left
  pending by a 2 x subsidy cap (fixed 2026-12-02 21:09).
- Evidence: pool `payments`, `balances`, `unclaimed_aux_rewards`; node balances read 2026-12-02 ~21:35-21:45 UTC.
- Result: PASS (Verified 2026-12-02), with this project's own test miners.

## 6. Go sedrawallet

- Wallet: Go `sedrawallet` from sedrad v2.0.0 (commit `4a1153d8`, go1.22.2), binary SHA-256
  `6b61d221c40563aebf4b07cd2bac1067a289078fa0f9f04dc0cb7ca96c107d71`, the same as a clean v2.0.0 build; two new
  throwaway wallets against seed1.
- Received: 1,000 SDR from the faucet, tx `87b88d8f1c753d23468652d37c2ce61c562899b4a7cad15ce04841f54c2a4cde`
  (DAA 645,013). Sent: 400 SDR to the second wallet, 2026-12-04 20:01:29 UTC, tx
  `5d60b1dc3b932c50170ee52a1386e966d8323d19b42fc8d10c7dadab67e98c2a` (DAA 645,113), fee 0.0001 SDR.
- Balances match: 1,000 = 400 + 599.9999 + 0.0001; seed1 and seed2 return the same UTXOs.
- Result: PASS (Verified 2026-12-04).

## 7. Outside participants

- None by the end (2026-12-15 08:56 UTC). A call for participants went out on Discord and Telegram on 2026-12-04 and
  on #13. Checked 2026-12-15 (Verified): all comments on #13 since the launch are this project's; no issue in
  sedra-project or sedra-rusty opened by anyone else since 2026-11-27; the faucet paid only this project's addresses
  (4 log entries); every block the pool found since 2026-12-01 was found by this project's miners' addresses. Discord
  and Telegram replies are not covered by this check.
- The pool's own test miners (`.operator`, `.actcheck`, `.testminer`, `.noaux`) are this project's and do not count.
- Result at the end of the window: FAIL.
- *Added 2026-12-16:* the first outside participant reported on #13 at 07:38 UTC
  ([comment](https://github.com/necatgit/sedra-project/issues/13#issuecomment-7762988670), GitHub user Blocklechain):
  they installed the published binary after checking its SHA256, synced fully from both seeds and followed the tip.
  Both seeds' logs show one outside node, connected since 04:32 UTC; it is the only outside node since the launch (the
  status page counts it under "Outside participation"; no IPs published). No outside miner yet. Result: **PASS**, one
  day after the window.

## 8. Two weeks without a consensus failure; problems fixed and re-tested

- Days after activation: **14.0** (2026-12-01 08:56:26 to 2026-12-15 08:56:26 UTC). Daily summaries: the status page's
  12-hour reports, https://testnet.puddlepool.com/reports/ (`2026-12-01-12` to `2026-12-15-00` cover the 14 days).
- **Consensus failures: none found** in the 14 days. No upgraded-node miss (the one recorded miss is a
  monitor artifact, below), no valid block rejected and no invalid block accepted by an upgraded node that we saw.
- Problems found during the test (newest first). "Fixed" means fixed and re-tested; "open" means not fixed.

| When (UTC) | Problem | Cause | Fix / state | Re-test |
|---|---|---|---|---|
| 12-14 00:20-09:22 | Pool outage: the Kaspa TN10 parent node fell behind after its pruning round and resynced for ~5 h (IBD done 05:09); no fresh templates, miners left. 05:25-09:22: 520 out-of-memory errors in the pool's block classifier; 07:44 the pool crashed, and after the automatic restart the main port hung at startup waiting for a busy KAS wallet daemon | Verified: logs. Why the TN10 node fell behind (**Verified** 2026-12-15, *corrected: an earlier note said Unknown / pruning round*): the parent node's host ran its weekly disk trim (`fstrim`, 00:18-04:32 UTC, 201.8 GiB discarded on a thin-provisioned volume); disk latency rose from ~0.5 ms to 230-415 ms and block processing nearly stopped until the trim ended. Out-of-memory Inferred: after the resync the pool classified 5,035 pending blocks, each with a request that lists every block hash from that block to the tip | Fixed: memory cap 2 -> 4 GiB (09:22); startup wallet calls now give up after 30 s and the pool starts anyway (Miningcore `4e8f0e60`, 15:06 UTC) | 15:06-15:08: the wallet was busy again, the pool came online without a wallet restart; no out-of-memory after 09:22:18 up to the end (pool log, checked 2026-12-15) |
| 12-12 06:34-11:49 | No merged blocks for 5.3 h | **Verified** (package log, pool log; *corrected 2026-12-15: an earlier draft blamed the ZKas node and called the trigger Unknown*): an automatic security update (06:34:06, C++ runtime libraries) restarted the pool, seed1, the monitor and the wallets at 06:34:09. The pool's main port then waited 06:39-11:37 for the busy Kaspa testnet wallet daemon (it answered after scanning 192,314 coin outputs), then for its nodes; online again 11:49:22. The ZKas node was not restarted; it fell behind only because nothing mined ZKas meanwhile | Fixed: services are no longer restarted by updates (12-14); the pool no longer waits more than 30 s for a wallet at startup (Miningcore `4e8f0e60`, 12-14 15:06); the wallet's coins were consolidated (finished 12-15 08:38) | 12-15 06:03 automatic updates ran and the pool, seed1 and the monitor were not restarted; the Kaspa wallet restart at 12-15 13:20:21 was ready in 2 s |
| 12-10 06:22-06:58, 12-13 06:53 | Unplanned restarts by automatic security updates: on the home host seed1 (12-10 06:55:40-47, ~7 s), old-go, the native miner, the monitor, the pool and its wallets; the Kaspa TN10 and ZKas nodes (12-10, 12-13) | Verified (package logs): the update tool restarted services after a library update | Fixed 12-14: updates still install, services are restarted only by hand. seed2 not checked | seed1 back on seed2's pruning point and sink within two monitor samples |
| 12-10 06:51 - 12-14 | ZKas blocks stayed pending (182,781 by 12-14 09:26) | Verified: first the ZKas node reported "not synced" after its restarts; then the oldest pending blocks (43,253, 12-10 06:51-23:44) were below the ZKas node's pruning point, came back header-only and stopped every classification pass | Fixed 12-14 (Miningcore `6367c829`, 12:34): the classifier pages past them; it orphaned the pruned ones itself (reward 0) | ZKas classification running again from 12:38 |
| 12-08 11:43 - 12-10 06:57 | **No merged-mined Sedra blocks for 43 h.** The pool kept submitting Sedra blocks on a frozen template (still height 956,249 on 12-09 12:00); the node accepted them but nothing merged them, so the pool orphaned all of them (35,734 on 12-09) | Verified (monitor, pool log, pool database). Why the template froze: **Unknown** (the 12-08 pool logs were rotated away before anyone looked) | Ended by the 12-10 restart. Aux template watchdog added 12-14 (`6367c829`: a stale aux template while the aux node moves -> warning, alert, resubscribe) | not shown: no stale aux template occurred between the deploy and the end (no watchdog line in the pool log) |
| 12-07 08:34 - 12-08 06:12 | No merged blocks for 21.6 h; the pool's ZKas blocks of this time were classified orphaned | Gap: **Unknown** (pool logs for 12-07 are gone). The orphan verdicts for 12-07 08:37 to 12-08 ~06:00 are right (Verified, *corrected 2026-12-15*): the monitor saw those ZKas blocks as red/non-chain or never saw them | Not checkable | — |
| 12-08 ~06:00 - 12-10 23:44 (classified 12-10 15:00 - 12-14) | **Wrong orphan verdicts for ZKas blocks** | **Verified** 2026-12-15 (pool log and pool API against the monitor, 50 blocks at each of 19 sample points): the monitor saw ~90-98 % of these pool ZKas blocks as chain blocks, but the pool classified them only days later, after the ZKas node had pruned them, and Miningcore treats a failed block lookup as "not on the chain" -> orphaned. The pool's ZKas orphan count overstates real orphans by about 140,000 blocks. No miner balance affected (no miner had a ZKas address; the reward would have been held as unclaimed) | Open (Miningcore follow-up): a classification stall longer than the node's pruning window orphans real blocks without a check; on mainnet that would lose real rewards | — |
| 12-07 00:19-04:06 | No merged blocks for 3.8 h | **Verified** 2026-12-15: the same weekly disk trim on the parent node's host (`fstrim` 00:11-03:50 UTC, 181.3 GiB); block processing fell from ~6,000 to 47-580 per 10 min until it ended | Fixed 2026-12-15: the weekly automatic trim is turned off on that host and on the other testnet host; trims are run by hand in a maintenance window | no automatic trim is scheduled any more (timer disabled, checked 2026-12-15) |
| 12-05 | Faucet wallet daemon restarted ~76 times a day | Verified: the faucet wallet held 545,267 coinbase outputs from the native miner; one balance query was 394 MB and timed out | Fixed: native miner pays to its own wallet (12-04); faucet moved to a fresh wallet (12-05) | 2 exits from 12-09 01:40 to 12-14 23:38 UTC (12-10 06:56 during the update restarts; 12-12 06:34, see that row), against ~76 a day before |
| 12-04 08:53-08:59 | Status page showed criteria 1, 2 and 8 as failed ("seed2 missed a reference chain block at DAA 605,064") | Verified: monitor artifact. The block left both seeds' chains in a one-block reorg at the tip; the monitor kept it and asked seed2, which correctly said it was not on its chain. Both seeds had the same sink at every poll | Fixed: sedra-rusty `4b442c1` (monitor drops reorged blocks; the page can ignore an explained row); the 12-hour report got a dated correction | live 2026-12-04 20:30 UTC: criteria 1 and 2 met |
| 12-04 | Status page header showed old-go's frozen DAA score, so the chain looked stopped | Verified in code: the reference node was taken from the start of a file tail | Fixed: sedra-rusty `ec1ccba` | outside check 06:57 UTC |
| 12-02 08:21-21:09 | Kaspa TN10 blocks left pending by the pool | Verified: fee-heavy TN10 rewards exceeded the classifier's 2 x subsidy cap | Fixed: Miningcore `9b2a546d` | backlog drained by 21:17, no double credit |
| 11-27 - 12-02 21:50 | No ZKas block classified (60,271 pending) | Verified: a private node without peers always reports not synced | Fixed: a local peer node for the ZKas chain | backlog classified by 22:07 |
| 12-01 15:43-15:57 | Sedra aux pool got no share copies | Verified: a pool setting was not read | Fixed: Miningcore `0609e26d` | checked on the pool API |
| 12-01 09:47-09:55 | seed1 overload: 954 native blocks rejected (`RouteIsFull`), 19 RPC timeouts, 1 Sedra block logged as rejected | Overload Inferred: seed1 at its memory limit plus wallet resyncs. The "rejected" Sedra block is explained in code (Verified, *2026-12-15*): the test miner disconnected at 09:50:21, the pool cancelled that connection's work including the in-flight aux submit (`Call canceled by the client`) and logged it as REJECTED; the node never judged the block. Open (Miningcore follow-up): a block found just before the miner disconnects can be lost | Mitigated: memory limit 4 -> 6 GiB (12-01), host RAM 16 -> 24 GiB (12-02) | no `RouteIsFull` in seed1's log from 2026-12-10 10:54 UTC (where the log now starts) to the end |
| 11-27 | ZKas share difficulty pinned too low | Verified | Fixed: Miningcore `9dcab452` | 0 of 2,672 shares rejected |
| 12-02 ~19:50 | Planned maintenance: both home hosts restarted for more memory and disk | planned | done | seeds on one sink right after |

- One more Sedra aux rejection, not in the table above because it happened once: 2026-12-10 13:42:48 UTC seed1
  refused one pool-submitted merged block with `block has invalid proof-of-work`. Cause **Unknown** (the pool takes the
  template, commitment and target together under one lock, so a stale target is ruled out). It was 1 of about 150,000
  Sedra submits from 2026-12-10 10:54 UTC to 2026-12-15 (149,985 accepted); no repeat up to the end.
- The pool's Kaspa testnet wallet held ~323,000 small coinbase outputs, which made it slow (12-12 and 12-14 startup
  hangs); it was consolidated 2026-12-14/15 and finished 2026-12-15 08:38 UTC, payouts back on.
- Still open at the end (cause Unknown): why the Sedra template froze on 12-08 (the aux template watchdog is in the
  deployed build `4e8f0e60` and has not fired since 2026-12-14 15:06); what started the 12-07 08:34 gap; the 12-10
  invalid-proof-of-work rejection. Also open: the two Miningcore follow-ups above (classification stall past the pruning
  window; a block lost on miner disconnect); difficulty swings not measured.
- Result: PASS, with open items. No consensus failure in 14 days; the problems found were fixed and
  re-tested where their cause is known. Not fully met: "every problem found is fixed" cannot be shown for the three
  causes that are still Unknown, and two pool follow-ups are open (listed above).

## 9. Triple coinbase: Kaspa parent with ZKas and Sedra commitments (proposed addition)

- Setup: the pool merges ZKas (a private ZKas test chain for this pool only, `kaspad 2.0.1 (zkas-v1.0.14)`) and
  Sedra under Kaspa testnet-10 parents.
- Shown (Verified): the first merged-mined Sedra block `b4731002…` and ZKas block `a854e53f…` share the Kaspa TN10
  parent prefix `55740b66974b5128` (parent block #637,814,653 `55740b66…`, accepted by the TN10 node, pool log
  2026-12-01 09:30:53). Monitor `shared_parents.csv`: **167,035** Kaspa parents produced both a Sedra and a ZKas block
  from the first merged block to the end (Verified, read 2026-12-15).
- Payload within Kaspa's 204-byte limit (Verified 2026-12-15): a pool parent block on the TN10 node
  (`e5589da3…`) has a coinbase payload of **193 bytes**, of which 140 are extra data: the node's version prefix, the
  pool tag `sedra-testnet`, the ZKas commitment (`ZKM1` + 64 hex characters) and the Sedra commitment (`SDM1` + 43
  base64url characters). 11 bytes to spare.
- No interference (Verified for 2026-12-10 10:54 UTC to the end, where the pool log now starts; earlier logs rotated):
  167,460 parent blocks, 143,339 Sedra and 215,557 ZKas aux blocks accepted by the nodes; 0 ZKas rejections; 2 Sedra
  rejections, neither about a tag or commitment: one `block has invalid proof-of-work` (2026-12-10 13:42, see 8) and one
  submit that failed inside the pool on an out-of-memory error (2026-12-14 05:27, the outage in 8).
- No double credit: per share and per chain one credit (pool accounting checked 2026-12-02 for KAS, Sedra and ZKas).
- ZKas payouts: none, by design (no miner gives a ZKas address; rewards held as unclaimed).
- Result: PASS (proposed addition; whether it counts is for the Sedra team).

## Open items and things not shown

- ~~Nobody outside this project took part (criterion 7).~~ *Corrected 2026-12-16:* one outside node reported on 2026-12-16 (section 7); no outside miner took part. All mining was this project's CPU miners; no real GPU miner was
  tested at the pool, and pool share rejections after its swarm retarget were not re-checked with one.
- Merged mining depended on a single pool run by this project; its outages (about 85 h without merged blocks) say
  nothing about the nodes but a lot about running a merged-mining pool.
- Kaspa mainnet as the parent: not tested (Kaspa testnet-10 only). ZKas only on a private test chain, not on a public
  ZKas network. A large pool joining and leaving: not tested. Difficulty swings: not measured.
- The ban test's before-ban half (an `SDM1` native block accepted before the ban start); the after-ban half passed
  on 2026-12-15.
- Causes still Unknown: the frozen Sedra template (12-08), what started the 12-07 08:34 gap, and the 12-10
  invalid-proof-of-work rejection. (Explained on 2026-12-15: the 12-07 night and 12-14 parent-node stalls, the weekly
  disk trim; the 12-12 stall, an automatic update restart; the 12-08 to 12-10 ZKas orphans, wrong verdicts after
  pruning.)
- The pool's ZKas orphan count overstates real orphans by about 140,000 blocks (wrong verdicts, section 8).
- ~~From the first outside report (2026-12-16): peer discovery through the DNS seeder was not exercised (the reporter
  used `--addpeer`), and `kaspad --version` prints the version but exits non-zero, which can trip setup scripts.~~
  *Both answered 2026-12-16:*
  - DNS seeder: the testnet has none, in the Rust and the Go node alike, so a new node needs `--addpeer`
    (**Verified**; evidence in the [guide, section 4](../testnet/GUIDE.md#4-run-a-node)).
  - `--version`: kaspad's argument handling exits 1 for everything the argument parser returns as an error, and that
    includes `--version` and `--help`; upstream rusty-kaspa v1.0.1 has the same code (`kaspad/src/args.rs:393-401`).
    Fixed with a test in sedra-rusty `dev` ([`df74fb6d`](https://github.com/necatgit/sedra-rusty/commit/df74fb6d));
    `0.2.0-testnet.1` still exits 1, the next release carries the fix.
- 167 CPU-miner submits during the 2026-12-01 activation check got no answer; the miner and pool logs of that day are
  gone (Inferred: in flight during the seed1 overload and the 09:50:21 disconnect).

## Corrections

- *2026-12-16:* criterion 7 changed from FAIL to PASS (met one day after the two-week window), and with it the overall
  result, from NOT PASSED to PASSED with criterion 7 met one day late. Evidence: the report on
  [#13](https://github.com/necatgit/sedra-project/issues/13#issuecomment-7762988670) and the seed logs (section 7).

## What this does NOT mean

- Passing the testnet does not schedule merged mining on mainnet. A mainnet activation date is chosen with the Sedra
  team after this report (SIP-0001 §5), if at all. *(2026-12-19: the date is being discussed with the Sedra team; none is set.)*
- It does not mean Sedra inherits Kaspa's security (SIP-0001 §2).
- Testnet hashrate, pools and participants say little about who would merge-mine on mainnet; here one outside node and no
  outside miners.
- The pool problems found here were fixed in this project's testnet pool; they say nothing about other pools.
- Testnet coins have no value.
