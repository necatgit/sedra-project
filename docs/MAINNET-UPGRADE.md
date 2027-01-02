# Sedra mainnet upgrade guide: from the Go node to the Rust node

| | |
|---|---|
| Status | **Final, 2026-12-28; release updated to 0.2.1 on 2026-12-29.** [sedra-rusty 0.2.1](https://github.com/necatgit/sedra-rusty/releases/tag/sedra-v0.2.1) is published (maintenance release, same activation as 0.2.0). Merged mining activates at DAA score **67,155,000** (about 2027-01-14 12:03 UTC); **every node must run 0.2.0 or later before DAA score 66,982,200** (about 2027-01-12 12:00 UTC). Checklist and evidence: [release/v0.2.0-checklist.md](../release/v0.2.0-checklist.md) |
| Issue | [#31](https://github.com/necatgit/sedra-project/issues/31) |
| Rules | [SIP-0001](../proposals/SIP-0001-merged-mining.md) (merged mining, a hard fork). Tested on the public testnet: [report](../research/0013-public-testnet-report.md) |
| Built from | the testnet [participant guide](../testnet/GUIDE.md) and [runbook](../testnet/RUNBOOK.md) |

Labels: **Verified** (checked in code or by running it), **Inferred** (reasoned, could be wrong), **Unknown**,
**Proposed** (this draft's suggestion, not decided).

## Values

These names are used below. Agreed by the Sedra team and this project; published 2026-12-28.

| Placeholder | Meaning | Value |
|---|---|---|
| `<RELEASE>` | the sedra-rusty mainnet release with merged mining | [0.2.1](https://github.com/necatgit/sedra-rusty/releases/tag/sedra-v0.2.1). [0.2.0](https://github.com/necatgit/sedra-rusty/releases/tag/sedra-v0.2.0) stays valid for the activation; 0.2.1 is recommended. From 0.2.0, replace the binary and restart: same database, no new sync |
| `<ACTIVATION>` | DAA score at which merged mining activates, and its expected date | **67,155,000**, about 2027-01-14 12:03 UTC |
| `<DEADLINE>` | `<ACTIVATION>` - 172,800, about two days earlier. **Every node must be upgraded by then** | **66,982,200**, about 2027-01-12 12:00 UTC |
| `<PEERS>` | IP addresses of public upgraded nodes | `62.83.121.25` (port 22111) |
| `<CHECK_BLOCK>` | hash of the first merged-mined block | published after activation |

## The short version

Sedra moves from the Go node (`sedrad` 2.0.0) to the Rust node
([sedra-rusty](https://github.com/necatgit/sedra-rusty)). From `<ACTIVATION>` on, blocks mined together with Kaspa are
valid. Older nodes reject those blocks and stop following the chain.

| You are | What to do |
|---|---|
| [Node runner, seeder](#1-node-runners-and-seeders) | Install `<RELEASE>` before `<DEADLINE>` |
| [Pool](#2-pools) | Upgrade the node before `<DEADLINE>`, even if you never merge-mine. Merged mining is optional |
| [Exchange, explorer, payment service](#3-exchanges-explorers-and-services) | Upgrade the node before `<DEADLINE>`, otherwise deposits, withdrawals and lookups stop |
| [Wallet user](#4-wallet-users) | Nothing, unless you run your own node |

**Do I need a Kaspa node too?** No, not to follow the Sedra chain. The new node replaces `sedrad`, and one node is enough
for exchanges, explorers, node runners and pools that mine only Sedra. Its program file is called `kaspad` because it is
built from Kaspa's software, but it runs the Sedra network. Only pools that merge-mine also need a Kaspa node
([section 2.2](#22-optional-merge-mine-sedra-with-kaspa)).

**sedra-rusty 0.1.0 and 0.1.1 must be upgraded too.** They are Rust nodes, but they do not contain merged mining and
reject merged-mined blocks like the Go node does (**Verified** in the two-node test,
[ROADMAP](../ROADMAP.md) M10 step 5b).

**What does not change:** the chain and its history, balances, addresses, keys, the transaction format, block rewards,
supply and the block rate (SIP-0001 §4.8). There is no new coin, no swap and nothing to claim.

## Timeline

| When | What |
|---|---|
| 2026-12-28 | 0.2.0 is published, and the maintenance release 0.2.1 the same day: signed tags, checksums, build instructions ([#16](https://github.com/necatgit/sedra-project/issues/16)) |
| At least 15 days before `<ACTIVATION>` | The activation is announced with DAA score, expected date, release and this guide ([#15](https://github.com/necatgit/sedra-project/issues/15)). Operators upgrade; upgraded and old nodes run side by side on the same chain |
| `<DEADLINE>` | Last moment to upgrade. From here a Sedra block whose own coinbase carries a merged-mining commitment is invalid (SIP-0001 §4.5). Old nodes do not know this rule |
| `<ACTIVATION>` | Merged-mined blocks become valid. Native mining continues |
| Soon after | First merged-mined block; its hash is published as `<CHECK_BLOCK>`. Old nodes stop here. On the testnet this took 34 minutes |
| The weeks after | Follow-up: upgrade status, share of each pool, problems and fixes ([#17](https://github.com/necatgit/sedra-project/issues/17), [#18](https://github.com/necatgit/sedra-project/issues/18)) |

The date is an estimate, because the DAA score counts blocks, about one per second. The **score** decides, not the
clock.

## What happens to a node that is not upgraded

On the testnet, an unchanged Go `sedrad` 2.0.0 followed the chain until the first merged-mined block and stayed there
for the rest of the test. The process kept running and answering, with a DAA score that no longer moved (**Verified**,
[report §3](../research/0013-public-testnet-report.md#3-old-nodes), SIP-0003 criterion 3).

- **A running process does not mean a working node.** Compare its DAA score with an upgraded node.
- If someone keeps mining on old nodes, those nodes can build a separate chain of their own (SIP-0001 §7). Its DAA score
  keeps rising, but its coins and payments are not on the Sedra chain (**Inferred**; not seen on the testnet).
- **Too late?** Upgrade as described below. A fresh `<RELEASE>` node syncs after activation as well: on the testnet a new
  node did it in 8 minutes ([report §4](../research/0013-public-testnet-report.md#4-fresh-node-after-activation)).

## 1. Node runners and seeders

### 1.1 What you need

- Linux x86-64 for the published binary (tested on Ubuntu 24.04 and 26.04). Other systems: build from source.
- 2 CPU cores, 4 GB RAM (8 GB for a pool, exchange or public node) and 20 GB free disk (**Inferred**). Measured on a
  mainnet Rust node on 2026-11-24: 3.0 GB of data and 2.2 GiB of memory with `--utxoindex`
  ([HOSTING](../testnet/HOSTING.md)).

### 1.2 Download and verify

From the [releases page](https://github.com/necatgit/sedra-rusty/releases), take
`sedra-rusty-<RELEASE>-linux-amd64.tar.gz` and `SHA256SUMS`. Do not use a release marked `testnet`: it refuses to run on
mainnet.

```
sha256sum -c --ignore-missing SHA256SUMS          # the archive
tar xzf sedra-rusty-<RELEASE>-linux-amd64.tar.gz
sha256sum -c SHA256SUMS                           # archive and kaspad
./sedra-rusty-<RELEASE>-linux-amd64/kaspad --version
```

The binary is called `kaspad`, its upstream name. `--version` prints `kaspad <RELEASE> (rusty-kaspa v1.0.1, commit …)`
and exits with code 0 (**Verified** 2026-12-20 on a build of the release branch). Older releases, up to
`0.2.0-testnet.1`, exit with code 1 after printing; that is not an error.

Checksums show that the download is intact. The signed tag shows who made the release (fingerprint
`SHA256:Eh/4CtYZPvHjYldtNexGX4RLCsz/Mi5MsBZDLKTRvUc`, also on <https://puddlepool.com/keys.html>):

```
git clone https://github.com/necatgit/sedra-rusty && cd sedra-rusty
curl -sO https://puddlepool.com/keys/allowed_signers
git -c gpg.ssh.allowedSignersFile=allowed_signers tag -v sedra-v<RELEASE>
```

You can also rebuild the release and compare the checksums:
[docs/RELEASE.md](https://github.com/necatgit/sedra-rusty/blob/main/docs/RELEASE.md).

### 1.3 The data directory: a fresh sync

**The Rust node does not read the Go node's data.** It uses another database and its own directory, and syncs from the
network (**Verified** in code):

| Node | Default mainnet data |
|---|---|
| Go `sedrad` | `~/.sedrad/sedra-mainnet/datadir2` |
| Rust `kaspad` | `~/.rusty-kaspa/sedra-mainnet/datadir` |

- **Keep the Go data** until some weeks after activation. Before `<DEADLINE>` you can still go back to it (section 6).
- **Time:** the mainnet sync took 7.5 minutes from a Go node on the same machine (**Verified** 2026-11-06). Over the
  internet it can take longer.
- **Do not point the new node at your own production Go node** with `--connect` or `--addpeer`. Serving a new node froze
  the RPC of one Go node for about 8 minutes, until it was restarted
  ([advisory, problem 1](../research/0007-sedrad-v2.0.0-advisory.md)). Use `<PEERS>`.
- **Coming from sedra-rusty 0.1.x:** the database format changed, so the node deletes its old database and syncs again.
  It asks first, and **without `--yes` a service just exits** at that question (**Verified** 2026-12-16 with 0.1.1 and
  the testnet release).

**Archival nodes.** A new node, also with `--archival`, only has blocks from the current pruning point onward (about
two days back). It cannot load older history from a Go archive. Keep the Go archive: stop that node cleanly and store
its data directory, or keep it running to look up old blocks, knowing that it stops at activation. For the Rust node, set
`--archival` from its first start and never remove it. The database change above also deletes what a 0.1.x node archived.

### 1.4 Run it as a service

```
sudo useradd --system --create-home --home-dir /var/lib/sedra-rusty --shell /usr/sbin/nologin sedra-rusty
sudo install -D -m 755 sedra-rusty-<RELEASE>-linux-amd64/kaspad /opt/sedra-rusty/kaspad
```

`/etc/systemd/system/sedra-rusty.service`, based on the unit the testnet seeds used:

```
[Unit]
Description=Sedra mainnet node (sedra-rusty)
After=network-online.target
Wants=network-online.target

[Service]
User=sedra-rusty
ExecStart=/opt/sedra-rusty/kaspad --utxoindex --disable-upnp --yes \
  --appdir=/var/lib/sedra-rusty --listen=0.0.0.0:22111 --rpclisten=127.0.0.1:22110
Restart=on-failure
RestartSec=10
MemoryMax=6G
LimitNOFILE=65536
NoNewPrivileges=true
ProtectSystem=full
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

The two nodes use the same ports, so stop and disable the Go node first:

```
sudo systemctl disable --now sedrad               # your Go node's service name may differ
sudo systemctl daemon-reload
sudo systemctl enable --now sedra-rusty
journalctl -u sedra-rusty -f
```

If it finds no peers, add `--addpeer=<IP>:22111` with addresses from `<PEERS>`. Only IP addresses work, not host names.

**Almost without downtime:** run the new node next to the old one on other ports first
(`--listen=0.0.0.0:23111 --rpclisten=127.0.0.1:23110` in `ExecStart`). It is synced when
`sedractl -a -s 127.0.0.1:23110 GetInfo` shows `"isSynced": true` and `GetBlockDagInfo` shows the same
`virtualDaaScore` as the Go node. Then:

```
sudo systemctl disable --now sedrad                # the Go node
sudoedit /etc/systemd/system/sedra-rusty.service   # back to --listen=0.0.0.0:22111 --rpclisten=127.0.0.1:22110
sudo systemctl daemon-reload
sudo systemctl restart sedra-rusty
sedractl -a -s 127.0.0.1:22110 GetBlockDagInfo     # same virtualDaaScore as before
```

The node keeps its data across the restart. RPC on 22110 is gone for a few seconds (5 seconds in the rehearsal,
2026-12-20), so software that uses it should retry.

### 1.5 Ports and firewall

| Port | Use | Internet |
|---|---|---|
| TCP 22111 | P2P | Open it if you want to help the network. Behind a router, forward it and add `--externalip=<your-ip>:22111` |
| TCP 22110 | gRPC (RPC, no password) | **Never open it** |

With `ufw`: `sudo ufw allow 22111/tcp`. A pool, exchange or explorer node works with outgoing connections only and can
keep 22111 closed.

### 1.6 Options that differ from `sedrad`

| `sedrad` | Rust node |
|---|---|
| RPC listens on all interfaces by default | **Only on 127.0.0.1.** If your software runs on another machine, set `--rpclisten=<private-ip>:22110` and allow only that machine in the firewall |
| Administrative RPC commands on, off with `--saferpc` | Off by default, on with `--unsaferpc` |
| `--utxoindex`, `--archival`, `--appdir`, `--addpeer`, `--connect` | Same names. Write values with `=`. With `--connect` the node accepts no incoming peers |
| `sedrad.conf` | Not read. Put the options in the service file |

### 1.7 Check it

`sedractl` from sedrad 2.0.0 works, but **needs `-a`**. Without it, it stops with "Server version mismatch", because the
Rust node reports its upstream version, `1.0.1` (**Verified** 2026-12-16).

```
sedractl -a -s 127.0.0.1:22110 GetInfo            # "isSynced": true
sedractl -a -s 127.0.0.1:22110 GetBlockDagInfo    # "networkName": "sedra-mainnet", "virtualDaaScore" rising
```

The Sedra release is in the first log line (`sedra-rusty <RELEASE>`) and in `kaspad --version`, not in `serverVersion`.

To compare a Rust node with a Go node, use `virtualDaaScore` and the tip hashes. `blockCount` is counted differently:
on the same chain the Go node showed 19,746 and the Rust node 13,614 (rehearsal 2026-12-20).

**Right chain after activation:** ask your node for the published block soon after activation, before pruning removes its
content (about two days):

```
sedractl -a -s 127.0.0.1:22110 GetBlock <CHECK_BLOCK> false
```

A node that returns this block has accepted merged mining. An old node does not have it.

### 1.8 Seeders and public nodes

New nodes find their first peers through the seeder records and the fallback peers in `sedrad`. If the nodes behind them
are not upgraded, new nodes are sent to peers that have stopped (**Inferred**). So please **upgrade these first**:

- Upgrade the node behind each `sedra-seed-*` record and both fallback peers early, well before `<DEADLINE>`.
- Keep TCP 22111 open and set `--externalip`.
- Keep their IP addresses, because `sedrad` has the fallback peers built in. The Rust node has no fallback peers today,
  only the seeder records ([SIP-0002](../proposals/SIP-0002-network-resilience.md)).

## 2. Pools

### 2.1 Every pool: upgrade the node

This applies to pools that mine Sedra natively and never want to merge-mine:

- Upgrade the node before `<DEADLINE>` (section 1). A pool on an old node keeps handing out work after activation, but
  its blocks are not on the Sedra chain, so its miners work for nothing (**Inferred** from the old node's behaviour).
- Your pool software, miners and stratum ports stay as they are. Template and block submission calls are unchanged for
  native blocks, and native mining stays valid.
- Start the node with `--utxoindex`. The Go `sedrawallet` daemon keeps working (section 4).
- Expect higher difficulty if much Kaspa hashrate joins, and so fewer native blocks for the same hashrate
  (**Inferred**). How fast the difficulty reacts has **not been measured**.
- From `<DEADLINE>` on, never put an `SDM1` commitment in a **Sedra** block's coinbase. Other chains' tags, such as ZKas's
  `ZKM1`, stay allowed.

### 2.2 Optional: merge-mine Sedra with Kaspa

The rules are in [SIP-0001 §4](../proposals/SIP-0001-merged-mining.md#4-specification-proposed). That text decides; this
is only an overview:

1. Run an upgraded Sedra node next to your Kaspa node. The Kaspa node needs no change.
2. Take a Sedra block template and compute its header hash with the nonce set to 0.
3. Put the commitment **exactly once** into the **Kaspa** coinbase (`extraData`), 47 bytes:
   `"SDM1" || base64url-nopad( H("sedra_aux_bind1" || sedra_genesis_hash || nonce_free_header_hash) )`.
   `H` is the block-hash hasher. Sedra's mainnet genesis hash is
   `7c380ae690f9eaa64f300451d5e466371113c38b96ed96fe3f1e934869355ffa`.
4. Check every Kaspa share against Sedra's target as well.
5. If it meets the target, build the proof (`AuxPow`: Kaspa parent header, its coinbase, the Merkle branch). Set the Sedra
   nonce to the first 8 bytes of the parent hash (little endian). Submit the block with the proof, Borsh-encoded and in
   hex, in the header's `auxPow` field.

Merged-mined blocks are rejected before `<ACTIVATION>`.

**Reference implementation:** PuddlePool's Miningcore, branch `sedra-merged-mining`. It ran the testnet pool. The code is
not published yet; that is tracked in [#12](https://github.com/necatgit/sedra-project/issues/12) and the link will be
added here. A test setup with nodes, pool and miner is in sedra-rusty, branch
[`m10-auxpow`](https://github.com/necatgit/sedra-rusty/tree/m10-auxpow/contrib/e2e-merged-mining).

**What the testnet taught us** ([report §8](../research/0013-public-testnet-report.md#8-two-weeks-without-a-consensus-failure-problems-fixed-and-re-tested)).
Merged mining stood still for about 85 hours in total, because of the pool and its hosts and not because of the nodes:

- Commit to the genesis hash of the right network, otherwise every Sedra block is rejected.
- Raise an alarm when the Sedra template stops changing while the node moves on. A frozen template cost 43 hours.
- Confirm blocks before the node prunes them (about two days). A failed lookup does not prove that a block was orphaned.
- Keep your coinbase tag short. With `ZKM1` and `SDM1` together, about 24 of Kaspa's 204 bytes were left.
- Use a separate Sedra wallet for merged-mining payouts, and combine small coinbase outputs regularly.
- Decide what happens to the Sedra share of a miner who gives no Sedra address. The testnet pool holds it for the miner.

## 3. Exchanges, explorers and services

### 3.1 What to do

1. Install `<RELEASE>` next to your current node (section 1.4) and let it sync. Start it with `--utxoindex`.
2. Point a test instance of your wallet or indexer at it. Compare balances, a recent deposit and a small withdrawal.
3. Switch production before `<DEADLINE>`. Until then both nodes follow the same chain, so you can switch on any day.
4. Around activation, follow section 3.3.

**If you miss the date:** your node stops at the first merged-mined block. New deposits do not appear and withdrawals
are not confirmed. Coins on the chain are not affected. Pause SDR, upgrade, let the node sync, compare balances, and
resume.

### 3.2 Compatibility

| Area | Result |
|---|---|
| gRPC | Same service path (`protowire.RPC`) and default port. All 87 RPC message types of `sedrad` 2.0.0 exist under the same numbers with the same fields, so clients built from the Go node's `.proto` files should keep working (message definitions compared 2026-12-16, **Verified**; your client is for you to test) |
| Names | Some messages are renamed in the Rust node's `.proto` files, for example `GetVirtualSelectedParentChainFromBlock` is now `GetVirtualChainFromBlock`. This matters if you generate new client code or use names instead of numbers |
| Version check | `GetInfo` returns `serverVersion` `1.0.1`. Software that expects `2.0.0` must be adjusted |
| RPC address | Only on 127.0.0.1 by default (section 1.6) |
| New header field | Merged-mined blocks can carry an extra header field, `auxPow`. It is not part of the block hash. Old clients ignore it; an indexer with a strict schema must allow it |
| Go `sedrawallet` | Works unchanged: received and sent on the public testnet ([report §6](../research/0013-public-testnet-report.md#6-go-sedrawallet)) |
| Balances and supply | Identical to the Go node on mainnet data ([M7](../research/archive/2026-11-06-m5-m7/README.md), 2026-11-06) |
| Old blocks | Only from the current pruning point onward. An explorer keeps its own database; do not rebuild it from a new node |

### 3.3 Deposits and confirmations

- Addresses, transactions and the way you count confirmations stay the same. Blocks still come about once per second.
- **Proposed:** pause SDR deposits and withdrawals shortly before `<ACTIVATION>`. Resume when your node returns
  `<CHECK_BLOCK>`, its DAA score matches a second upgraded node, and new blocks have arrived steadily for a few hours.
- **Proposed:** require more confirmations than usual in the first days. How many is your own risk decision. Merged
  mining does not make Sedra "secured by Kaspa": Sedra is as secure as the hashrate that mines it, and one large pool
  could hold most of that (SIP-0001 §2, §8).

## 4. Wallet users

- **Nothing changes** for your balance, history, addresses, seed or keys. It is the same chain.
- **You do not have to do anything** if you use an exchange, or a wallet that connects to someone else's node. The
  operator of that service upgrades. If balances stop updating after activation, the service may not have upgraded; your
  coins are still there.
- **If you run your own node**, upgrade it (section 1). The Go `sedrawallet` from sedrad 2.0.0 keeps working with the
  same key files. It was tested against the Rust node on a local network (2026-11-10) and on the public testnet
  (criterion 6):

  ```
  sedrawallet start-daemon --rpcserver=127.0.0.1:22110 --listen=127.0.0.1:8082
  sedrawallet balance -d 127.0.0.1:8082
  ```

  The node needs `--utxoindex`. Without `--listen`, the wallet daemon listens on all interfaces.
- **Never put a wallet password on the command line** (`-p`, `--password`). Every user on the machine can see it in the
  process list. Let the wallet ask for it.
- **Beware of scams.** Nobody needs your seed, keys or password for this upgrade. There is no swap, no migration, no
  claim and no new wallet to install.

## 5. If something goes wrong

### 5.1 First checks

| You see | Check |
|---|---|
| The service exits at once | `--yes` is missing (1.3), another node still uses the ports, or a host name is in `--addpeer` |
| No peers | Add `<PEERS>`; outgoing TCP 22111 must be allowed |
| `Server version mismatch` | Use `sedractl -a` (1.7) |
| Wallet, pool or explorer cannot connect | `--rpclisten` is on 127.0.0.1 only (1.6), or `--utxoindex` is missing |
| DAA score stands still | Compare with another upgraded node. If only yours stands still, restart it and check its version. If all stand still, report it |
| `<CHECK_BLOCK>` is unknown | The node is not upgraded, not synced, or asked too late (1.7) |

### 5.2 Report it

- **Problems:** an issue in [sedra-project](https://github.com/necatgit/sedra-project/issues) with the release
  (`kaspad --version`), system, UTC times, block hashes or DAA scores, and log lines. Remove IP addresses you do not want
  public. Never post seeds, keys or passwords.
- **Security problems:** privately, as described in
  [SECURITY.md](https://github.com/necatgit/sedra-rusty/blob/main/SECURITY.md). Not as a public issue.

## 6. Can it be undone?

SIP-0001 and SIP-0003 describe no rollback for mainnet. SIP-0003 §4.6 covers the testnet only: fix, new release and, if
needed, a reset. A mainnet chain with real balances cannot be reset like that. What follows from the rules:

- **Your own node, before `<DEADLINE>`:** yes. Stop the Rust node and start the Go node with its kept data. Both follow
  the same chain. It then has to be upgraded again before `<DEADLINE>`.
- **Your own node, after activation:** no. Going back to the Go node does not undo the fork; it only takes you off the
  chain.
- **The activation itself, before it happens** (**Proposed**): if a serious problem is found in time, it is postponed
  with a new release and a new announcement. The score is built into the release, so **everyone who installed the first
  release must then install the new one**.
- **After activation** (**Proposed**): problems are fixed forward. A fix of a consensus rule is itself a rule change with
  its own release and activation. Transactions are not reversed and no block history is rolled back.
- **If only merged mining fails**, for example after a change in Kaspa's header format, native mining continues and the
  chain does not stop (SIP-0001 §4.6).

## What was not tested

- Kaspa **mainnet** as the parent chain. The testnet used Kaspa testnet-10.
- Difficulty swings when a large pool joins or leaves.
- A merged-mining pool run by someone else, GPU or ASIC miners, and more than one merged-mining pool at a time.
- Any exchange's or explorer's own software against the Rust node.

## What this does NOT mean

- It does not mean that merged mining on mainnet is scheduled or agreed. The date is agreed with the Sedra team or not at
  all (SIP-0001 §5).
- It does not mean that any pool, exchange or explorer has agreed to upgrade.
- It does not mean that Sedra inherits Kaspa's security.
- It says nothing about prices or listings.

Author: Nec, who holds SDR and runs PuddlePool ([disclosure](../README.md#who)).
