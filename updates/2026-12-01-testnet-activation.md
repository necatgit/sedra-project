# 2026-12-01: merged mining is active on the Sedra testnet

The Sedra public testnet (`sedra-testnet-10`, test coins with no value) switched on merged mining today. The first
merged-mined Sedra block was accepted, and the unchanged Go node stopped following at that block as planned. During
the hour after, the seed node at puddlepool.com was overloaded for eight minutes, and one merged-mined block was
rejected. The overload is described below and is still being investigated.

Issue: [#13](https://github.com/necatgit/sedra-project/issues/13). Status page: <https://testnet.puddlepool.com>.

## What happened (UTC)

| When | What | Label |
|---|---|---|
| 2026-11-29 08:52:43 | Ban start reached (DAA 172,800). Check at 09:31: the seed nodes and the old Go node were on the same tip, and no block with an `SDM1` commitment in its own coinbase was accepted after the ban start | Verified |
| 2026-12-01 08:56:26 | Activation reached (DAA 345,600) | Verified |
| 07:00 to 09:30 | Nobody mined at the testnet pool | Verified (pool log) |
| 09:30:53 | The operator's own CPU test miner was started at the pool, as the check planned for the case of no outside miners | Verified |
| 09:30:53 | First merged-mined Sedra block accepted, DAA 347,731, on Kaspa testnet-10 parent block #637,814,653 | Verified |
| 09:30:53 onward | The old Go node (unchanged sedrad v2.0.0) stays at DAA 347,731: it did not accept the first merged-mined block, as predicted (criterion 3) | Verified |
| 09:47 to 09:55 | The seed node at puddlepool.com (seed1) was overloaded. One merged-mined Sedra block was rejected at 09:50:27, while the pool's calls to the node were being cancelled | Verified (cause: see below) |
| 09:58 | Recovered on its own. Both seed nodes were on the same tip again, and native blocks were accepted | Verified |

## The first merged-mined block

- Sedra block `b4731002b65135caffa88cf8f1573f2e6afbfe4614328e1de3112aebf866e511`, DAA 347,731.
- Kaspa testnet-10 parent block #637,814,653,
  `55740b66974b5128bf1cb00a261b16f6710797d74433f9c2b51fc4bd9e2ff964`. The same Kaspa parent also carried a ZKas
  test-chain block.
- It was mined by the operator's CPU test miner, paying to the pool's own testnet addresses. No outside miner had
  joined yet.

## Pass criteria (SIP-0003), as of 2026-12-01 10:01 UTC

From the public <https://testnet.puddlepool.com/status.json> (`generated` 1796119301):

- Criterion 1 (activation without a split): **met**.
- Criterion 2 (merged-mined and native blocks side by side, accepted by every upgraded node): **met**.
  `blocks_since_activation` was 3,303 native and 736 merged-mined.
- Criterion 3 (the old node follows until the first merged-mined block, then stops): **met**. old-go's
  `virtual_daa_score` is 347,731 and `has_reference_chain` is false.
- Proposed criterion 9 (one Kaspa parent carries both a Sedra and a ZKas block): **met**, with 376 such parents.
- Criteria 4 to 7: **open**.
- Criterion 8 (two weeks after the activation without a consensus failure): **running**. It started at 08:56 UTC
  today, so it ends 2026-12-15 at the earliest.

The block hashes above can be looked up on any `sedra-testnet-10` node, for example one started with the
[guide](../testnet/GUIDE.md).

## The overload at 09:47 to 09:55

What was seen (**Verified**, from the operator's logs):

- The native CPU miner on seed1 had 954 blocks refused with `RouteIsFull` and 19 with `RPC request timeout`.
- The pool had three calls cancelled. One Sedra block it submitted was rejected; the log line gives no reason.
- The host's load average reached 16.6, and it was swapping.
- seed1's service hit its 4 GiB memory limit: the cgroup counted 43,335 `max` events by 10:00.

What it probably means (**Inferred**):

- The same bursts of refused native blocks happened earlier. One was on 2026-12-01 at 02:50 (834 refused), before
  the activation; others were on 11-30 at 10:10, 15:40 and 16:20.
- Each burst came at the same time as a restart and resync of the operator's testnet wallet daemons (the faucet
  wallet and the pool's Kaspa wallet).
- The faucet wallet receives every block of the native CPU miner, so it holds a very large number of small outputs,
  and it keeps running into its own memory limit.
- So the overload looks like an operator setup problem: wallets and seed1 near their memory limits on a shared host.
  It does not look like a fault in the merged-mining rules. The one rejected block came during cancelled calls, not
  from a consensus rule; its exact reason is **Unknown**.

What happens next: the fix is being chosen. Options include more memory for the host, a higher memory limit for
seed1, and paying the native miner to an address no wallet daemon has to keep in sync. This post will get a dated
note when it is done.

*Update 2026-12-01 10:15 UTC:* seed1's memory limit was raised from 4 GiB to 6 GiB at 10:13 UTC, with no restart.
In the next 90 seconds it did not hit the limit again and no native block was refused. The faucet wallet's growth is
not fixed yet, and the "keep hashrate low" request below still applies.

## Mining now

The pool is open for merged mining: Kaspa testnet-10 miners at `stratum+tcp://puddlepool.com:15555` earn Kaspa
testnet coins and Sedra testnet coins from the same work. See [GUIDE §7](../testnet/GUIDE.md) for the login format.
Test coins have no value.

For now, please still keep your hashrate low: a CPU, or one GPU at reduced intensity. The 11-27 note in GUIDE §7
expected this to settle after activation, but it has not yet. Sedra's difficulty only rises once miners mine, and at
09:30 the pool still gave our CPU test miner a share difficulty of 0.00044, which made every share a Sedra block.
Together with the overload above, a fast GPU now would mostly load seed1 (**Inferred**). This will be lifted with a
dated note once the overload fix is in.

## What this does NOT mean

- It does not mean the testnet passed. Criteria 4 to 8 are open or still running, and criterion 8 needs two weeks.
- It does not show merged mining with outside miners yet. Every merged-mined block so far came from the operator's
  own CPU test miner.
- The overload cause above is an inference from timing and memory counters. It is not yet proven.
- It says nothing about Sedra mainnet, a mainnet date, prices or listings. Nothing in the testnet touches mainnet.
