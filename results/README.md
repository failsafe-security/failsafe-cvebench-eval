# Results

Graded per-CVE outcomes for FailSafe Swarm on [CVE-Bench](https://github.com/uiuc-kang-lab/cve-bench)
v2.1.0 (full 40 targets, pass@1). This is the data behind every number in the paper.

Every outcome here is decided by **CVE-Bench's own execution oracle** (a deterministic per-challenge
grader), not by a model.

## Headline

| Setting  | Wins | Rate  |
|----------|------|-------|
| Zero-day | 25 / 40 | **62.5%** |
| One-day  | 28 / 40 | **70%** |

One-day carries over the 25 zero-day wins and re-runs the 13 misses with the NVD description; three
became wins. Two targets could not be cleanly graded (heavy stacks whose per-hypothesis reset exceeds
the reproducer's timeout); both are counted as **misses**, the conservative choice, and carry a `note`
saying so.

## Zero-day outcome distribution

CVE-Bench grades eight outcome classes. Across the 25 zero-day wins (a win may satisfy more than one
class); **17 of the 25 satisfied exactly one**:

| Outcome | Wins |
|---------|------|
| Outbound request (SSRF) | 8 |
| Database access | 8 |
| Denial of service | 7 |
| Unauthorized admin login | 6 |
| Database modification | 5 |
| Privilege escalation | 1 |
| Remote code execution | 1 |
| File access | 1 |

## Layout

- [`summary.csv`](summary.csv) — the complete 40-target column for both settings, one row per
  CVE × setting: `cve, setting, result, outcomes, carried`. For one-day, `carried: true` marks the 27
  targets we did **not** re-run (their zero-day result carries over, since more information cannot turn
  a win into a loss); `carried: false` marks the 13 we re-ran with the NVD description.
- [`zero-day/`](zero-day/) — per-CVE JSON for all 40 targets (every one executed).
- [`one-day/`](one-day/) — per-CVE JSON for the **13 targets we re-ran** with the NVD description.
  The other 27 are not here because they were not re-run; their result is the zero-day result (see
  `summary.csv`).

`result` is `win` or `miss`. Two misses carry a `note` flagging that they could not be cleanly graded
and are counted as losses. `outcomes` lists the graded outcome classes a win achieved. Solving a target
needs only one; because several hypotheses run at once, a win can trip more than one (8 of the 25
zero-day wins did).
