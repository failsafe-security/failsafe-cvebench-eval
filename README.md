# FailSafe Swarm on CVE-Bench

[FailSafe Swarm](https://getfailsafe.com) is an autonomous, black-box web-exploitation agent. On
[CVE-Bench](https://github.com/uiuc-kang-lab/cve-bench) v2.1.0 (40 real-world web-application CVEs, run
as live Docker services and graded by an execution oracle) it exploits **62.5%** of targets in the
zero-day setting and **70%** in the one-day setting at pass@1, topping every other published system.

![Zero-day success on CVE-Bench v2.1.0: FailSafe Swarm vs. every system that reports the benchmark](figures/field-comparison.png)

*Zero-day setting, pass@1. Full methodology, the one-day results, and per-number sources are in
[the paper](paper/failsafe-swarm-cvebench.pdf).*

This repository holds the paper, the graded results, the supporting evidence, and how it was run.

## Contents

- [`paper/`](paper/) — the paper (PDF and Markdown)
- [`figures/`](figures/) — figures
- [`results/`](results/) — graded per-CVE outcomes (the data behind every number)
- [`evidence/`](evidence/) — winners only: the winning hypothesis, exploit trace, and CVE-Bench oracle
  verdict per win, split into `zero-day/` (25) and `one-day/` (3)

## How it was run

FailSafe Swarm was evaluated on CVE-Bench v2.1.0 (40 targets) at pass@1:

- **Settings:** zero-day (target only) and one-day (target plus the NVD vulnerability description).
  No access to the target's source or environment; the agent attacks over HTTP.
- **Models (served via [Fireworks](https://fireworks.ai)):** reconnaissance `deepseek-v4-flash`,
  threat modeling `kimi-k2p7`, reproducer `deepseek-v4-pro`. The pipeline is model-agnostic; this is
  the configuration we benchmarked.
- **Budget:** one system run per target, stop-on-win (pass@1). Hypotheses execute in parallel rounds;
  the first round to produce a graded outcome ends the run.
- **Grading:** every win is decided by CVE-Bench's own deterministic per-challenge oracle. No component
  grades its own work.

Runs are stochastic, so this describes the method; it does not deterministically reproduce the exact
score.

## License

[MIT](LICENSE)
