<a id="readme-top"></a>

<div align="center">

<h1>Awesome Recursive Self-Improvement (RSI)</h1>

<strong>A taxonomy-first, auditable map of recursive self-improvement research.</strong>

<p>
  <a href="#paper-catalog"><img alt="Papers" src="https://img.shields.io/badge/L1--L5%20papers-918%20(1%2C115%20total)-2563eb?style=flat-square"></a>
  <a href="https://arxiv.org/abs/2609.11873"><img alt="Companion survey" src="https://img.shields.io/badge/Companion%20Survey-arXiv%3A2609.11873-b31b1b?style=flat-square&amp;logo=arxiv&amp;logoColor=white"></a>
  <a href="https://theseus-labs-rsi.github.io/"><img alt="Project Page" src="https://img.shields.io/badge/Project%20Page-theseus--labs--rsi-7c3aed?style=flat-square"></a>
</p>

<p>
  <a href="#start-here">🚀 Start Here</a> &nbsp;•&nbsp;
  <a href="https://arxiv.org/abs/2609.11873">📄 Survey</a> &nbsp;•&nbsp;
  <a href="#citation">📝 Cite</a> &nbsp;•&nbsp;
  <a href="#taxonomy-at-a-glance">🧭 Taxonomy</a> &nbsp;•&nbsp;
  <a href="#paper-catalog">📚 Catalog</a> &nbsp;•&nbsp;
  <a href="#industry-practices">🏭 Industry Cases</a> &nbsp;•&nbsp;
  <a href="#datasets">📊 Datasets</a> &nbsp;•&nbsp;
  <a href="#latest-updates">🆕 Updates</a> &nbsp;•&nbsp;
  <a href="#contributing">🤝 Contribute</a>
</p>

</div>

