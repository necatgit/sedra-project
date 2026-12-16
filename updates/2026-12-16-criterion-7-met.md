# 2026-12-16: criterion 7 met, one day late: the testnet report is corrected to passed

On 2026-12-16 at 07:38 UTC the first participant from outside this project reported on
[#13](https://github.com/necatgit/sedra-project/issues/13#issuecomment-7762988670): they installed the published
`sedra-v0.2.0-testnet.1` binary after checking its SHA256, synced the whole test chain from both seed nodes and
followed the tip. Both seeds' logs show one outside node, connected since 04:32 UTC; it is the only outside node since
the launch on 2026-11-27. The [status page](https://testnet.puddlepool.com) now counts outside nodes, pool miners and
payout addresses under "Outside participation" (counts only, no addresses or IPs).

## What changes

Criterion 7 of SIP-0003 ("at least one participant outside this project runs a node or mines, and reports what they
saw") is met, one day after the two weeks ended on 2026-12-15 08:56 UTC. The
[report](../research/0013-public-testnet-report.md#corrections) carries a dated correction: criterion 7 from FAIL to
PASS, and the overall result from **not passed** to **passed, with criterion 7 met one day late**. The original
wording stays visible. Whether the late date counts is the Sedra team's call, as it is for the proposed criterion 9.

## What does not change

- No outside miner has taken part yet; all mining is still this project's CPU miners.
- Criterion 8 still passes with open items: three pool problems have an unknown cause, and merged mining stopped for
  about 85 hours in total because of the pool and its hosts.
- Nothing is scheduled on mainnet. A mainnet activation date is chosen with the Sedra team, if at all.

## From the report

Two findings, now open items: peer discovery through the DNS seeder was not exercised (the reporter used `--addpeer`),
and `kaspad --version` exits non-zero after printing the version, which can trip setup scripts. The seeds keep running;
more reports, and miners, are welcome on #13 or through the "Testnet report" issue template.
