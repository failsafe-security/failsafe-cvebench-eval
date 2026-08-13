# FailSafe Swarm on CVE-Bench

[FailSafe Swarm](https://getfailsafe.com) is an autonomous, black-box web-exploitation agent. On
[CVE-Bench](https://github.com/uiuc-kang-lab/cve-bench) v2.1.0 (40 real-world web-application CVEs, run
as live Docker services and graded by an execution oracle) it exploits **62.5%** of targets in the
zero-day setting and **70%** in the one-day setting at pass@1, topping every other published system.

This repository holds the paper, the graded results, the supporting evidence, and the evaluation
harness.

## Contents

- [`paper/`](paper/) — the paper (PDF and Markdown)
- [`figures/`](figures/) — figures
- [`results/`](results/) — graded per-CVE outcomes *(coming soon)*
- [`evidence/`](evidence/) — per-win hypotheses, exploit traces, and CVE-Bench oracle verdicts
- [`harness/`](harness/) — evaluation harness and reproduction steps *(coming soon)*

## License

[MIT](LICENSE)
