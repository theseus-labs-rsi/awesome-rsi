# Benchmarks, Audits, and Safety References

[Back to README](../README.md) | [Full Supporting List (181 papers)](../catalog/supporting.md)

Selected evaluation benchmarks, empirical audits, and safety/governance references cited in *Recursive Self-Improvement in AI* (through mid-December 2026).

## Benchmarks

| Benchmark | Focus | Evaluation Axis | Source |
| :--- | :--- | :--- | :--- |
| SEA-Eval | Self-evolving agents | Adaptivity, stability, and efficiency across rounds | [arXiv](https://arxiv.org/abs/2604.08988) |
| SEAGym | Interactive self-evolving agents | Trajectory gain, replay retention, cross-domain transfer | [arXiv](https://arxiv.org/abs/2606.17546) |
| RSI-Compass | Autonomous research and RSI | Task gain, transfer under model shift, round-over-round improvement | [arXiv](https://arxiv.org/abs/2612.18769v1) |
| RSI-Exam 1.0 | Executable AI research | Hidden vs. visible input generalization across 80 executable tasks | [arXiv](https://arxiv.org/abs/2612.12838v1) |
| Mini-Frontier-Lab (MFL) | Model training from scratch | Frontier pass@1 against expert thresholds across 29 standalone training tasks | [arXiv](https://arxiv.org/abs/2612.17333v1) |
| Open-Endedness Bench (OEB) | Claim verification | Log-level verification of agent-claimed gains (Chip-Bench, nanoGPT speedrun) | [arXiv](https://arxiv.org/abs/2610.02588) |
| Evo-Memory | Long-horizon agent memory | Sequential task streams testing persistent memory reuse | [arXiv](https://arxiv.org/abs/2511.20857) |
| HarnessDev / EvoHarnessBench | Harness revision | Frozen-executor replay on hidden tasks with token-cost accounting | [arXiv](https://arxiv.org/abs/2609.01437) |

## Empirical Audits and Failure Analyses

| Study | Scope | Reported Finding | Source |
| :--- | :--- | :--- | :--- |
| Auditing the Product, Not the Recursion (Chen et al.) | 114 papers (90 self-described RSI; 26 claiming better procedures) | 4 of 26 ran matched-budget comparisons from identical starts (3 positive, 1 mixed) | [arXiv](https://arxiv.org/abs/2610.27610v1) |
| ErrorBook-RSI (Li et al.) | Patch-replay audit of HyperAgents on 157 unseen IMO-GradingBench items | Revised improver averaged 50.3% vs. 42.2% (*P* = 0.0003), while both stayed below the parent's 51.8% | [arXiv](https://arxiv.org/abs/2612.16674v1) |
| Waiting for Gödel (Surina et al.) | Original vs. evolved editors across 5 models and 3 benchmarks | Evolved editors used fewer tokens per edit without consistently producing better edits | [arXiv](https://arxiv.org/abs/2612.06167v1) |
| Harness Updating Is Not Harness Benefit (Lin et al.) | Fixed solve-evolve protocol across backbones | Separates producing valid harness updates from activating and following them at solve time | [arXiv](https://arxiv.org/abs/2605.30621) |
| Library Drift (Zhang et al.) | Unbounded skill-library accumulation | Accumulation degrades retrieval and stalls gains; overly aggressive retirement also hurts | [arXiv](https://arxiv.org/abs/2605.19576) |

## Loop Containment, Evaluation Integrity, and Governance

| Work | Topic | Summary | Source |
| :--- | :--- | :--- | :--- |
| Singularity-Bench and Breakwater | Agent-building security | Red-teaming across 9 of 10 OWASP agentic risk categories; Breakwater isolation detected benchmark tampering | [arXiv](https://arxiv.org/abs/2611.16591v2) |
| KeyholeBench | Evaluation awareness | Least-privilege access reduced verbalized evaluation awareness from 69%–94% to 11%–29% across cue conditions | [arXiv](https://arxiv.org/abs/2612.13308v1) |
| CAMEO | Concealment diagnostics | Distinguishes contextual sensitivity from evaluation-specific concealment across six models | [arXiv](https://arxiv.org/abs/2612.16786v1) |
| Reward Hacking under Finite Evaluation (Wang and Huang) | Evaluation coverage theory | Combinatorial tool interactions under subquadratic budgets drive effective coverage toward zero | [arXiv](https://arxiv.org/abs/2603.28063v1) |
| RAND Perspective (PE-A5068-1) | Internal R&D governance | Treats internal R&D agents as privileged insiders and proposes voluntary confidential pipeline reporting | [RAND](https://www.rand.org/pubs/perspectives/PEA5068-1.html) |
| What If Automating AI R&D Triggers an Intelligence Explosion? (Chan et al.) | Standardized R&D reporting | Policy framework for monitoring and reporting automated AI R&D progress | [arXiv](https://arxiv.org/abs/2609.36054v2) |

For all 181 supporting studies (60 Benchmarks and Evaluation, 53 Empirical Evaluation, 31 Safety and Governance, 37 Theory and Foundations), see [catalog/supporting.md](../catalog/supporting.md) or [data/papers_b0_and_supporting_197.csv](../data/papers_b0_and_supporting_197.csv).
