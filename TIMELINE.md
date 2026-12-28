# Timeline and AI effort

How long each step took from the start of the project, and how much AI work went into it. Regenerated with `python tools/update_timeline.py <transcripts>`; see the notes at the end for what the numbers mean.

**Project start:** 2026-11-05 07:19 UTC (first message of the session in which the project began). **Last update:** 2026-12-28 23:56 UTC.

## Milestones and closed issues

| Closed (UTC) | Since start | Issue | AI calls in this phase | Fresh tokens (in / out) |
|---|---|---|---|---|
| 2026-11-05 20:45 | 13 h 26 min | #1 Review the 2.0.0-relaunch release | 0 | 0 k / 0 k |
| 2026-11-05 20:45 | 13 h 26 min | #2 Study the ZKas AuxPoW design | 0 | 0 k / 0 k |
| 2026-11-05 20:45 | 13 h 26 min | #3 Can one Kaspa block carry both ZKas and Sedra commitments? | 0 | 0 k / 0 k |
| 2026-11-05 21:14 | 13 h 55 min | #4 Decide the implementation path: Go node or Rust codebase | 0 | 0 k / 0 k |
| 2026-11-05 23:04 | 15 h 45 min | #20 M1: Sedra network on rusty-kaspa v1.0.1 (genesis, names, prefixes, ports, subsidy table, params) | 0 | 0 k / 0 k |
| 2026-11-06 07:03 | 23 h 44 min | #21 M2: Subsidy parity with sedrad at every month boundary | 0 | 0 k / 0 k |
| 2026-11-06 07:51 | 24 h 32 min | #22 M3: Decode and validate real Sedra headers offline | 0 | 0 k / 0 k |
| 2026-11-06 08:25 | 25 h 06 min | #23 M4: P2P v5 handshake with a local Go sedrad | 0 | 0 k / 0 k |
| 2026-11-06 08:48 | 25 h 29 min | #25 M6: v2.0.0 rules (difficulty reset, treasury outputs) behave exactly like Go | 0 | 0 k / 0 k |
| 2026-11-06 09:04 | 25 h 45 min | #27 M8: Mining parity on an isolated test setup | 0 | 0 k / 0 k |
| 2026-11-06 17:21 | 34 h 02 min | #26 M7: UTXO commitment and supply parity with the Go node | 0 | 0 k / 0 k |
| 2026-11-06 18:20 | 35 h 01 min | #24 M5: Full sync from a local Go node, then follow the tip | 0 | 0 k / 0 k |
| 2026-11-09 09:09 | 97 h 50 min | #6 Publish the first full draft of SIP-0001 | 0 | 0 k / 0 k |
| 2026-11-10 18:52 | 131 h 33 min | #10 M10 / Step 2: Port the AuxPoW verifier into the Rust Sedra node behind an activation point | 0 | 0 k / 0 k |
| 2026-11-10 18:52 | 131 h 33 min | #11 Unit and consensus tests for AuxPoW | 0 | 0 k / 0 k |
| 2026-11-10 18:53 | 131 h 34 min | #5 Effort and timeline estimate | 0 | 0 k / 0 k |
| 2026-11-14 10:47 | 219 h 28 min | #28 M9: Seven-day soak next to Go nodes | 0 | 0 k / 0 k |
| 2026-11-16 08:30 | 265 h 11 min | #29 Security back-ports from later rusty-kaspa releases (Q31) | 0 | 0 k / 0 k |
| 2026-11-25 13:46 | 486 h 27 min | #7 Contact the Sedra owner | 0 | 0 k / 0 k |
| 2026-12-28 08:55 | 1273 h 36 min | #16 Mainnet release with checksums and build instructions | 0 | 0 k / 0 k |

A phase counts **all** AI work between two closed issues, not only the issue in that row. For example, the first row includes the project setup (repository, rules, identity), and the M2 row includes setting up the test VM, the build fix for GCC 15 and the coverage measurement. Several issues closed in the same minute share one phase; their AI effort is counted on the first of them.

## Per day

| Day (UTC) | AI calls | Fresh tokens (in / out) | What happened |
|---|---|---|---|

## AI usage in total

| | Tokens |
|---|---|
| Model calls | 0 (of which 0 by research agents) |
| Fresh input (new text read: messages, files, command output) | 0 |
| Output (text and code written by the AI) | 0 |
| Re-read from cache (the conversation so far, read again on every call) | 0 |

## Notes

- Times are wall-clock time since the project start, nights and pauses included, not working hours.
- "Closed" is the moment the GitHub issue was closed, which can be some time after the work itself was done.
- Model: Claude (Anthropic), used through Claude Code. Every model call re-reads the conversation so far from a cache; that is why the cache figure is so large. Fresh input and output reflect the actual work.
- Only token counts and timestamps are taken from the local transcripts; no conversation content is published.
- Not included: an earlier conversation about the idea before the project started, and the human time spent.
- The same sessions also contain some work on Nec's pool PuddlePool (for example its solo pool on 2026-11-07); it is counted here too, so the figures are an upper bound for this project.