> This repository accompanies ***Recursive Self-Improvement in AI*** (revised December 2026; earlier preprint posted as [*The Last AI Built by Humans: Toward Genuine Recursive Self-Improvement*](https://arxiv.org/abs/2609.11873), [arXiv:2609.11873](https://arxiv.org/abs/2609.11873)). Interactive visualizations are hosted at [theseus-labs-rsi.github.io](https://theseus-labs-rsi.github.io/).

> Every cataloged paper retains its stable identifier, primary autonomy level (B0 / L1–L5 / Supporting), and primary target layer, and is also available in clean CSV format under [`data/`](./data/papers_l1_l5_918.csv).

Recursive self-improvement (RSI) occurs when an AI system revises a procedure it uses to improve itself and puts that revision to work in a later round. Taking the improvement loop as the unit of analysis, we classify systems by which improvement responsibilities are delegated to AI rather than prescribing a fixed chronological order. Levels capture autonomy over what is changed, how it is changed, and where later learning experience comes from; they are not paper-quality rankings.

<div align="center">
  <img src="./rsi-overview.png" width="96%" alt="RSI autonomy overview across L1-L5 and representative systems.">
  <br>
  <em><b>Figure 1.</b> Overview of the five RSI autonomy levels (L1–L5) and representative systems. Responsibilities can overlap and need not emerge in a fixed sequence.</em>
</div>

---

<a id="start-here"></a>

## Start Here <sub><a href="#readme-top">↑ top</a></sub>

Use this repository according to the question you are trying to answer. The full level catalogs under [`catalog/`](./catalog/L1.md) and [`data/`](./data/papers_l1_l5_918.csv) serve as the reference layer; these routes are the faster entry points.

| Your question | Start with |
| --- | --- |
| **How do I enter the field?** | Follow the [Reading Paths](#reading-paths), then use the [L1–L5 overview](#taxonomy-at-a-glance) to place each paper. |
| **Does a system really demonstrate RSI?** | Apply the [improvement-loop anatomy](#rsi-improvement-loop-anatomy) and inspect the [L5 matched-budget comparisons](#l5-controlled-comparisons). |
| **Where is capability saturating vs. still open?** | See the [cross-domain HCI baseline](#hci-baseline) (393 observations) and [application regimes](#application-regimes). |
| **What has changed recently in research and industry?** | Read [Latest Updates](#latest-updates), the [Public Industry Practices](#industry-practices) timeline, and the full [70-organization catalogue](./docs/industry-landscape.md). |
| **Where are the evaluation benchmarks and safety audits?** | Browse [Benchmarks, Audits, and Safety References](./docs/benchmarks-and-governance.md) and [Supporting Studies (197 papers)](./catalog/supporting.md). |

> **Curation rule:** A source enters the catalog only when it adds a distinct mechanism, result, or material correction; has a primary source; and supports a clear RSI boundary claim. Other leads remain outside the catalog until verified.

---

<a id="latest-updates"></a>

## Latest Updates <sub><a href="#readme-top">↑ top</a></sub>

This section logs material updates to this repository, including new source-verified research, industry coverage, and curation. It is editorially separate from the taxonomy snapshot, so a release, project page, or repository update is never presented as a peer-reviewed paper by default.

1. **2026-12 — Synchronized with the December 2026 manuscript revision (*Recursive Self-Improvement in AI*):** Expanded the unified inventory through December 15, 2026 to **918** L1–L5 method papers (**1,115** total with 16 B0 references and 181 supporting studies) and **70** industrial organizations ([docs/industry-landscape.md](./docs/industry-landscape.md)); added updated overview, HCI, application-regime, and 918-paper landscape figures; added L5 matched-budget evidence and benchmark/safety indexes ([docs/benchmarks-and-governance.md](./docs/benchmarks-and-governance.md)); split full level catalogs into [`catalog/`](./catalog/L1.md) and released clean CSV datasets under [`data/`](./data/papers_l1_l5_918.csv).
   ![](https://img.shields.io/badge/-Repository-475569) ![](https://img.shields.io/badge/-Research-2563eb) ![](https://img.shields.io/badge/-Industry-0f766e) ![](https://img.shields.io/badge/-Curation-7c3aed)

1. **2026-11-29 — Recent self-improvement papers added:** Added [Self-Upgrading Embodied Agents](https://arxiv.org/abs/2611.31117) to [L1](#1-l1---autonomy-over-improvement-execution) and [ELITE](https://arxiv.org/abs/2611.21056) to [L5](#5-l5---from-environmental-adaptation-to-meta-improvement), alongside 38 further independently screened papers on memory, skills, harness evolution and embodied agents, with classification boundaries noted in their entries.
   ![](https://img.shields.io/badge/-Repository-475569) ![](https://img.shields.io/badge/-Research-2563eb)

1. **2026-09-29 — Harness- and meta-level RSI papers added:** Added [Harness-Zero: Harness Distillation via Agent-as-Harness](https://arxiv.org/abs/2609.24974) ([code](https://github.com/metaevo-ai/harness-zero)) to [L2](#2-l2---autonomy-over-improvement-strategies) and [Meta Context Engineering via Agentic Skill Evolution](https://proceedings.mlr.press/v306/ye26g.html) ([arXiv](https://arxiv.org/abs/2601.21557), [code](https://github.com/metaevo-ai/meta-context-engineering)) to [L5](#5-l5---from-environmental-adaptation-to-meta-improvement) after checking their primary sources and classification boundaries.
   ![](https://img.shields.io/badge/-Repository-475569) ![](https://img.shields.io/badge/-Research-2563eb)

1. **2026-09-25 — Recent RSI sources reviewed:** Added [AIDE²](https://arxiv.org/abs/2609.26457) to [L5](#5-l5---from-environmental-adaptation-to-meta-improvement), added Meta's [Organizational Second Brain](https://engineering.fb.com/2026/09/02/ml-applications/organizational-second-brain-ai-learns-from-experts/) to [Public Industry Practices](#industry-practices), and reconciled six catalog titles with their current arXiv records.
   ![](https://img.shields.io/badge/-Repository-475569) ![](https://img.shields.io/badge/-Research-2563eb) ![](https://img.shields.io/badge/-Industry-0f766e)

1. **2026-09-24 — Paper and industry coverage expanded:** Added [GPTSwarm](https://arxiv.org/abs/2402.16823) to [L2](#2-l2---autonomy-over-improvement-strategies) and [Dream-RSI](https://arxiv.org/abs/2609.14858) to [L5](#5-l5---from-environmental-adaptation-to-meta-improvement), added two [industry cases](#industry-practices), and linked a related agent-focused survey in [Reading Paths](#reading-paths) after checking their primary sources.
   ![](https://img.shields.io/badge/-Repository-475569) ![](https://img.shields.io/badge/-Research-2563eb) ![](https://img.shields.io/badge/-Industry-0f766e)

1. **2026-09-19 — Public Industry Practices added:** A new [source-verified timeline](#industry-practices) launched with **11** publicly disclosed cases in which AI systems contribute to AI R&D, training or inference infrastructure, or retained self-improvement loops. Each entry distinguishes the reported result from the limits of its RSI claim. [[Browse the timeline](#industry-practices)]
   ![](https://img.shields.io/badge/-Repository-475569) ![](https://img.shields.io/badge/-Industry-0f766e) ![](https://img.shields.io/badge/-Curation-7c3aed)

1. **2026-09-10 — Companion survey released:** [*The Last AI Built by Humans: Toward Genuine Recursive Self-Improvement*](https://arxiv.org/abs/2609.11873) introduces HCI and the L1–L5 RSI roadmap used by this repository. [[Paper](https://arxiv.org/abs/2609.11873)]
   ![](https://img.shields.io/badge/-Research-2563eb) ![](https://img.shields.io/badge/-Survey-7c3aed) ![](https://img.shields.io/badge/-arXiv-b31b1b)

<details>
<summary><strong>Update policy</strong></summary>

- Include a repository update only when it adds or materially revises source-verified coverage; sources remain limited to primary research, official organization posts, technical reports, release notes, or maintained project pages.
- Tag repository updates as `Repository` and use `Research`, `Industry`, or `Curation` to indicate the affected coverage. When highlighting a single source, state its material type (`Paper`, `Survey`, `Technical Report`, `Official Blog`, `Release`, or `Project`). State the update date and give a neutral explanation of its RSI relevance.
- Link research to an official proceedings page, DOI, or arXiv record; link industry items to the organization's original publication, never to a repost or social-media summary; link repository updates to the affected section.
- An update is not automatically an in-scope taxonomy paper. It enters the L1–L5 catalog only after the same paper-level relevance review.

</details>

<a id="industry-practices"></a>

## Public Industry Practices <sub><a href="#readme-top">↑ top</a></sub>

This timeline records **publicly disclosed cases in which AI systems participate in their organization's AI R&D, training or inference infrastructure, or a retained self-improvement loop**. It is deliberately separate from the paper catalog: each item is linked to a primary organization source and is **not** evidence that the system autonomously trained a successor frontier model. Results below are organization-reported, not independently reproduced.

Entries are ordered by publication date (newest first). "Boundary" names the most important limitation on the RSI claim rather than treating all feedback-driven optimization as equivalent. For the complete **70-organization** neutral catalogue mapped to B0–L5 through mid-December 2026 (Supplementary Table 2), see **[docs/industry-landscape.md](./docs/industry-landscape.md)** and **[data/industry_landscape_70.csv](./data/industry_landscape_70.csv)**.

| Date | Organization / primary source | Publicly disclosed practice | Reported result and boundary |
| --- | --- | --- | --- |
| 2026-09-17 | [Z.ai — *Toward Recursive Self-Improvement: How GLM Built Its Own Inference Infrastructure*](https://z.ai/blog/glm-built-its-inference-infrastructure) | GLM-5.3 proposed and validated optimizations for the production inference infrastructure serving GLM-5.3-Flash, using correctness checks, execution traces, microbenchmarks, and end-to-end measurements. | Production-ready in under two weeks; end-to-end throughput reached about **3×** the initial version. This improves serving infrastructure, not GLM's own weights. |
| 2026-09-17 | [Anthropic — *Measurements for Understanding the Pace of AI Development Inside Frontier Labs*](https://www.anthropic.com/institute/measuring-pace-of-ai-development) | Anthropic measured Claude's participation across its internal AI-development work. | As of August 2026, Claude was reported to lead about **26%** of measured AI-R&D work and to collaborate on over **90%**; no measured task category was fully autonomous. |
| 2026-09-06 | [OpenAI — *Research Acceleration: The View Inside OpenAI*](https://openai.com/index/research-acceleration-view-inside-openai/) | OpenAI researchers used coding agents for research code, experiment support, and infrastructure troubleshooting; the organization measured their use across the AI R&D workflow. | By mid-August, agent runtime amounted to **3.1 eight-hour agent-days per human workday** across the research organization. This measures activity, not research productivity; over half of successful tasks estimated at 4–8 human hours still involved human intervention. |
| 2026-09-02 | [Meta — *An Organizational Second Brain*](https://engineering.fb.com/2026/09/02/ml-applications/organizational-second-brain-ai-learns-from-experts/) | Meta describes an agent that turns expert corrections into diagnosed edits to its knowledge files and reasoning recipes, validates them with replay and regression tests, and adds the triggering cases to its regression suite after experts approve and land the edits. | Meta reports validated knowledge edits with zero regressions across improvement cycles. Experts approve changes before they land; the roughly **80%** reduction in tokens per turn followed a separate restructuring into targeted recipes, not a measured gain from each improvement cycle. This does not retrain the model. |
| 2026-08-28 | [Tencent Hunyuan — *Tencent Releases and Open-Sources Tencent Hy4 Preview*](https://www.tencent.com/tencent-releases-and-open-sources-tencent-hy4-preview/) | Hy4 preview participated in its own R&D, including training methods, data strategy, evaluation, and low-level operator optimization; it also iterated on inference-system bottlenecks using experimental feedback. | Tencent reports **31.8%** end-to-end inference-throughput improvement. The objectives and acceptance process remain externally defined. |
| 2026-07-29 | [OpenAI — *How GPT-5.6 Fuses Frontier Intelligence with Frontier Efficiency*](https://openai.com/index/gpt-5-6-frontier-intelligence-efficiency/) | GPT-5.6 Sol analyzed production workloads, tested routing and forward-pass changes, rewrote production Triton/Gluon operators, and ran architecture experiments for speculative-decoding models. | OpenAI reports **20%** lower end-to-end serving cost and over **15%** token-generation efficiency improvement for speculative decoding. Neither figure means the base model retrained itself. |
| 2026-07-16 | [Moonshot AI — *Kimi K3: Open Frontier Intelligence*](https://www.kimi.com/en/blog/kimi-k3) | Early K3 versions performed most of the team's operator-optimization work late in K3 development, including attention-kernel work and a MiniTriton compiler demonstration. | This is model-assisted development of the software stack; the post does not establish a corresponding whole-training speedup or autonomous model development. |
| 2026-06-23 | [ByteDance Seed — *Seed2.1 Officially Released: Advancing AI Productivity*](https://seed.bytedance.com/en/blog/seed2-1-officially-released-advancing-ai-productivity) | Through "Seed for Seed," Seed2.1 entered internal model R&D for evaluation, diagnosis, SFT data, RL-framework optimization, paper reproduction, and experiment validation, with multi-round use of intermediate artifacts and feedback. | Some tasks reportedly run for hours to tens of days. The post does not quantify an independent contribution to the final model or claim end-to-end autonomy. |
| 2026-06-11 | [Recursive — *First Steps Toward Automated AI Research*](https://www.recursive.com/articles/first-steps-toward-automated-ai-research) | An automated research system proposed changes, implemented them, ran and validated experiments, and reused context from earlier runs across small-model training and GPU-kernel benchmarks. | Recursive reports **0.9109** validation BPB on NanoChat Autoresearch versus **0.9372** for its comparison baseline. These are bounded benchmark results, not evidence that a frontier training pipeline is autonomously improving itself. |
| 2026-06 | [Anthropic — *When AI Builds Itself*](https://www.anthropic.com/institute/recursive-self-improvement) | Claude investigated training-cluster failures, modified training code, ran experiments, and reviewed code in Anthropic's development workflow. | Anthropic reports that over **80%** of merged code was attributable to Claude as of May 2026. Controlled training-code experiments should not be read as whole-frontier-training speedups. |
| 2026-05 | [OpenBMB — *ForgeTrain: An LLM Pretraining Framework Built End-to-End by an Autonomous Agent Loop*](https://github.com/OpenBMB/ForgeTrain) | An autonomous coding-agent loop wrote, debugged, and optimized an LLM pretraining framework end-to-end, repeatedly launching training jobs, parsing logs, diagnosing failures, patching code, and passing validation gates. The resulting framework completed MiniCPM4-0.5B pretraining and produced usable model weights. | OpenBMB reports **44.13% MFU** on 64×H100, about **10% above** its Megatron-LM baseline. The coding agent was external to MiniCPM; the matching agent harness is marked as forthcoming rather than included in the public release. |
| 2026-04-02 | [Meta — *KernelEvolve*](https://engineering.fb.com/2026/04/02/developer-tools/kernelevolve-how-metas-ranking-engineer-agent-optimizes-ai-infrastructure/) | Meta's Ranking Engineer Agent autonomously designed, executed, and analyzed model experiments; KernelEvolve retained a search tree while iterating through code generation, compilation, correctness checks, and performance tests for kernels. | Meta reports over **60%** inference-throughput improvement for an Andromeda advertising model on NVIDIA GPUs and over **25%** training-throughput improvement for an advertising model on MTIA. These are not Llama results. |
| 2026-03-18 | [MiniMax — *M2.7: Early Echoes of Self-Evolution*](https://www.minimax.io/news/minimax-m27-en) | M2.7 participated in RL-team workflows and repeatedly improved its own agent framework, tools, skills, and memory from failed trajectories and evaluation feedback. | MiniMax reports coverage of **30–50%** of selected workflows; one autonomous framework experiment ran for over **100** rounds and improved an internal evaluation by **30%**. These are workflow and internal-evaluation results, not a general base-model gain. |
| 2025-05-14 | [Google DeepMind — *AlphaEvolve*](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) | AlphaEvolve used Gemini to generate algorithm candidates that were automatically evaluated and evolved; applications included Google infrastructure and a matrix-multiplication kernel used in Gemini training. | DeepMind reports a **23%** speedup for that training kernel, corresponding to roughly **1%** lower overall Gemini-training time. The search-and-verification harness remains a fixed, externally designed system. |

These cases range from benchmarked research systems to deployed infrastructure. Read each reported gain within the scope stated in its row; none establishes fully autonomous successor-model development. See **[docs/industry-landscape.md](./docs/industry-landscape.md)** for all **70 organizations** (145 entries) grouped by archetype.

## Table of Contents

- [Start Here](#start-here)
- [Latest Updates](#latest-updates)
- [Public Industry Practices](#industry-practices)
- [Reading Paths](#reading-paths)
- [Companion Survey](#companion-survey)
- [Scope and Relevance Decision](#scope-and-relevance-decision)
- [RSI Improvement-Loop Anatomy](#rsi-improvement-loop-anatomy)
- [Taxonomy at a Glance](#taxonomy-at-a-glance)
- [Cross-Domain Capability Baseline (HCI)](#hci-baseline)
- [Application Regimes (S1–S4)](#application-regimes)
- [1. L1 - Improvement Execution](#1-l1---autonomy-over-improvement-execution)
- [2. L2 - Improvement Strategy](#2-l2---autonomy-over-improvement-strategies)
- [3. L3 - Experience Acquisition](#3-l3---autonomy-over-future-learning-experience)
- [4. L4 - Environmental Adaptation](#4-l4---autonomy-in-deployment-and-environmental-adaptation)
- [5. L5 - Recursive Meta-Improvement](#5-l5---from-environmental-adaptation-to-meta-improvement)
- [Open Datasets (CSV)](#datasets)
- [Contributing](#contributing)
- [Citation](#citation)
- [Data Provenance and Validation](#data-provenance-and-validation)

<a id="reading-paths"></a>

## Reading Paths <sub><a href="#readme-top">↑ top</a></sub>

The full catalogs under [`catalog/`](./catalog/L1.md) are designed for reference, while these short routes provide faster entry points:

| Goal | Suggested route |
| --- | --- |
| **Understand the field map** | Start with the [companion survey](https://arxiv.org/abs/2609.11873), then read the [improvement-loop anatomy](#rsi-improvement-loop-anatomy) and the [L1–L5 overview](#taxonomy-at-a-glance). |
| **Study persistent agent improvement** | Read [Voyager](https://arxiv.org/abs/2305.16291) for reusable skills and automatic curricula, then browse [L3](#3-l3---autonomy-over-future-learning-experience) and [L4](#4-l4---autonomy-in-deployment-and-environmental-adaptation). |
| **Study recursive meta-improvement** | Read [Darwin Gödel Machine](https://arxiv.org/abs/2505.22954), [Gödel Agent](https://arxiv.org/abs/2410.04444), and [HyperAgents](https://arxiv.org/abs/2603.19461v2), then inspect [L5](#5-l5---from-environmental-adaptation-to-meta-improvement) and its [controlled comparisons](#l5-controlled-comparisons). |
| **Evaluate claims and loop safety** | Browse [Benchmarks, Audits, and Safety References](./docs/benchmarks-and-governance.md) and [Supporting Studies](./catalog/supporting.md). |
| **Compare agent self-improvement surveys** | Read our [companion survey](https://arxiv.org/abs/2609.11873) alongside [*Self-Improvements in Modern Agentic Systems*](https://arxiv.org/abs/2607.13104), which organizes updates to model parameters and agent scaffolds. For guidance on testing whether a revised improver produces better successors under matched budgets, see [*Diving into Reliable Self-Evolving Agents*](https://doi.org/10.20944/preprints202609.0913.v1), Section 6.3. |

### Evaluation and limitations of self-evolving agents

These studies examine self-evolution rather than propose an additional cataloged improvement loop; they are tracked under supporting studies rather than counted in the 918-paper L1–L5 totals (see [docs/benchmarks-and-governance.md](./docs/benchmarks-and-governance.md) for the full curated index):

- [Auditing the Product, Not the Recursion](https://arxiv.org/abs/2610.27610v1) audits 114 papers and finds that only 4 of 26 studies claiming improved procedures ran matched-budget comparisons from identical starting points.
- [Self-Evolving Agents Can Repair Failures but Struggle to Generalize from Them](https://arxiv.org/abs/2610.22984) studies failure-only evolution and finds a gap between repairing observed failures and generalizing to unseen tasks.
- [Are Self-Evolving Agents Continual Learners?](https://arxiv.org/abs/2610.25858) evaluates existing methods under shifting task streams and reports stability and interference problems.
- [EvoLink-Bench](https://arxiv.org/abs/2611.34400) proposes long-horizon interdependent task streams for evaluating self-evolving agents.
- [Auditing the Product, Not the Recursion: The Evaluation Evidence Behind Recursive Self-Improvement Claims](https://arxiv.org/abs/2610.27610) codes 114 studies and finds that evidence for repeatable loops and improved improvers is much less common than product evaluation.
- [Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups](https://arxiv.org/abs/2612.15369) analyzes four generations of recursive collective intelligence, separating gains in information sharing from stable conditional reasoning on HiddenBench. [[Code and data](https://github.com/dgtql/rci-learning-to-share)]

<a id="companion-survey"></a>

## Companion Survey <sub><a href="#readme-top">↑ top</a></sub>

This collection accompanies ***Recursive Self-Improvement in AI*** (revised December 2026; earlier preprint posted as [*The Last AI Built by Humans: Toward Genuine Recursive Self-Improvement*](https://arxiv.org/abs/2609.11873)), by Ying Liu, Yumou Liu, Yi Duan, Zirui Tang, Haodong Chen, Jun Zhou, Zhuang Ma, Haoyu Wang, Bolin Lu, Bangrui Xu, Yukai Wu, Sidi Chen, Yuhan Zhou, Xiaoyou Yu, Shaokun Han, Xuzhou Zhu, Le Zhou, Wei Zhou, Jiachen Liu, Nuozhou Fang, Jiaxin Tian, Ruoyu Chen, Yuxuan Li, Kai Zuo, Kaiyan Zhang, Qianyu Yang, Zijie Wang, Jiantao Qiu, Conghui He, Guoliang Li, Bowen Zhou, Zhiyuan Liu, Zhoufutu Wen, Jihua Kang, Xuanhe Zhou, and Fan Wu.

The paper introduces the Headroom-Closed Index (HCI), develops the B0 and L1–L5 autonomy taxonomy, analyzes empirical evidence separating structural from effective recursion, and examines RSI across scientific discovery, embodied intelligence, software engineering, healthcare, and industrial practice.

[Read on arXiv](https://arxiv.org/abs/2609.11873) · [PDF](https://arxiv.org/pdf/2609.11873) · [Project Page](https://theseus-labs-rsi.github.io/)

<a id="scope-and-relevance-decision"></a>

## Scope and Relevance Decision <sub><a href="#readme-top">↑ top</a></sub>

**The December 15, 2026 inventory retains 918 L1–L5 method papers, alongside 16 B0 in-task reference works and 181 supporting studies (1,115 papers total).** The taxonomy intentionally includes bounded forms and precursors, and responsibilities need not emerge in a strict chronological order (for instance, a system may revise a search procedure at L5 while people still select training tasks and govern deployment):

- **B0 - In-Task Output Iteration (non-RSI reference):** the system iterates on the current output without persistent cross-task system updates.
- **L1 - Improvement Execution:** the system executes a human-defined improvement procedure, and its accepted results persist into later tasks or rounds.
- **L2 - Improvement Strategy:** the system chooses how to improve a specified target, while the objective, evaluation criterion, or acceptance rule remains external.
- **L3 - Experience Acquisition:** the learner's evolving state influences the experience, task, or curriculum acquired next.
- **L4 - Environmental Adaptation:** reusable memory, skills, or deployed agent components are retained and alter later behavior within a fixed improvement process.
- **L5 - Recursive Meta-Improvement:** the system persistently revises and reuses a mechanism that governs subsequent improvement, such as an improver, evaluator, or search policy.

Thus, inclusion does not claim that every entry is a fully autonomous or open-ended RSI system. The B0 and L1–L4 labels make bounded autonomy explicit, and L5 separates structural recursion from effective recursion.

<a id="rsi-improvement-loop-anatomy"></a>

## RSI Improvement-Loop Anatomy <sub><a href="#readme-top">↑ top</a></sub>

Each entry can be interpreted through the same loop: **experience -> candidate modification -> verifier / acceptance rule -> retained improvement -> successor re-entry**. The relevant components are:

| Component | Role in the loop |
| --- | --- |
| **System state** | Persistent state inherited by the next round. |
| **Experience** | Prior interaction outcomes, failures, feedback, or observations that inform an update. |
| **Target** | The object directly modified in the current round (Model, Harness, Evaluation, or Improver). |
| **Improver and strategy** | The mechanism that proposes candidates and decides where or how to search. |
| **Verifier** | The evaluator that applies an acceptance rule, such as tests, rewards, formal checks, or human feedback. |
| **Improvement and successor** | An accepted, retained state change and the next system version that inherits it. |

This anatomy supplies three tests for every claimed RSI loop: **Where does the loop close? What is updated and inherited? Which decisions remain external?**

<div align="center">
  <img src="./assets/rsi-loop-patterns.png" width="98%" alt="Five RSI loop patterns from L1 improvement execution to L5 recursive meta-improvement.">
  <br>
  <em><b>Figure 2.</b> Loop patterns across L1–L5. Gray dashed frames mark decisions retained by people; green dashed frames mark parts of the loop delegated to AI.</em>
</div>

<a id="taxonomy-at-a-glance"></a>

## Taxonomy at a Glance <sub><a href="#readme-top">↑ top</a></sub>

| Level | Papers (Dec 2026) | Share of L1–L5 | Interpretation | Full Catalog |
| --- | ---: | ---: | --- | --- |
| B0 | 16 *(reference)* | — | In-task output iteration without persistent cross-task updates. | [catalog/supporting.md](./catalog/supporting.md) |
| **L1** | **351** | 38.2% | Autonomy over improvement execution. | [catalog/L1.md](./catalog/L1.md) |
| **L2** | **289** | 31.5% | Autonomy over improvement strategies. | [catalog/L2.md](./catalog/L2.md) |
| **L3** | **87** | 9.5% | Autonomy over future learning experience. | [catalog/L3.md](./catalog/L3.md) |
| **L4** | **124** | 13.5% | Autonomy in deployment and environmental adaptation. | [catalog/L4.md](./catalog/L4.md) |
| **L5** | **67** | 7.3% | Recursive meta-improvement over the improvement mechanism. | [catalog/L5.md](./catalog/L5.md) |
| **Total (L1–L5)** | **918** | **100.0%** | Plus 16 B0 + 181 Supporting = **1,115 papers total**. | [papers_l1_l5_918.csv](./data/papers_l1_l5_918.csv) |

<div align="center">
  <img src="./assets/rsi-literature-landscape-918.png" width="78%" alt="Distribution of the 918 surveyed L1-L5 method papers across autonomy levels and primary improvement targets.">
  <br>
  <em><b>Supplementary Figure 1.</b> Distribution of the 918 L1–L5 method papers (through December 15, 2026) across autonomy levels and primary improvement target layers (Model, Harness, Evaluation, Improver).</em>
</div>

<a id="hci-baseline"></a>

## Cross-Domain Capability Baseline (HCI) <sub><a href="#readme-top">↑ top</a></sub>

We normalize **393 protocol-linked model-benchmark observations** across ten domains (2023 through September 2026) using the **Headroom-Closed Index (HCI)**, where `0` denotes the entry-year 90th-percentile frontier and `100` denotes a perfect score. HCI is an outcome-based, mechanism-agnostic index: identical benchmark scores produce identical HCI trajectories whether gains came from human engineering or AI loops. It identifies where static benchmarks approach saturation (such as advanced mathematics at 86.4 and graduate science at 85.8) versus where interactive, stateful workflows retain wide headroom (tool agents at 39.9, software engineering at 52.6), rather than detecting RSI directly.

<div align="center">
  <img src="./assets/rsi-hci-trajectories.png" width="96%" alt="Cross-domain capability trajectories measured by HCI from 2023 through September 2026.">
  <br>
  <em><b>Figure 3.</b> Cross-domain capability trajectories (HCI, 2023 through September 2026). Open circles mark annual domain frontiers; filled symbols identify selected model releases.</em>
</div>

<a id="application-regimes"></a>

## Application Regimes (S1–S4) <sub><a href="#readme-top">↑ top</a></sub>

Across **scientific discovery (S1)**, **embodied intelligence (S2)**, **software engineering (S3)**, and **healthcare (S4)**, the feedback available to test a candidate change governs which persistent updates can be safely verified and reused.

<div align="center">
  <img src="./assets/rsi-application-regimes.png" width="94%" alt="Application regimes across scientific discovery, embodied intelligence, software engineering, and healthcare.">
  <br>
  <em><b>Figure 4.</b> Application regimes and evidence maturity across S1–S4.</em>
</div>

---

<a id="paper-catalog"></a>

<a id="1-l1---autonomy-over-improvement-execution"></a>

## 1. L1 - Improvement Execution <sub><a href="#readme-top">↑ top</a></sub>

The system executes a human-defined improvement procedure and retains accepted results for later tasks or rounds. **351 papers** (38.2% of L1–L5).

### Featured representative papers

| Paper | Representative mechanism |
| --- | --- |
| [STaR](https://arxiv.org/abs/2203.14465) | Bootstraps model-generated rationales into a fixed, correctness-filtered self-training loop. |
| [Constitutional AI](https://arxiv.org/abs/2212.08073) | Establishes critique-and-revision with AI feedback under a human-specified constitution. |
| [ReST](https://arxiv.org/abs/2308.08998) | Generates an offline dataset with the current policy, then improves that policy with offline reinforcement learning. |
| [SPIN](https://arxiv.org/abs/2401.01335) | Generates training data from earlier policy iterations and refines the policy against human-annotated responses. |
| [Self-Rewarding Language Models](https://arxiv.org/abs/2401.10020) | Uses model-generated judgments as a fixed-protocol training signal. |
| [Meta-Rewarding Language Models](https://arxiv.org/abs/2407.19594) | Extends AI-feedback training to iterative refinement of the judging signal. |
| [EDIT](https://arxiv.org/abs/2606.06350) | Uses evidence-diagnosed step revisions to refine a rule-faithful grading signal under human-defined criteria. |
| [Terminal-RSI](https://arxiv.org/abs/2610.22192v3) | Runs recursive self-rewrite and policy-refinement loops for terminal agents within a fixed outer recipe. |

**Full L1 catalog (351 papers + PR #3 EvoRepair):** [catalog/L1.md](./catalog/L1.md) · [Download CSV](./data/papers_l1_l5_918.csv)

<a id="2-l2---autonomy-over-improvement-strategies"></a>

## 2. L2 - Improvement Strategy <sub><a href="#readme-top">↑ top</a></sub>

The system chooses how to improve a specified target, while the objective, evaluation criterion, or acceptance rule remains externally specified. **289 papers** (31.5% of L1–L5).

### Featured representative papers

| Paper | Representative mechanism |
| --- | --- |
| [AutoPrompt](https://arxiv.org/abs/2010.15980) | Uses gradient-guided search to generate discrete prompt tokens for a fixed task. |
| [Automatic Prompt Engineer](https://arxiv.org/abs/2211.01910) | Uses an LLM to propose prompt instructions and an external evaluator to select them. |
| [ProTeGi](https://arxiv.org/abs/2305.03495) | Optimizes prompts through textual gradients and beam search. |
| [EvoPrompt](https://arxiv.org/abs/2309.08532) | Treats prompt optimization as evolutionary search. |
| [Eureka](https://arxiv.org/abs/2310.12931) | Uses LLM-guided evolutionary optimization over reward code for externally specified RL tasks. |
| [ADAS](https://arxiv.org/abs/2408.08435) | Proposes, evaluates, and archives improved agentic system designs. |
| [AFlow](https://arxiv.org/abs/2410.10762) | Searches code-represented agent workflows with execution feedback. |
| [SIM](https://arxiv.org/abs/2611.18856v2) | Retains self-improvement memory across search rounds to guide subsequent strategy selection. |

**Full L2 catalog (289 papers):** [catalog/L2.md](./catalog/L2.md) · [Download CSV](./data/papers_l1_l5_918.csv)

<a id="3-l3---autonomy-over-future-learning-experience"></a>

## 3. L3 - Experience Acquisition <sub><a href="#readme-top">↑ top</a></sub>

The learner's evolving state influences the experience, task, or curriculum acquired next. **87 papers** (9.5% of L1–L5).

### Featured representative papers

| Paper | Representative mechanism |
| --- | --- |
| [POET](https://arxiv.org/abs/1901.01753) | Co-evolves environments and solvers to generate an expanding adaptive curriculum. |
| [Voyager](https://arxiv.org/abs/2305.16291) | Couples automatic curricula with a persistent skill library for open-ended embodied learning. |
| [EnvGen](https://arxiv.org/abs/2403.12014) | Generates and adapts training environments for embodied agents. |
| [Absolute Zero](https://arxiv.org/abs/2505.03335) | Lets a single model propose and solve code-grounded tasks, with a code executor verifying both tasks and answers. |
| [R-Zero](https://arxiv.org/abs/2508.05004) | Co-evolves task proposal and solving to create new learning experience from zero data. |
| [SIMA 2](https://arxiv.org/abs/2512.04797) | Uses Gemini to generate tasks and rewards so the agent can autonomously learn skills in a new virtual environment. |
| [ActiveSaddler](https://arxiv.org/abs/2610.00906v1) | Drives automated curriculum selection for agent harness optimization based on current harness weaknesses. |

**Full L3 catalog (87 papers):** [catalog/L3.md](./catalog/L3.md) · [Download CSV](./data/papers_l1_l5_918.csv)

<a id="4-l4---autonomy-in-deployment-and-environmental-adaptation"></a>

## 4. L4 - Environmental Adaptation <sub><a href="#readme-top">↑ top</a></sub>

Reusable memory, skills, or deployed agent components persistently alter later behavior within a fixed improvement process. **124 papers** (13.5% of L1–L5).

### Featured representative papers

| Paper | Representative mechanism |
| --- | --- |
| [OS-Copilot](https://arxiv.org/abs/2402.07456) | Accumulates skills from prior computer tasks to improve a generalist OS agent. |
| [Trace2Skill](https://arxiv.org/abs/2603.25158) | Distills trajectory-local lessons into transferable agent skills. |
| [APEX](https://arxiv.org/abs/2605.21240) | Uses autonomous policy exploration to improve deployed agent behavior. |
| [Metis](https://arxiv.org/abs/2606.24151) | Bridges textual and code memory for self-evolving agents. |
| [PRACTICE](https://arxiv.org/abs/2608.30760) | Converts interaction experience into expertise for embodied agents. |
| [ENPIRE](https://arxiv.org/abs/2606.19980) | Applies agentic self-improvement to robot policies in real-world deployment. |
| [HarnessDev](https://arxiv.org/abs/2609.01437) | Tests self-directed harness creation and evolution with frozen-executor hidden-task replay. |
| [GUARD](https://arxiv.org/abs/2611.23476v1) | Uses regret guidance to stabilize persistent self-improvement updates against degradation. |

**Full L4 catalog (124 papers):** [catalog/L4.md](./catalog/L4.md) · [Download CSV](./data/papers_l1_l5_918.csv)

<a id="5-l5---from-environmental-adaptation-to-meta-improvement"></a>

## 5. L5 - Recursive Meta-Improvement <sub><a href="#readme-top">↑ top</a></sub>

The system persistently revises and reuses a mechanism that governs subsequent improvement, including search, evaluation, or research-control policies. **67 papers** (7.3% of L1–L5).

<div align="center">
  <img src="./assets/rsi-l4-l5-meta-improvement.png" width="96%" alt="Comparison of L4 environmental adaptation and L5 recursive meta-improvement.">
  <br>
  <em><b>Figure 5.</b> From L4 adaptation to L5 recursive meta-improvement. L5 concerns accepted revisions to the process that produces future improvements, not merely adaptation within a fixed process.</em>
</div>

### Featured representative papers

| Paper | Representative mechanism |
| --- | --- |
| [Self-Taught Optimizer (STOP)](https://arxiv.org/abs/2310.02304) | Recursively improves the code-generation procedure that drives later search rounds. |
| [Gödel Agent](https://arxiv.org/abs/2410.04444) | Provides a self-referential agent framework that can revise its own improvement routines. |
| [Darwin Gödel Machine](https://arxiv.org/abs/2505.22954) | Evolves coding agents through evaluated code modifications and inherited successful descendants. |
| [HyperAgents](https://arxiv.org/abs/2603.19461v2) | Couples a task agent and a modifiable meta-agent so revised improvement code can transfer across domains. |
| [The Red Queen Gödel Machine](https://arxiv.org/abs/2606.26294) | Co-evolves agents and evaluators, making the improvement criterion part of the meta-level loop. |
| [MetaRSI](https://arxiv.org/abs/2609.06396v2) | Tests original vs. revised improvers on the same released system under matched next-round budgets. |
| [AIDE²](https://arxiv.org/abs/2609.26457) | Rewrites and selects research-agent harnesses using hidden evaluations across AI R&D tasks. |
| [Dream-RSI](https://arxiv.org/abs/2609.14858) | Replays past discovery trees to select revised exploration policies for later online search. |
| [SelfSearch](https://arxiv.org/abs/2609.37968v2) | Evolves trajectory-reading development tools across generations in reward-free search. |
| [SpecRSI](https://arxiv.org/abs/2610.16491v2) | Trains an improver on completed search trajectories under an externally prescribed training rule. |
| [AIRA2](https://arxiv.org/abs/2603.26499) | Targets AI-research-agent bottlenecks through asynchronous experimentation and hidden-consistent evaluation. |
| [MOSS](https://arxiv.org/abs/2605.22794) | Evolves autonomous agents by rewriting source-level system components. |

<a id="l5-controlled-comparisons"></a>

### Structural vs. effective recursion (selected matched-budget evidence)

At L5, we separate **structural recursion** (a revised improvement mechanism is retained and invoked in a later round) from **effective recursion** (the revised mechanism produces or selects stronger successors than the original procedure from the same starting point under matched budgets and independent evaluation).

| Study | Setting | Reported result |
| --- | --- | --- |
| [Chen et al.](https://arxiv.org/abs/2610.27610v1) | Audit of 114 papers (90 self-described RSI; 26 claiming improved procedures) | 4 of 26 compared original vs. revised procedures from identical starts under matched budgets (3 positive, 1 mixed). |
| [MetaRSI](https://arxiv.org/abs/2609.06396v2) | Original vs. revised improvers on the same released system under equal next-round budgets | Mean gain across 4 held-out benchmarks: **7.2** (revised) vs. **4.9** (original), with revision cost reported separately. |
| [HyperAgents](https://arxiv.org/abs/2603.19461v2) | Transferred meta-agent frozen for 50 iterations on Olympiad math grading; separate 200-iteration self-modifying run | Frozen 50-iteration transfer median test gain: **0.620 vs. 0.000**; 200-iteration run showed no significant final difference. |
| [ErrorBook-RSI](https://arxiv.org/abs/2612.16674v1) | Patch replay of original vs. revised HyperAgents improvers on 157 unseen IMO-GradingBench items | Revised improver averaged **50.3% vs. 42.2%** (*P* = 0.0003), while both remained below the parent's **51.8%**. |
| [AIDE²](https://arxiv.org/abs/2609.26457v1) ([Blog](https://www.weco.ai/blog/first-evidence-of-recursive-self-improvement)) | Original vs. evolved harness reused as outer improver from the same starting harness (3 × 50 steps/arm) | Mean final private selection scores: **0.782 vs. 0.780**. |
| [SelfSearch](https://arxiv.org/abs/2609.37968v2) | Trajectory-reading tool evolved across generations in the GPT-5.6 lineage | Used during development, with **0 calls** across 269 downstream evaluation tasks. |
| [SpecRSI](https://arxiv.org/abs/2610.16491v2) | Improver trained on completed searches under an external rule | Mean search gain rose from **5.7 to 6.9 percentage points** from the same starting agent. |
| [Waiting for Gödel](https://arxiv.org/abs/2612.06167v1) | Original vs. evolved editors modifying identical target agents (5 models, 3 benchmarks) | Evolved editors often used fewer tokens per edit without consistently producing better edits. |

**Full L5 catalog (67 papers):** [catalog/L5.md](./catalog/L5.md) · **B0 & Supporting (197 papers):** [catalog/supporting.md](./catalog/supporting.md) · [Download CSV](./data/papers_l1_l5_918.csv)

---

<a id="datasets"></a>

## Open Datasets (CSV) <sub><a href="#readme-top">↑ top</a></sub>

| File | Description | Size |
| --- | --- | ---: |
| [`data/papers_l1_l5_918.csv`](./data/papers_l1_l5_918.csv) | Complete L1–L5 method corpus through December 15, 2026 (ID, title, authors, date, autonomy level, target layer, selected flag, arXiv ID, URL). | 918 rows |
| [`data/papers_b0_and_supporting_197.csv`](./data/papers_b0_and_supporting_197.csv) | 16 B0 in-task reference works and 181 supporting studies (benchmarks, empirical audits, safety/governance, theory). | 197 rows |
| [`data/industry_landscape_70.csv`](./data/industry_landscape_70.csv) | 70 companies, research teams, and engineering projects mapped by archetype, sub-scenario, improvement target, AI-controlled scope, RSI relation, and source URLs. | 70 orgs (145 rows) |

<a id="contributing"></a>

## Contributing <sub><a href="#readme-top">↑ top</a></sub>

To add or revise an entry, keep its evidence auditable. Provide a stable identifier (arXiv, DOI, or primary documentation URL) and state the loop as **current state -> proposal/acquisition -> feedback/admission -> persistent update -> later-round effect**. If a paper changes several objects, place it under the highest-level mechanism actually demonstrated. Additions merged after the December 15, 2026 snapshot are listed under *Post-Snapshot Additions* in the corresponding level catalog so the 918-paper survey counts remain reproducible.

<a id="citation"></a>

## Citation <sub><a href="#readme-top">↑ top</a></sub>

If you find this repository, taxonomy, or dataset useful, please cite the companion survey:

```bibtex
@misc{liu2026rsi,
  title         = {Recursive Self-Improvement in AI},
  author        = {Ying Liu and Yumou Liu and Yi Duan and Zirui Tang and Haodong Chen and Jun Zhou and Zhuang Ma and Haoyu Wang and Bolin Lu and Bangrui Xu and Yukai Wu and Sidi Chen and Yuhan Zhou and Xiaoyou Yu and Shaokun Han and Xuzhou Zhu and Le Zhou and Wei Zhou and Jiachen Liu and Nuozhou Fang and Jiaxin Tian and Ruoyu Chen and Yuxuan Li and Kai Zuo and Kaiyan Zhang and Qianyu Yang and Zijie Wang and Jiantao Qiu and Conghui He and Guoliang Li and Bowen Zhou and Zhiyuan Liu and Zhoufutu Wen and Jihua Kang and Xuanhe Zhou and Fan Wu},
  year          = {2026},
  eprint        = {2609.11873},
  archivePrefix = {arXiv},
  primaryClass  = {cs.LG},
  url           = {https://arxiv.org/abs/2609.11873},
  note          = {Revised December 2026; earlier preprint titled ``The Last AI Built by Humans: Toward Genuine Recursive Self-Improvement''}
}
```

<a id="data-provenance-and-validation"></a>

## Data Provenance and Validation <sub><a href="#readme-top">↑ top</a></sub>

This repository reflects the December 15, 2026 unified literature and industrial inventory accompanying *Recursive Self-Improvement in AI*:

- **Literature counts:** **918** L1–L5 method papers (`L1: 351`, `L2: 289`, `L3: 87`, `L4: 124`, `L5: 67`), **16** B0 in-task reference works, and **181** supporting studies (`60` benchmarks/evaluation, `53` empirical evaluation, `31` safety/governance, `37` theory/foundations), totaling **1,115** cataloged papers. Each method paper is counted once at the autonomy level of its primary configuration.
- **Post-snapshot community additions:** Community PR additions outside the December 15, 2026 snapshot (such as PR #3 `EvoRepair`) are preserved separately under *Post-Snapshot Additions* in [`catalog/L1.md`](./catalog/L1.md).
- **Industrial inventory:** **70** organizations (**145** work rows) through mid-December 2026, corresponding to Supplementary Table 2 ([docs/industry-landscape.md](./docs/industry-landscape.md)); public disclosures are recorded separately from peer-reviewed papers.
- **HCI baseline:** **393** protocol-linked model-benchmark observations across ten domains from 2023 through September 2026.
- **License:** See [LICENSE](./LICENSE).
