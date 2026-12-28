# Sedra public testnet: participant guide

| | |
|---|---|
| Status | *Update 2026-12-19:* the Sedra team accepted the result: the testnet counts as **passed** ([report](../research/0013-public-testnet-report.md#summary)); the testnet keeps running. *Corrected 2026-12-16:* criterion 7 is met one day late: the first outside participant synced a node from both seeds and reported on [#13](https://github.com/necatgit/sedra-project/issues/13#issuecomment-7762988670); the report now reads **passed, with criterion 7 met one day late** ([corrections](../research/0013-public-testnet-report.md#corrections), [post](../updates/2026-12-16-criterion-7-met.md)). Miners from outside are still wanted. *Update 2026-12-16 (before the correction):* **running, merged mining active since 2026-12-01.** The two weeks SIP-0003 asks for ended 2026-12-15 and the [report](../research/0013-public-testnet-report.md) is published: not passed, because nobody outside this project ran a node or mined (criterion 7). The testnet keeps running, and outside participants are still wanted ([Quick join](#quick-join)). *Earlier status:* **Running since Fri 2026-11-27 10:00 UTC** (chain started from genesis on time, ([start report](../updates/2026-11-27-testnet-chain-started.md))); merged mining switches on about **Tue 2026-12-01**, the start day the Sedra team announced on 2026-11-26 ([#13](https://github.com/necatgit/sedra-project/issues/13#issuecomment-7192048626)); the earlier chain start (same release, same heights) was decided by Nec on 2026-11-26 ([OVERVIEW.md](OVERVIEW.md) D4); the Sedra team agreed in writing on 2026-11-24 to SIP-0003 as it stands (Q51), and the fresh chain makes Q52 no longer a condition ([OVERVIEW.md](OVERVIEW.md) D4). Node release `0.2.0-testnet.1` published as a pre-release 2026-11-25. Seed and pool addresses in sections 1 and 7 (*2026-11-27, corrected the same day:* seed1 is `puddlepool.com:22211` and the pool `stratum+tcp://puddlepool.com:15555`; an earlier note here said seed1 would not be published and the pool address would follow later) |
| Process | [SIP-0003](../proposals/SIP-0003-public-testnet.md): what the testnet must show. [SIP-0001](../proposals/SIP-0001-merged-mining.md): the merged-mining rules being tested |
| Questions, problems | GitHub issue in this repository, template "Testnet report" (section 8) |

The testnet is a separate network where merged mining of Sedra with Kaspa runs in public before anyone decides about
mainnet. You can run a node, mine natively or merged, use the wallet, and report what you see. **Testnet coins have no
value and never will.** Never use a mainnet wallet, key or address on the testnet.

## Quick join

*Added 2026-12-16.* The short way in; each step points to the section with the details.

1. **Mine, no node needed (fastest).** Point a Kaspa stratum miner (kHeavyHash) at
   `stratum+tcp://puddlepool.com:15555` with user `kaspatest:YOUR_KASPA_TN10_ADDRESS.rig1` and password
   `a=sedratest:YOUR_SEDRA_TESTNET_ADDRESS`. A CPU or one GPU at reduced intensity; **no Kaspa ASICs**. No Sedra
   address yet? Leave the password out: the pool holds your Sedra share for your Kaspa address.
   [Section 7](#7-mine-merged-kaspa-testnet-10-and-sedra-testnet-at-once).
2. **Get the two addresses.**
   - Sedra testnet: `sedrawallet create --testnet`, then `start-daemon` and `new-address` ([section 5](#5-wallet)).
     The wallet needs a Sedra testnet node to talk to ([section 4](#4-run-a-node)), but the node does not have to be
     synced first (**Verified** 2026-12-16: `new-address` gave a `sedratest:` address from a node started seconds
     before, with no peers).
   - Kaspa testnet-10, no node needed: rusty-kaspa's `kaspa-wallet`. Build it with Rust and the packages from
     [section 3](#3-get-the-node) (**Inferred**: the same build tools as the node; the test machine had them all
     already). Kaspa v2.3.0 needs Rust 1.95 or newer. It took about 3 minutes on 8 threads (v2.1.0):
     ```
     git clone --depth 1 -b v2.3.0 https://github.com/kaspanet/rusty-kaspa && cd rusty-kaspa
     cargo build --release --bin kaspa-wallet
     ./target/release/kaspa-wallet
     ```
     At its `$` prompt type `network testnet-10`, then `wallet create`, and answer the questions (Enter skips the
     optional ones; choose a password and write down the mnemonic). It prints your `kaspatest:` deposit address;
     `address` shows it again later. (*Updated 2026-12-16:* this said a route without your own node was **Unknown**;
     **Verified** the same day with v2.1.0 and no Kaspa node anywhere: the wallet showed "not connected" throughout
     and still printed the address. *Updated 2026-12-28:* the same steps **Verified** with v2.3.0.) Go `kaspawallet --testnet` (v0.12.23) works too but needs a Kaspa testnet-10
     node to connect to (**Verified** 2026-12-16: without one its daemon stops).
   - You need no coins to mine. To try sending, ask the faucet: an issue with the template "Testnet report", type
     "faucet", and your `sedratest:` address ([section 5](#5-wallet)).
3. **Run a node (optional).** Linux x86-64, about 2 CPU cores, 4 GB RAM, 20 GB disk. Download the release, verify the
   checksums, start it with the two seeds: [section 3](#3-get-the-node), [section 4](#4-run-a-node).
4. **Tell us.** Comment on [#13](https://github.com/necatgit/sedra-project/issues/13) or open an issue with the
   template "Testnet report" ([section 8](#8-report-what-you-see)): what you ran and what you saw, including "it just
   worked". A report from someone outside this project is what SIP-0003 criterion 7 needs.

## 1. The network at a glance

| | Value |
|---|---|
| Network name | `sedra-testnet-10` (the testnet already in Sedra's Go and Rust nodes) |
| Addresses | `sedratest:...` |
| Ports | P2P **22211**, gRPC 22210 (keep RPC on localhost) |
| Genesis hash | `f896a3034873be1739fc4359236899fd3d65d2bc94f9780df0d0da3eb1cc4370` |
| Block rate, rewards, finality | as on mainnet (1 block per second, finality depth 86,400) |
| Parent chain for merged mining | Kaspa testnet-10 (`kaspatest:` addresses) |
| Seed nodes | `puddlepool.com:22211` (seed1) and `62.83.121.25:22211` (seed2); no DNS seeders, you add them with `--addpeer` (by IP address, section 4). *2026-11-27, corrected the same day:* seed1 is `puddlepool.com:22211` and the pool `stratum+tcp://puddlepool.com:15555`; an earlier note here said seed1 would not be published and the pool address would follow later |
| Merged-mining activation | DAA score **345,600** (about 4 days after the chain start: about 2026-12-01 10:00 UTC; *2026-11-27:* the first half hour ran faster than 1 block/s, so now about 09:00 UTC, live estimate on the status page; *2026-12-01:* reached at 08:56:26 UTC, first merged-mined block 09:30:53 UTC, [activation post](../updates/2026-12-01-testnet-activation.md)), built into the release |
| Self-parent ban start | DAA score **172,800** = activation - 172,800 (about 2 days after the chain start: about 2026-11-29) |
| Node release | sedra-rusty [`sedra-v0.2.0-testnet.1`](https://github.com/necatgit/sedra-rusty/releases/tag/sedra-v0.2.0-testnet.1) (pre-release, published 2026-11-25) |

The testnet cannot connect to Sedra mainnet or to Kaspa's networks: it has its own network name, genesis, ports and
address prefix, and nodes reject a peer from another network in the handshake.

### Phases

1. **Native phase** (chain start 2026-11-27 to activation, about 4 days): normal Sedra mining. Old Go nodes (sedrad v2.0.0) follow.
2. **Ban start** (about day 2): from here a Sedra block whose own coinbase carries a merged-mining commitment (`SDM1`)
   is invalid for the new node (SIP-0001 §4.5). Old nodes do not know this rule.
3. **Activation** (about day 4): blocks proven by a Kaspa testnet-10 parent (merged-mined) become valid. Native mining
   continues. Old nodes reject the first merged-mined block and fall behind; that is expected and is one of the things
   the testnet shows.
4. **At least two weeks after activation** of running, then a public report against SIP-0003's criteria. (*2026-12-16:*
   the two weeks ended 2026-12-15; [report](../research/0013-public-testnet-report.md). The testnet keeps running.)

## 2. What you need

- Linux x86-64 (tested: Ubuntu 24.04 and 26.04). Other systems: build from source and tell us how it went.
- About 2 CPU cores, 4 GB RAM, 20 GB disk for a node (**Inferred** from mainnet's Rust node; the testnet starts
  empty and grows by about one block per second).
- For mining natively: any CPU (the miner below). For merged mining: a Kaspa GPU or CPU miner that speaks Kaspa
  stratum, and a Kaspa testnet-10 address. **No Kaspa ASICs** (section 7).

## 3. Get the node

**Download**: `sedra-rusty-0.2.0-testnet.1-linux-amd64.tar.gz` and `SHA256SUMS` from the sedra-rusty
[pre-release `sedra-v0.2.0-testnet.1`](https://github.com/necatgit/sedra-rusty/releases/tag/sedra-v0.2.0-testnet.1). The node binary inside is `kaspad` (the binary name is still upstream's).
Verify before you run it:

```
sha256sum -c --ignore-missing SHA256SUMS          # the archive
tar xzf sedra-rusty-0.2.0-testnet.1-linux-amd64.tar.gz
sha256sum -c SHA256SUMS                           # now both lines: archive and kaspad
```

The tag `sedra-v0.2.0-testnet.1` is signed by Nec with the SSH key published on puddlepool.com, and its message
carries the same two checksums, so a good signature covers the checksums too:

```
git clone https://github.com/necatgit/sedra-rusty && cd sedra-rusty
curl -sO https://puddlepool.com/keys/allowed_signers
git -c gpg.ssh.allowedSignersFile=allowed_signers tag -v sedra-v0.2.0-testnet.1
```

The release is built reproducibly; you can rebuild it and compare checksums (sedra-rusty `docs/RELEASE.md`).

**Or build it:**

```
sudo apt install build-essential clang llvm libclang-dev pkg-config libssl-dev protobuf-compiler cmake git
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
git clone https://github.com/necatgit/sedra-rusty && cd sedra-rusty
git checkout sedra-v0.2.0-testnet.1
cargo build --release --bin kaspad
bash contrib/testnet/build_tools.sh          # sedra-testnet-miner and sedra-testnet-monitor
```

Check the version: `kaspad --version` must print `0.2.0-testnet.1 (rusty-kaspa v1.0.1, commit <12 hex digits>)`.
(*Added 2026-12-16:* in this release the command prints the version and then exits with code 1, so a script must check
the text, not the exit code. Fixed in sedra-rusty `dev` (`df74fb6d`), not yet in a release.)
The testnet release refuses to start without `--testnet`: it cannot run as a mainnet node by accident. For Sedra
mainnet use a mainnet release (`sedra-v0.1.1`).

## 4. Run a node

```
SEED1=$(getent ahostsv4 puddlepool.com | awk 'NR==1{print $1}')
./kaspad --testnet --utxoindex --disable-upnp --nodnsseed \
  --appdir=$HOME/sedra-testnet --rpclisten=127.0.0.1:22210 \
  --addpeer=$SEED1:22211 --addpeer=62.83.121.25:22211 --yes
```

- `--addpeer` takes an IP address only, not a host name; the first line looks up seed1's address. (*Corrected
  2026-12-04:* the command here used `--addpeer=puddlepool.com:22211`, which the node refuses with
  `invalid IP address syntax`; found by the fresh-node check for SIP-0003 criterion 4.)
- **`--addpeer` is needed** (*added 2026-12-16, after the first outside report on
  [#13](https://github.com/necatgit/sedra-project/issues/13#issuecomment-7762988670)*): the testnet has no DNS seeders,
  so a new node started without `--addpeer` finds no peers and waits. **Verified** 2026-12-16: the testnet seeder list
  is empty in the release (sedra-rusty `consensus/core/src/config/params.rs:606@24511407`) and in Go sedrad v2.0.0
  (`domain/dagconfig/params.go:367@4a1153d`), and the published `0.2.0-testnet.1` binary, started with an empty
  data directory and neither `--addpeer` nor `--nodnsseed`, made no seeder query and had no connection after 90
  seconds. `--nodnsseed` therefore changes nothing on the testnet. Keep `--addpeer` on restarts too: whether the
  addresses a node has saved are enough was not tested.
- `--appdir` keeps testnet data apart from anything else you run.
- `--utxoindex` is needed for the wallet.
- If your machine is reachable from the internet, open TCP 22211 so others can connect to you. Never open 22210.
- As a service: `contrib/testnet/systemd/sedra-testnet-node.service` in sedra-rusty.
- Never use `--aux-pow-activation-override`: it changes the activation for your node only, and your node splits from
  the network. It exists for private dry runs.

**Is it working?** The log shows peers connecting and blocks being accepted. A quick snapshot:

```
./sedra-testnet-monitor --once --out /tmp/sedra-check --node me=grpc://127.0.0.1:22210
cat /tmp/sedra-check/nodes.csv
```

`network` must be `sedra-testnet-10`, `is_synced` 1, and `virtual_daa_score` close to what the seed nodes show.
(*Added 2026-12-16:* `sedra-testnet-monitor` and `sedra-testnet-miner` are not in the release archive, which holds
only `kaspad`; they come from `contrib/testnet/build_tools.sh` in a sedra-rusty checkout of the release tag, see
"Or build it" in section 3. Without them, compare your node's DAA score in its log with the status page.)
The public status page, **https://testnet.puddlepool.com**, shows each monitored node with its software (the two Rust seeds, the unchanged Go control node
that is expected to stop following at the activation) and the version it reports, its DAA score, the phase, a countdown to the
announced chain start until the first block, the countdowns to the ban start and the activation (planned at one block
per second before the start, then estimated from the block rate of the last 30 minutes; no estimate while the chain stalls), native and merged-mined blocks, the SIP-0003 pass criteria and the recent blocks
(`/status.json` for scripts). It is a TEST network page: the coins have no value.

**Check the blocks yourself** (*added 2026-12-16*): the page counts outside participation (outside nodes on the seeds,
outside miners at the pool, outside payout addresses; counts only, no addresses or IPs), and
**https://testnet.puddlepool.com/blocks.html** shows every block the page lists, plus a search over the last 24 hours
(paste a Kaspa, Sedra or ZKas hash). For a merged-mined block it shows the Kaspa parent with links to the public Kaspa
testnet-10 explorer and API, and the `SDM1` (Sedra) and `ZKM1` (ZKas) commitments exactly as they appear in that Kaspa
block's coinbase payload. To check one: open the Kaspa block (or `https://api-tn10.kaspa.org/blocks/<hash>?includeTransactions=true`),
take the first transaction's `payload`, convert it from hex to text, and find the same `SDM1…`/`ZKM1…` string. The page's
own "How to check" section has the steps.

## 5. Wallet

The wallet is Sedra's Go `sedrawallet` from sedrad v2.0.0 (unchanged; it works against the Rust node). Build it from
`https://github.com/sedracoin/sedrad` at tag v2.0.0 (`go build ./cmd/sedrawallet`), or use the binary from that
release.

```
sedrawallet create --testnet
sedrawallet start-daemon --testnet --rpcserver=127.0.0.1:22210 --listen=127.0.0.1:8182
sedrawallet new-address --testnet -d 127.0.0.1:8182
sedrawallet balance --testnet -d 127.0.0.1:8182
sedrawallet send --testnet -d 127.0.0.1:8182 -t sedratest:... -v 10
```

*Added 2026-12-16 (these commands run as written, checked against the release node in a fresh home directory):*
`create` asks for a password and writes `~/.sedrawallet/sedra-testnet-10/keys.json`; keep the password, `send`
asks for it. `start-daemon` needs your node from section 4 running, but not synced: `new-address` works at once.
Building with Go 1.22 (Ubuntu 24.04's `golang-go`) works.

Mined coins can be spent after 100 confirmations (coinbase maturity, as on mainnet).

**No miner?** Ask for coins: open an issue with the template "Testnet report", type "faucet", and your `sedratest:`
address. The operator sends them by hand.

## 6. Mine natively (Sedra only)

```
./sedra-testnet-miner --rpc grpc://127.0.0.1:22210 --address sedratest:YOUR_ADDRESS
```

It uses all CPU threads (`--threads N` to limit). It refuses mainnet addresses and mainnet nodes. Sedra's Go
`sedraminer --testnet` (from sedrad v2.0.0) works the same way, pointed at your node's RPC.

Before activation, native mining is the only way to make blocks. After activation it keeps working next to merged
mining.

## 7. Mine merged (Kaspa testnet-10 and Sedra testnet at once)

Only after activation do merged-mined Sedra blocks count. Merged mining happens at a pool that works on Kaspa
testnet-10 templates carrying a Sedra commitment.

**At the testnet pool** `stratum+tcp://puddlepool.com:15555` (Kaspa testnet-10, kHeavyHash; open since 2026-11-27; an earlier note the same day said the address would follow later). Before activation it pays Kaspa testnet-10 only; merged Sedra blocks count from activation:

- user: `kaspatest:YOUR_KASPA_TN10_ADDRESS.rig1`
- password: `a=sedratest:YOUR_SEDRA_TESTNET_ADDRESS`

Any Kaspa stratum miner on a GPU or CPU works (kHeavyHash). **Please no Kaspa ASICs** (IceRiver, Bitmain and the like). All of Kaspa testnet-10 has only about 28-46 MH/s; one
small ASIC (around 200 GH/s) is thousands of times that. While it runs it floods Kaspa's public testnet with blocks,
and when it stops, the difficulty it left behind leaves the other miners finding hardly any blocks for hours: Kaspa's
testnet and the Sedra merged mining on top of it would nearly stall (**Inferred** from the numbers, not tried). CPUs
and a few GPUs are what the test needs.

*Added 2026-11-27:* **Until the activation (about 2026-12-01), please keep your hashrate low**: a CPU, or one GPU at
reduced intensity. Before activation the pool's share difficulty follows the Sedra testnet's network difficulty, which
is low because only seed1's CPU miner mines that chain, so a fast GPU sends hundreds of shares per second (about 250
per second at 500 MH/s, **Inferred** from the numbers, not tried). Once merged mining raises Sedra's difficulty after
activation this should settle by itself (**Inferred**). Evidence:
[research/archive/2026-11-27-0013-pool-share-difficulty-raw.md](../research/archive/2026-11-27-0013-pool-share-difficulty-raw.md).
*Update 2026-12-01:* merged mining has been active since today, but this note **still applies**. Sedra's difficulty
has not risen yet: at 09:30 UTC the pool gave a CPU test miner a share difficulty of 0.00044. And seed1 was briefly
overloaded at 09:47 to 09:55 UTC ([activation post](../updates/2026-12-01-testnet-activation.md)). It will be lifted
with a dated note.

*Added 2026-12-01:* from 14:36 UTC the operator runs one small CPU miner at the pool (worker `.operator`), so merged-mined
blocks keep coming when nobody else mines. Its shares and blocks are ours, not another participant's.

The pool credits Kaspa testnet coins to the first address and Sedra
testnet coins to the second. Without the `a=` part your Sedra share is not paid to you: the pool holds it for your
Kaspa address.

*Corrected 2026-12-01:* until 15:57 UTC the pool credited each merged Sedra block to the address that found it instead
of sharing it among the miners by their shares (a pool configuration bug, fixed in Miningcore `0609e26d`). From then on
Sedra credits are shared like Kaspa's. Every Sedra block before the fix was found by the operator's own miner
(**Inferred** from the pool's block table), so no other participant lost a share.

*Added 2026-12-01:* **aux addresses and short password fields.** On PuddlePool's main pools a miner will be able to
mine with only the parent address and link the aux addresses once on the website, proving ownership with a signed
message from the parent address's wallet (it is not switched on there yet). The testnet pool has this too, but its
website part is not public, so here put the addresses in the login as shown above. If your miner cuts the password
field so the Sedra address does not fit, ask on [#13](https://github.com/necatgit/sedra-project/issues/13): the
operator can link it for you.

**ZKas as well (since 2026-11-25).** The testnet pool also merges a private ZKas test chain (for the pool only; it
is not a public ZKas network, and its coins have no value either). To have ZKas test credits recorded for you, add a
ZKas test address to the **user name**, not the password: user `kaspatest:YOUR_KASPA_TN10_ADDRESS+zkastest:YOUR_ZKAS_TEST_ADDRESS.rig1`.
A `zkastest:` address in the password is ignored by the pool today. Without one, your share of ZKas blocks is held by
the pool for your Kaspa address (*corrected 2026-12-02*: this said it went to the pool's own ZKas test address). ZKas test addresses are shielded (they start with `zkastest:p`) and come from
zkas-walletd in testnet mode; since the ZKas test chain is private, most testers leave this out.

A Kaspa testnet-10 address comes from any Kaspa wallet in testnet mode (for example rusty-kaspa's `kaspa-wallet` with
`network testnet-10`). (*Note 2026-12-16:* that example has not been tried here (**Unknown**). Go `kaspawallet
--testnet` v0.12.23 works but needs a Kaspa testnet-10 node to connect to (**Verified** 2026-12-16).) (*Update
2026-12-16, later:* `kaspa-wallet` v2.1.0 built from source **Verified**: it gives a `kaspatest:` address with no
node at all; steps in [Quick join](#quick-join). *Update 2026-12-28:* the same with v2.3.0, **Verified**.)

**Your own pool:** run a Kaspa testnet-10 node (upstream rusty-kaspa, the version Kaspa runs on testnet-10;
`kaspad --testnet --netsuffix=10 --utxoindex`), a Sedra testnet node, and Miningcore from branch
`sedra-merged-mining`, starting from `contrib/testnet/pool/miningcore-testnet.json` in sedra-rusty. Two settings
matter most:

- `genesisHash` of the Sedra entry must be the testnet genesis above. Without it Miningcore commits to the mainnet
  genesis and every Sedra block is rejected.
- Use your own database and wallets, never a production pool's.

## 8. Report what you see

Open an issue in this repository with the template **"Testnet report"**. Useful in every report:

- what you ran: node release (`kaspad --version`), OS, miner and pool;
- what you expected and what happened, with UTC times;
- block hashes or DAA scores involved;
- the relevant log lines (remove IP addresses you don't want public).

Reports of things that worked are useful too: criterion 7 of SIP-0003 asks for at least one participant outside this
project.

Security problems in the node: report them privately as described in sedra-rusty `SECURITY.md`, not as a public issue.

## 9. Old-node test (optional)

To see what happens to a node that did not upgrade, run unchanged Go sedrad v2.0.0 on the testnet next to your node,
on its own ports:

```
sedrad --testnet --appdir=$HOME/sedrad-testnet --nodnsseed --listen=127.0.0.1:22231 --rpclisten=127.0.0.1:22230 \
  --connect=127.0.0.1:22211
```

Predicted (**Inferred** from SIP-0001 §7): it follows the chain before activation, and stops following at the first
merged-mined block. If you see anything else, report it.

## What this does NOT mean

- The testnet chain is not running before Friday 2026-11-27 10:00 UTC. (*2026-12-16:* it has run since then.) (*Corrected 2026-11-26 evening:* it said
  "before Tuesday 2026-12-01"; the chain start moved so that merged mining is on by 12-01.) (*Corrected 2026-11-26:* this line said "no launch date is
  set ... starts after the Sedra team agrees (Q51, Q52)"; the team agreed on 2026-11-24 and announced the date on
  2026-11-26.)
- Passing the testnet does not schedule merged mining on mainnet. A mainnet date is chosen with the Sedra team after
  the testnet report, if at all.
- Taking part does not mean you or anyone else supports SIP-0001.
- Testnet coins have no value, now or later. There is no reward, airdrop or allocation for taking part.
