# Sedra project: merged mining and a second node

The public home of the work: research, decisions, roadmap, proposals, questions and answers, release notes and
updates. Code lives in [sedra-rusty](https://github.com/necatgit/sedra-rusty) (the Rust node). This repository was
called `sedra-merged-mining` until 2026-11-15. *Correction 2026-11-21:* links with that old name no longer
redirect here. The repository was recreated under the same name on 2026-11-21 so that commits removed from its history
before publication cannot be reached (see
[research/archive/2026-11-07-go-node-audit/kaspad-go-fixes-held-private.md](research/archive/2026-11-07-go-node-audit/kaspad-go-fixes-held-private.md));
issues #1-#30 were moved over with their numbers and comments.

An open proposal and development effort to let **Sedra (SDR)** be **merged-mined with Kaspa (KAS)**, the way ZKas
already is. Kaspa miners would then secure Sedra with the same work they already do, at no extra cost.

Everything about this project happens in the open: the plan, the proposals, the code, the timeline and the
problems along the way.

## Why

Sedra uses kHeavyHash, the same proof-of-work as Kaspa, so it competes with Kaspa for the same ASICs. Most of that
hashrate goes to Kaspa, which leaves Sedra with a small hashrate. A small hashrate makes a chain cheaper to attack
and less attractive to miners, pools and exchanges.

Merged mining lets a Kaspa miner earn SDR as well without giving up any KAS. Sedra blocks can then be secured by
Kaspa-level work, while normal Sedra mining keeps working as before.

## What would change (draft)

| Area | Plan |
|---|---|
| Block validity | A block is valid if its own proof-of-work meets the target **or** it carries a valid AuxPoW proof from a Kaspa block that commits to it ("dual acceptance", the same design as ZKas) |
| Emission / supply | **No change** |
| Difficulty adjustment | No change planned; to be tested against merged-mining hashrate swings |
| Treasury | Not part of this proposal |

The full specification is in [proposals/SIP-0001-merged-mining.md](proposals/SIP-0001-merged-mining.md). It is a
draft: reviewed by Nec on 2026-11-09 and open for public comment. The plan for the public testnet that has to come
before any activation is [SIP-0003](proposals/SIP-0003-public-testnet.md) (draft, open for public comment in [necatgit/sedra-sips](https://github.com/necatgit/sedra-sips) since 2026-11-17).

## How to follow along

- **[ROADMAP.md](ROADMAP.md)**: phases, current status and target dates
- **[updates/](updates/)**: dated progress updates, newest first
- **[research/](research/)**: findings with evidence anyone can check
- **[QUESTIONS.md](QUESTIONS.md)**: open questions, who was asked, and the answers
- **[TIMELINE.md](TIMELINE.md)**: how long each milestone took from the start, and how much AI work went into it
- **[AGENTS.md](AGENTS.md)**: the working rules, including how claims are verified
- **Issues**: one issue per piece of work. Anyone can comment, ask questions or point out problems
- **Watch** this repository on GitHub to get notified of new updates and releases

## Who

Developed by **Nec** ([@necatgit](https://github.com/necatgit)).

**Disclosure:** Nec holds about 250M SDR (roughly 1% of circulating supply) and has a direct interest in Sedra
succeeding. This proposal creates no new coins for Nec: no premine, no developer fee. Nec will not sell SDR from the
public announcement of the activation date until 30 days after activation.

## How this project is built

This project is developed together with an AI, and that is stated openly.

**Claude** (an AI model by Anthropic, used through Claude Code) does most of the hands-on work: the research and code
reviews, the Rust node code and its tests, setting up and running the test environment, measuring, and writing the
documentation, proposals and progress updates. Commits it writes carry a `Co-Authored-By: Claude` line.

**Nec** leads the project: sets the goals and priorities, makes every decision that matters (such as the move to the
Rust codebase), reviews the results, talks to the Sedra team and the community, and provides the infrastructure:
the hardware, the test server, and the pool that runs Sedra and Kaspa nodes.

Because AI output can be wrong in the same confident tone as when it is right, the work follows strict checking rules
([AGENTS.md](AGENTS.md)):

- Expected values in tests come from Sedra's own Go code or from the real chain, never from the new code itself.
- Every new test is shown to fail when the rule it guards is deliberately broken.
- Findings are labelled Verified, Inferred or Unknown, with evidence anyone can re-check in [research/](research/).
- Nothing touches the live network, wallets or the pool's production systems without Nec's explicit approval.

How much time and AI work each milestone took is recorded in [TIMELINE.md](TIMELINE.md).

## Status

**Phase 2, step 1 is done: the Rust node is released and runs as a public node** (no fork, exactly Sedra mainnet's
current rules). It carries Sedra's network, block rewards and both v2.0.0 relaunch rules, checked against sedrad and
real Sedra blocks (M1-M4, M6, M8), synced the live chain with exactly the same state as the Go node (M5, M7), carries
the security fixes from later Kaspa releases (#29) and passed a seven-day run next to a Go node (M9, 2026-11-14:
10,064 checks, 0 alerts, 0 differences).

- **Mainnet merged mining is scheduled** (2026-12-28): [sedra-rusty 0.2.0](https://github.com/necatgit/sedra-rusty/releases/tag/sedra-v0.2.0) activates merged
  mining with Kaspa at DAA score **67,155,000** (about 2027-01-14 12:03 UTC). **Every Sedra node must run 0.2.0
  or later before DAA score 66,982,200** (about 2027-01-12 12:00 UTC): [upgrade guide](docs/MAINNET-UPGRADE.md).
- **Latest release:** [sedra-rusty 0.2.1](https://github.com/necatgit/sedra-rusty/releases/tag/sedra-v0.2.1) (2026-12-28), a maintenance release with mempool and
  peer-to-peer fixes and no consensus change; recommended for every node, 0.2.0 stays valid ([notes](release/v0.2.1-notes.md)).
- **Releases:** [sedra-rusty v0.1.0](https://github.com/necatgit/sedra-rusty/releases/tag/sedra-v0.1.0) (2026-11-14)
  and [v0.1.1](https://github.com/necatgit/sedra-rusty/releases/tag/sedra-v0.1.1) (tagged 2026-11-14, release published 2026-11-15, docs and build script
  only). Signed tags, and the same bytes rebuilt on two machines; how to check: `docs/RELEASE.md` in sedra-rusty.
- **Public node:** P2P only, running since 2026-11-14; outside nodes have connected to it since 2026-11-15. It runs on the same physical host
  as Nec's pool PuddlePool, so it is an independent node but not independent hardware. Since 2026-12-23 this project's
  **main public node** runs on separate hardware, the rented testnet server: `62.83.121.25:22111`, sedra-rusty 0.2.1 since 2026-12-28
  ([SIP-0002](proposals/SIP-0002-network-resilience.md) Stage 1, #30; SIP-0002 is a staged draft since 2026-11-25).
- **Security advisory for Sedra node operators** (published 2026-11-21): sedrad v2.0.0 nodes with the RPC or P2P port
  open to the internet can be frozen or crashed from outside; no fixed release yet. Protection steps:
  [research/0007 advisory](research/0007-sedrad-v2.0.0-advisory.md).
- **Next:** the public testnet with merged mining ([SIP-0003](proposals/SIP-0003-public-testnet.md), #13). The kit
  (guide, runbook, report template, tools) is ready since 2026-11-20 ([testnet/](testnet/README.md)); the Sedra team
  agreed in writing on 2026-11-24 to its duration and pass criteria (Q51, SIP-0003 as it stands) and to a fresh test
  chain, so Q52 no longer holds up the launch. The Sedra team announced 1 December as the start on 2026-11-26 (confirmed on [#13](https://github.com/necatgit/sedra-project/issues/13#issuecomment-7192048626)); on 2026-11-26 Nec moved
  the chain start to **2026-11-27 10:00 UTC** (same release, same heights) so that merged mining switches on about
  2026-12-01 ([testnet/OVERVIEW.md](testnet/OVERVIEW.md) D4). **The test chain is running since 2026-11-27 10:00 UTC**
  ([start report](updates/2026-11-27-testnet-chain-started.md), status <https://testnet.puddlepool.com>); **merged
  mining active since 2026-12-01** (activation 08:56 UTC, first merged-mined block 09:30 UTC, old Go node stopped
  there as predicted; [activation post](updates/2026-12-01-testnet-activation.md)). The testnet node release `0.2.0-testnet.1` was
  **published as a pre-release on 2026-11-25** ([sedra-v0.2.0-testnet.1](https://github.com/necatgit/sedra-rusty/releases/tag/sedra-v0.2.0-testnet.1): signed tag, tested and rebuilt
  identically on two machines, [checklist](release/v0.2.0-testnet.1-checklist.md)) after a rehearsal on the real hosts
  ([testnet/REHEARSAL.md](testnet/REHEARSAL.md)). *Update 2026-12-15:* **the two weeks ended 2026-12-15 08:56 UTC and the
  [testnet report](research/0013-public-testnet-report.md) is published: not passed**, because nobody outside this
  project took part (criterion 7); no consensus failure was found, and merged mining stopped for about 85 h in total
  because of pool and host problems. Any next step is decided with the Sedra team. Latest summary:
  [updates/2026-12-15-testnet-report.md](updates/2026-12-15-testnet-report.md). *Corrected 2026-12-16:* **criterion 7 is met, one day
  after the window**: the first outside participant synced a node from both seeds and reported on #13, so the report
  now reads **passed, with criterion 7 met one day late**; whether the late date counts is the Sedra team's call
  ([post](updates/2026-12-16-criterion-7-met.md)). *Update 2026-12-19:* **the Sedra team accepted the result: the testnet counts
  as passed**, criterion 9 included; no mainnet activation date is set yet, it is agreed with the team
  ([post](updates/2026-12-19-testnet-accepted.md)).

**Step 2, the merged-mining fork, is implemented and tested but not active anywhere** (M10, branch `m10-auxpow`,
2026-11-10): the verifier, the proof as a header field, P2P and mining RPC, the activation gate (`never` on every
network) and the self-parent ban, tested by fuzzing, a two-node sync and an end-to-end run through a pool on a local
test network (401 of 401 merged-mined blocks accepted). Activation needs a date agreed with the Sedra team.

The merged-mining code runs only on local test networks; nothing in it is active on the live Sedra network. The
public node runs the released step-1 node, with the same rules as the Go node, and takes part in the live network like
any other node.
