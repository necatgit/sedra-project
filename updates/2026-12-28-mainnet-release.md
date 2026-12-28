# 2026-12-28: sedra-rusty 0.2.0 published, merged mining activates about Thursday 14 January 2027

The mainnet node release with merged mining with Kaspa is out:
[sedra-rusty 0.2.0](https://github.com/necatgit/sedra-rusty/releases/tag/sedra-v0.2.0) (signed tag `sedra-v0.2.0`, built identically on two machines).

| | DAA score | Expected (UTC) |
|---|---|---|
| Self-parent ban starts: **every Sedra node must run 0.2.0 before this** | **66,982,200** | about 2027-01-12 12:00 UTC |
| Merged mining activates | **67,155,000** | about 2027-01-14 12:03 UTC |

The date was agreed with the Sedra team on 2026-12-19 ([#15](https://github.com/necatgit/sedra-project/issues/15)).
The score decides, not the clock; how it was computed is in the [release notes](https://github.com/necatgit/sedra-rusty/releases/tag/sedra-v0.2.0).

## What to do

- **Node runners, seeders, pools, exchanges, explorers:** install 0.2.0 and let it sync before the ban start:
  [upgrade guide](../docs/MAINNET-UPGRADE.md). This includes sedrad 2.0.0 and sedra-rusty 0.1.x.
- **Wallet users:** nothing, unless you run your own node.

## Evidence

- Tests: 113 suites, 576 passed, 0 failed, 26 ignored (WSL); release gate passed.
- Builds: WSL Ubuntu 24.04 / Podman 4.9.3, 332 s; VM Ubuntu 26.04 / Podman 5.7.0, 677 s; identical `SHA256SUMS` ([checklist](../release/v0.2.0-checklist.md)).
- Public testnet: two weeks of merged mining without a consensus failure ([report](../research/0013-public-testnet-report.md)).
- Security fixes back-ported from rusty-kaspa v2.3.0; a fresh node synced the live chain with the stricter checks.

## What it does not mean

- No pool, exchange or explorer has promised to upgrade or to merge-mine; upgrade status follows in
  [#17](https://github.com/necatgit/sedra-project/issues/17).
- Sedra does not inherit Kaspa's security: it is as secure as the hashrate that mines it.

## Next

- Upgrades of the public nodes and the seeders before the ban start; one public upgraded node today: `62.83.121.25`.
- Activation and follow-up: [#18](https://github.com/necatgit/sedra-project/issues/18).
