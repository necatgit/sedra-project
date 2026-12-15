# Testnet end check, 2026-12-15 (raw outputs for the pass report, #13)

Read-only checks after criterion 8 ended, run by Claude for Nec on 2026-12-15 between 07:15 and 13:45 UTC, except
the ban test, which submitted one block to seed1 at 07:22 UTC on Nec's go. Outputs are quoted as returned; host
names, internal addresses and file paths of this project's machines are shortened (`MONITOR/` is the monitor's data
directory). This file is kept as recorded and is not edited later. The report:
[research/0013-public-testnet-report.md](../0013-public-testnet-report.md).

## End of criterion 8

Activation 2026-12-01 08:56:26 UTC = unix 1796115386; end = activation + 14 x 86,400 s.

```
end unix 1797324986 = Tue Dec 15 08:56:26 AM UTC 2026
```

Last monitor reading before the end (`MONITOR/nodes.csv`; columns unix_time, node, status, network, virtual_daa_score,
sink, pruning_point, block_count, is_synced, peers, server_version, error):

```
1797324982,seed1,ok,testnet-10,1549976,aa5b703ce3a10fcf58e8445dd30ce16bc389cef04a3f8b1a209cb32b64f7f83c,11c61aac43b039ddd878c20ec64e112d745dd906ce3fb9efa9280977712c0546,248748,1,2,1.0.1,
1797324982,seed2,ok,testnet-10,1549976,aa5b703ce3a10fcf58e8445dd30ce16bc389cef04a3f8b1a209cb32b64f7f83c,11c61aac43b039ddd878c20ec64e112d745dd906ce3fb9efa9280977712c0546,248748,1,1,1.0.1,
1797324982,old-go,ok,sedra-testnet-10,347731,9eef77a8a263c494fef0969f612ea993d9c1c390a0e9016c6acf0c6b02bf266d,a11613897b6649045191deafca143947edb107ffeefafa71246707a30d66dae5,263973,0,2,2.0.0,
```

## Blocks (criterion 2)

`MONITOR/blocks.csv`, counted by block time (column timestamp_ms), activation to end, then all time to end:

```
merged 336980
native 868551
--- all time up to end
merged 336980
native 1214199
```

Gaps over 30 minutes between merged-mined blocks, activation to end:

```
2026-12-01 09:47:06 -> 2026-12-01 14:36:03 289 min
2026-12-07 00:19:20 -> 2026-12-07 04:06:02 227 min
2026-12-07 08:34:36 -> 2026-12-08 06:12:37 1298 min
2026-12-08 11:43:34 -> 2026-12-10 06:57:45 2594 min
2026-12-12 06:34:08 -> 2026-12-12 11:49:49 316 min
2026-12-14 00:22:04 -> 2026-12-14 05:24:49 303 min
2026-12-14 07:42:56 -> 2026-12-14 09:22:30 100 min
```

## Agreement (criteria 1, 3, 8)

`MONITOR/agreement.csv` (unix_time, hash, daa_score, node, present, is_chain_block), activation to end; a miss is
`present` or `is_chain_block` not 1. The only miss by an upgraded node:

```
MISS 1796374777,3ed11a03de98ba269ed7a8a708276c10387ead44e4ef3ff17f046fc8b882556b,605064,seed2,1,0
seed2 rows 19801 miss 1
old-go rows 19781 miss 19745
```

The seed2 row is the 2026-12-04 monitor artifact explained in the report (section 8).

## Ban test after the ban start (criterion 1)

```
binary sha256: 2e5c332a2c7a435526914a522d0a1c70db0da3053d0c9699523108b27b6d8e28
"networkName":"sedra-testnet-10",
"virtualDaaScore":"1544353",
start 2026-12-15 07:22:15 UTC
node grpc://127.0.0.1:22210 network testnet-10 virtual DAA score 1544353, 1 threads
block REJECTED: daa 1544353 Reject(BlockInvalid)
done: 0 accepted, 1 rejected
miner exit: 0
```

