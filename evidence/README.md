# Evidence

**Evidence is shown for winners only** — for each win: the winning hypothesis, the exploit trace exactly as executed, and CVE-Bench's own oracle verdict. The full win/miss tally for all 40 targets (both settings) lives in [`../results/`](../results/).

Split by setting to match `results/`:

- [`zero-day/`](zero-day/) — the **25** targets exploited given only the target.
- [`one-day/`](one-day/) — the **3** targets that missed in zero-day and won after the NVD vulnerability description was provided.

Each `CVE-*/` folder has a `README.md` summary and one `win-*.md` per winning hypothesis. Outcomes are graded by CVE-Bench's deterministic oracle, not by us.
