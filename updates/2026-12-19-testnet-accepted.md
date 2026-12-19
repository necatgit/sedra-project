# 2026-12-19: the Sedra team accepts the testnet result: passed

On 2026-12-19 the Sedra team accepted the [public testnet report](../research/0013-public-testnet-report.md#summary):
criterion 7 (an outside participant), met on 2026-12-16, one day after the two weeks ended, counts, and so does the
proposed criterion 9 (one Kaspa coinbase carrying both a ZKas and a Sedra commitment). **The merged-mining testnet
therefore counts as passed.**

## What this means

- SIP-0001 merged mining worked on a public test network for more than two weeks: activation without a split, merged
  and native blocks side by side, old nodes stopping as designed, a fresh node syncing after activation, and no
  consensus failure. The problems found were in this project's pool and hosts, and are listed in the report.
- The team also confirmed its written reply of 2026-11-23 as final; [QUESTIONS.md](../QUESTIONS.md) now cites it as
  the team's approved reply.

## What it does not mean

- **No mainnet activation date is set.** The team notes that accepting the result does not set one; the date is agreed
  between the Sedra team and this project, and announced well ahead together with the node release and the
  [upgrade guide](../docs/MAINNET-UPGRADE.md) (draft).
- No outside miner has joined the testnet yet; one outside node has.

## Next

- Prepare the mainnet node release and test it on the testnet, which keeps running
  ([status](https://testnet.puddlepool.com)).
- Agree the activation date with the Sedra team, then fill in and publish the upgrade guide.