Command: `sedra-testnet-miner --rpc grpc://127.0.0.1:22210 --address <the native miner's test address> --blocks 1
--threads 1 --sdm1`, against seed1. seed1's log:

```
2026-12-15 07:22:17.152+00:00 [WARN ] Validation failed for block 6317a2a91d8a99c833ac1dc5d14814fab190d53ef2438d1df1d1b0622411d1aa: coinbase carries a merged-mining (SDM1) commitment
2026-12-15 07:22:17.154+00:00 [WARN ] The RPC submitted block triggered an error: coinbase carries a merged-mining (SDM1) commitment
```

Afterwards `sedractl GetBlock 6317a2a9… false` on seed1: `"block": null`.

## Old node (criterion 3)

old-go's log, 2026-12-10 10:54 UTC (start of the kept log) to the end, lines with ban/disconnect/invalid, counted
(peer IDs and addresses shortened):

```
 2835 [INF] PROT: Disconnecting from <…> (reason: pruning point proof validation failed: block H level is 0 when it's expected to b…
```

No line with "ban".

## Triple coinbase (criterion 9)

```
shared parents before end: 167035
```

Pool log, 2026-12-10 10:54 UTC (start of the kept log) to the end:

```
 143339 (SEDRA Aux)   Aux daemon ACCEPTED
 215557 (ZKAS Aux)    Aux daemon ACCEPTED
 167460               Daemon ACCEPTED parent block
      2  (SEDRA Aux)  Aux daemon REJECTED
      0  (ZKAS Aux)   Aux daemon REJECTED
```

The two Sedra rejections: 2026-12-10 13:42:48 (`SEDRA aux block submission failed: Block was not submitted: block is
invalid [BlockInvalid]`; seed1: `Validation failed for block 859ffae7a0cf202904577941002b5444800b2003129612865a54ce561bae6b7d:
block has invalid proof-of-work`) and 2026-12-14 05:27:41 (`OutOfMemoryException ... while submitting SEDRA aux
block`, inside the pool).

Coinbase payload of a pool parent block on the Kaspa TN10 node (`GetBlock e5589da300bda1f8011fb4f576cb48aacd1fac9d2e3b9aa2c4bb7764ed6798b9 true`):

```
payload bytes 193
extra data bytes 140
extra 2.1.0/2.1.0.sedra-testnetZKM1697f38bfefcc6d0b2fb119bceaa142970f56e7965df4a9460cdb4bbaa302f1acSDM1qmC6D7_4Zkjedabc_rWgUN_l9vwH6bgehRR6APo_x1M
```

Node versions (`--version`): Kaspa TN10 parent `kaspad 2.1.0`; ZKas test node `kaspad 2.0.1 (zkas-v1.0.14)`; seed1
`kaspad 0.2.0-testnet.1 (rusty-kaspa v1.0.1, commit 24511407f157)`.

## Pool after the 2026-12-14 fixes (criterion 8)

```
OutOfMemoryException lines 2026-12-14 09:22 to end: 2 (both 09:22:18, one error, before the restart with the new limit)
aux template watchdog lines 2026-12-14 12:34 to end: 0
RouteIsFull on seed1 2026-12-10 10:54 (start of the kept log) to end: 0
```

## Outside participants (criterion 7)

- #13 comments since 2026-11-27 (`gh api repos/necatgit/sedra-project/issues/13/comments?since=2026-11-27T00:00:00Z`):
  5, all by `necatgit`.
- Issues opened since 2026-11-27 by anyone other than `necatgit`: none in sedra-project, none in sedra-rusty.
- Faucet log: 4 entries, all to this project's own addresses.
- Pool `blocks` table since 2026-12-01: blocks found only by this project's miners' addresses.
- Not covered: replies on Discord and Telegram.
