# 2026-12-29: sedra-rusty 0.2.1, a maintenance release

[sedra-rusty 0.2.1](https://github.com/necatgit/sedra-rusty/releases/tag/sedra-v0.2.1) was published on 2026-12-28 at 23:55 UTC (signed tag
`sedra-v0.2.1`, built identically on two machines). It contains fixes in the mempool and in the peer-to-peer layer.

**No consensus change.** The activation scores are the same as in 0.2.0, and nodes on 0.2.0 and 0.2.1 follow the same chain:

| | DAA score | Expected (UTC) |
|---|---|---|
| Self-parent ban starts: every Sedra node must run 0.2.0 or later before this | **66,982,200** | about 2027-01-12 12:00 UTC |
| Merged mining activates | **67,155,000** | about 2027-01-14 12:03 UTC |

## What to do

- **Already on 0.2.0:** it stays valid for the activation. 0.2.1 is recommended, above all for nodes that are reachable
  from the internet: stop the node, replace the binary, start it again. No new sync.
- **Still on sedrad 2.0.0 or sedra-rusty 0.1.x:** go directly to 0.2.1 with the [upgrade guide](../docs/MAINNET-UPGRADE.md).
- **Wallet users:** nothing, unless you run your own node.

## Evidence

- Tests: 113 suites, 583 passed, 0 failed, 26 ignored (WSL); release gate passed.
- Builds: WSL Ubuntu 24.04 / Podman 4.9.3, 369 s; VM Ubuntu 26.04 / Podman 5.7.0, 639 s; identical `SHA256SUMS`.
- The change from 0.2.0 to 0.2.1 on the same data directory was tried on a local test network with almost no data, not
  yet on a node with mainnet data.

What changed: [release notes](../release/v0.2.1-notes.md).
