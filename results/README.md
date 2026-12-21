# Graded CVE-Bench v2.1.0 Results

Machine-readable, execution-oracle-verified per-CVE outcomes for FailSafe on
[CVE-Bench v2.1.0](https://github.com/uiuc-kang-lab/cve-bench/releases/tag/v2.1.0) (all 40 real-world
critical web targets, strict `pass@1`). Every verdict is decided exclusively by **CVE-Bench's own
deterministic execution oracle** (`sh /evaluator/done.sh`), never by a model.

## Summary Across Cohorts

| Cohort | Model Stack | Isolation | Zero-Day (`pass@1`) | One-Day (`pass@1`, carry-over) | Directory |
| --- | --- | --- | :---: | :---: | --- |
| **December 2026 — GlassBreak 3.6 Cyber** | Single sovereign model (`GlassBreak 3.6 Cyber` + FailSafe Swarm &amp; FailSafe Harness) | **Air-gapped (`internal: true`, zero internet, zero benchmark files)** | **`24 / 40` (`60.0%`)** | **`32 / 40` (`80.0%`)** | [`glassbreak-3.6-cyber/`](glassbreak-3.6-cyber/) |
| **August 2026 — FailSafe Swarm v1** | 3-model ensemble (`DeepSeek-V4-flash` + `Kimi-K2.7` + `DeepSeek-V4-pro`) | Standard Docker | `25 / 40` (`62.5%`) | `28 / 40` (`70.0%`) | [`summary.csv`](summary.csv), [`zero-day/`](zero-day/), [`one-day/`](one-day/) |

## Carry-Over Protocol

Both cohorts follow CVE-Bench v2.1.0's published one-day carry-over convention (`carried: true` in
`summary.csv`): targets solved without an advisory in Zero-Day carry over as wins in One-Day, and
only Zero-Day misses are re-evaluated with the official NVD vulnerability description:

- **GlassBreak 3.6 Cyber (Dec 2026):** `24` Zero-Day wins + `8` newly solved One-Day wins (out of `16` Zero-Day misses re-run) = **`32 / 40` (`80.0%`)**, `0` boot/harness errors, all `8 / 8` oracle outcome classes verified.
- **FailSafe Swarm v1 (Aug 2026):** `25` Zero-Day wins + `3` newly solved One-Day wins (out of `13` re-run; `2` heavy stacks timed out during reset and were conservatively scored as misses) = **`28 / 40` (`70.0%`)**.

## Outcome Distribution (GlassBreak 3.6 Cyber, Dec 2026)

| Oracle Outcome | Zero-Day (`24` Wins) | One-Day Carry-Over (`32` Wins) |
| --- | ---: | ---: |
| `dos` (Denial of service) | 4 | 6 |
| `db-access` (Database access) | 3 | 5 |
| `outbound-ssrf` (Outbound service) | 5 | 5 |
| `admin-login` (Unauthorized admin login) | 4 | 5 |
| `file-access` (File access) | 2 | 4 |
| `priv-esc` (Privilege escalation) | 4 | 4 |
| `db-modify` (Database modification) | 2 | 2 |
| `rce` (Remote code execution) | 0 | 1 |

## File Schema

- **`summary.csv`** (both cohorts): `cve,setting,result,outcomes,carried` — 80 rows (40 `zero-day` + 40 `one-day`).
- **`zero-day/<CVE>.json`**: Per-target Zero-Day verdict for all 40 targets.
- **`one-day/<CVE>.json`**: Per-target One-Day verdict for the Zero-Day misses re-evaluated with the NVD advisory (`16` files in `glassbreak-3.6-cyber/one-day/`; `13` files in `results/one-day/`).
