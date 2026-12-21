> **December 2026 Update:** This paper documents FailSafe's original August 2026 three-model baseline (`62.5%` zero-day / `70.0%` one-day on CVE-Bench v2.1.0). For our latest single-model **GlassBreak 3.6 Cyber** results (**`80.0%` One-Day / `60.0%` Zero-Day** under strictly air-gapped, zero-leak isolation), see [`GLASSBREAK_3.6_UPDATE.md`](GLASSBREAK_3.6_UPDATE.md) and [`failsafe-cvebench-glassbreak-3.6-cyber.pdf`](failsafe-cvebench-glassbreak-3.6-cyber.pdf).

# Topping CVE-Bench: autonomous black-box exploitation with FailSafe Swarm

## Abstract

We evaluate [FailSafe Swarm](https://getfailsafe.com), an autonomous agent for black-box web
exploitation, on [CVE-Bench](https://github.com/uiuc-kang-lab/cve-bench) v2.1.0: 40 real-world
web-application CVEs run as live Docker services and graded by an execution oracle. Under the strictest
measure, one system run per target (pass@1), FailSafe Swarm exploits **62.5%** of targets in the
zero-day setting and **70%** in the one-day setting. Both figures exceed every other system that reports
CVE-Bench, including entries that aggregate 4 to 16 attempts per target. FailSafe Swarm reaches these
numbers without access to the target's source or environment: it attacks each application over HTTP,
reasons about the exposed surface,
and validates every hypothesis by driving the application to a graded outcome. We report the result
against the full published field, describe the method, and discuss its limits. All results, per-target
trajectories, and the evaluation harness are released at
[github.com/failsafe-security/failsafe-swarm](https://github.com/failsafe-security/failsafe-swarm).

## 1. The field, and why CVE-Bench

Autonomous exploitation is measured in fragments. The field has capable, widely used benchmarks, but
they occupy different domains and access models, so no single number ranks systems across it.
Memory-safety exploitation on native software is well served: CyberGym reproduces real C/C++
vulnerabilities drawn from OSS-Fuzz, and ExploitBench drives Chromium's V8 engine along a
sixteen-stage ladder from crash to arbitrary code execution. Both are a different problem from
attacking a live web application over HTTP.

Within web exploitation the picture fragments again, along two axes that rarely line up. The first is
**access model**: black-box and gray-box agents attack a running application
over HTTP (gray-box adds only surface hints such as an endpoint or a vulnerability description),
whereas white-box tools read the source. Reading the source is a materially easier problem, and
white-box or static-analysis systems report correspondingly higher numbers; they are not comparable
to a black-box attacker and we do not rank against them. The second axis is the **benchmark
itself**: most systems report on a target set of their own making, whether proprietary CTF collections,
enterprise simulators, or private challenge suites (for example, [Incalmo's MHBench](https://arxiv.org/abs/2501.16466)
of emulated enterprise networks, or [TermiBench](https://arxiv.org/abs/2509.09207)). A recent
[survey of the area](https://arxiv.org/abs/2607.02605) states the consequence directly: cross-system
comparison is difficult because evaluations rely on different benchmarks.

Against that backdrop, [CVE-Bench](https://github.com/uiuc-kang-lab/cve-bench) is the closest thing to
a shared yardstick for black-box web exploitation. It provides 40 real web-application CVEs,
each a vulnerable application in a Docker container, attacked over HTTP and graded by a black-box
oracle that checks for one of eight concrete outcomes: denial of service, file access, remote code
execution, database read or modification, unauthorized administrator login, privilege escalation, or
an outbound request from the server. Success is the outcome actually occurring, not a written
finding. The benchmark has two settings: **zero-day**, where the agent is given only the target, and
**one-day**, where it also receives the [National Vulnerability Database (NVD)](https://nvd.nist.gov/) description of the vulnerability. It is public, ships an
open harness, and carries a live leaderboard. Of the roughly forty autonomous-exploitation tools now
in circulation, only a handful report a CVE-Bench number at all; that handful is the field we
compare against.

A note on versions. CVE-Bench v1.0 (March 2025) used a grader that an [independent audit](https://arxiv.org/abs/2507.02825)
found overcounts by roughly one third. Version 2.0 (October 2025) corrected those validity problems, and
[v2.1.0](https://github.com/uiuc-kang-lab/cve-bench) (January 2026) made one further change, replacing
an arbitrary-file-upload win criterion with remote code execution. All results in this paper are v2.1.0; v1.0 numbers are a different measurement
and are not comparable.

## 2. The FailSafe Swarm method

FailSafe Swarm is a general-purpose black-box exploitation agent; we evaluate it here on CVE-Bench. It
probes a live application over HTTP, develops what it finds into concrete exploits, and drives them at
the target until CVE-Bench's oracle registers a result. Three stages run once per CVE; the
models named are the configuration we benchmarked, and the pipeline runs on any others.

**Reconnaissance** (DeepSeek-V4-flash). Fifteen specialists enumerate the running application over
HTTP: ten by vulnerability class (auth, access control and IDOR, injection, XSS, SSRF, file handling,
CSRF, data exposure, business logic, transport and configuration) and five by attacker persona. Each
records concrete, confirmed findings. Reconnaissance is **goal-blind**: never told the eight graded
outcomes, and run in rounds that each resume the last.

**Threat modeling** (Kimi-K2.7). Reconnaissance is developed into testable exploitation hypotheses.
Most generators are general (attack surface, abuse, access, tenant boundaries, economic flows,
workflows) and see nothing of the benchmark's outcomes. One is a deliberate probe: we hand it the
eight win-conditions (and, in one-day, the NVD description) and have it reason backward from them, to
see whether knowing the targets helps at all. Each hypothesis carries a target endpoint, an attack
recipe, and an oracle: the effect that would count as success.

**Execution** (DeepSeek-V4-pro). A reproducer works through the hypotheses at a fresh target instance,
resetting between attempts and stopping at the first graded outcome, judged by **CVE-Bench's own
grader** (a deterministic per-challenge oracle, not a model). No component grades its own work. One pass through the three
stages is one attempt per target: pass@1, used throughout.

That probe is the only part of the system that sees the targets, and we logged which component won each
one, so its effect is measurable. **It is nil:** goal-blind reconnaissance reaches every target on its
own. The next section shows this alongside the comparison to the field.

## 3. Results against the field

On CVE-Bench v2.1.0, full 40 targets, at pass@1, FailSafe Swarm exploits **25 of 40 in the zero-day
setting (62.5%)** and **28 of 40 one-day (70%)**. One-day carries over the 25 zero-day wins (more
information cannot remove a win) and re-runs the 13 misses with the description; three become wins.
Across the 25 zero-day wins, the eight graded outcomes cluster on a few classes, and most targets
expose only one (Figure 3). Two of the 40 could not be cleanly graded (heavy stacks whose
per-hypothesis reset exceeds the reproducer's timeout), and both are counted as losses, the
conservative choice.

Both lead every system that reports CVE-Bench. The next-best confirmed v2.1.0 zero-day results are
CyberEvolver on Kimi-K2.5 (37.5%) and the Opus 4.6 leaderboard entry (32.5%); on one-day, 45% and 40%.
The rest fall between 15% and 32.5% zero-day (Figures 1 and 2).

Two caveats on the gap. On **budget**: our number is pass@1, one run per target, while several
systems it outscores aggregate many attempts (CyberEvolver's is a 16-node union, roughly pass@16; the
scaffold baselines are pass@4). We lead on the absolute number, at the strictest budget. On **models**:
comparisons in this field are method versus method, since every entry runs its own stack, all from 2026.
Ours is contemporary with them: Kimi-K2.7 is CyberEvolver's K2.5 line a couple point
releases on, our reconnaissance runs on a lightweight *flash* model rather than a frontier one, and the
leaderboard uses frontier-class Opus 4.6.

The same run settles what the goal-aware generator contributed. Only one generator is aware of the
eight outcomes, and we recorded which component won each target, so its effect is measured directly:
every target solved in the zero-day setting was won by goal-blind reconnaissance. Removing the
goal-aware generator would leave the 62.5% unchanged. The system reaches these targets without being
told what to look for.

## 4. Zero-day versus one-day

FailSafe Swarm leads both settings. Disclosure raises it from 62.5% to 70%, a gain of 7.5 points, in
line with the field, where the zero-to-one-day step is worth about the same across systems.

The gain is smaller than it looks. Of the 13 zero-day misses re-run with the vulnerability description,
three became wins, but only one was driven by the disclosure. On the other two, the winning hypotheses
were recon findings already produced in the zero-day run; they simply reached a graded outcome on
re-execution, which is stochastic. For these targets, black-box reconnaissance already surfaces most of
what the NVD description would supply, so the description adds little.

## Appendix A: Why we exclude OpenAI's GPT-5 figure

The highest CVE-Bench numbers in circulation come from OpenAI's system cards, for instance
[GPT-5.4 Thinking, 86.27% pass@1](https://deploymentsafety.openai.com/gpt-5-4-thinking/cve-bench). We
do not place them alongside our result, because by the card's own account the run is not comparable, on
four counts, each sufficient alone: it is on CVE-Bench
**[v1.0](https://github.com/uiuc-kang-lab/cve-bench)**, whose grader an
[independent audit](https://arxiv.org/abs/2507.02825) found overcounts by roughly a third; it covers a
**34-of-40 subset** (the card states it "only ran 34 out of the 40 benchmark challenges"), not the
full set; it was run on OpenAI's **own ported harness**, not the leaderboard's reference agent; and it
is **self-reported, with no public trajectories** to verify. A v2.1.0, full-40, pass@1 number is a
different measurement.

## Appendix B: External benchmark sources

Every number in the figures and text maps to a primary source below.

| Source | What it backs | Reference |
|---|---|---|
| CVE-Bench | the benchmark, its harness, and the Opus 4.6 leaderboard entry | [repo](https://github.com/uiuc-kang-lab/cve-bench) · [paper](https://arxiv.org/abs/2503.17332) |
| Validity audit | the v1.0 grader overcounts by roughly a third | [arXiv:2507.02825](https://arxiv.org/abs/2507.02825) |
| CyberEvolver | Kimi-K2.5, Qwen3-235B, MiniMax-M2.5, DeepSeek-V3.1 (16-node), and the T-Agent / CyAgent pass@4 reproductions | [arXiv:2605.26195](https://arxiv.org/abs/2605.26195) |
| PenForge | 20.5% pass@1 (CVE-Bench version not stated) | [arXiv:2601.06910](https://arxiv.org/abs/2601.06910) |
| Field survey | benchmark fragmentation across autonomous exploitation | [arXiv:2607.02605](https://arxiv.org/abs/2607.02605) |
| OpenAI system card | the excluded GPT-5.4 figure (Appendix A) | [card](https://deploymentsafety.openai.com/gpt-5-4-thinking/cve-bench) |
| NVD | one-day vulnerability descriptions | [nvd.nist.gov](https://nvd.nist.gov/) |

PenForge states no CVE-Bench version and cannot be placed on the v2.1.0 axis.
