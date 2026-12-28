# Industrial Landscape (70 Organizations)

[Back to README](../README.md) | [Download CSV](../data/industry_landscape_70.csv)

Catalogue of 70 companies, research teams, and engineering projects through mid-December 2026, corresponding to Supplementary Table 2 of *Recursive Self-Improvement in AI*. Entries are grouped by organization archetype and mapped to B0–L5 using publicly disclosed documentation.

Public blogs, system cards, repositories, and product docs are recorded as operational disclosures rather than independently replicated benchmarks. Qualifiers such as `L2 adj.`, `L1 enabler`, `L4 cand.`, and `L5 target` separate demonstrated loops from enabling tooling or stated research goals.

## A. Frontier foundation-model & general-agent labs (19)

Broad model/platform labs; RSI appears as one capability frontier rather than the sole company thesis.

| Organization | Product / Work | Sub-scenario | Target / Artifact | AI-Controlled Scope | RSI Relation | Source |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **OpenAI** | GPT-6.3 Astra / Jagged Frontier | research acceleration | research code; experiments; evals | write code, run experiments and evaluate candidates | L1–L2 | [1](https://deploymentsafety.openai.com/gpt-6-3-astra/capabilities-on-tracked-categories) [2](https://openai.com/index/research-acceleration-jagged-frontier/) |
|  | GPT-Red | self-play robustness | red-team policy; adversarial data | attack; defend; train; evaluate | L2 | [Link](https://openai.com/index/unlocking-self-improvement-gpt-red/) |
|  | Self-improving tax agents | production adaptation | agent code; prompts; eval set | mine failures; patch; evaluate | L4 cand. | [Link](https://openai.com/index/building-self-improving-tax-agents-with-codex/) |
|  | Harness Engineering | agent-first software R&D | repo; CI; agent instructions | code; test; PR; repair | L1–L2 adj. | [Link](https://openai.com/index/harness-engineering/) |
|  | Symphony | agent orchestration | task state; repo; workflows | schedule; execute; hand off | L1 adj. | [Link](https://github.com/openai/symphony) |
|  | AgentKit / prompt optimizer / RFT | agent optimization stack | prompts; graders; weights | optimize; grade; fine-tune | L1–L2 | [Link](https://openai.com/index/introducing-agentkit/) |
|  | Deep Research | autonomous research | task-local evidence | search; browse; synthesize | B0 | [Link](https://openai.com/index/introducing-deep-research/) |
| **Anthropic** | Claude Fable 5.2 / Dec 2026 Risk Update | internal AI R&D | code changes and experiments | write code and iterate under human oversight | L1–L2 | [1](https://www.anthropic.com/claude-fable-and-mythos-5-2) [2](https://www.anthropic.com/dec-2026-aird-risk-update) |
|  | When AI builds itself | RSI roadmap | AI-development process | code; experiments; future successor design | L5 target | [Link](https://www.anthropic.com/institute/recursive-self-improvement) |
|  | Automated Weak-to-Strong Researcher | automated alignment research | hypotheses; code; experiment logs | propose; train; evaluate; share | L2 | [Link](https://alignment.anthropic.com/2026/automated-w2s-researcher/) |
|  | Tool optimization with Claude | tool self-optimization | tool specs; implementations | analyze traces; rewrite; evaluate | L2 | [Link](https://www.anthropic.com/engineering/writing-tools-for-agents) |
|  | Harness design for long-running apps | autonomous software R&D | harness; evaluator; app code | plan; generate; evaluate; iterate | L2 adj. | [Link](https://www.anthropic.com/engineering/harness-design-long-running-apps) |
|  | Effective long-running agent harnesses | cross-context persistence | progress files; git state | initialize; code; hand off | L1 adj. | [Link](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) |
|  | Agent Skills | persistent skill substrate | skills; scripts; resources | discover; load; reuse | L1 enabler | [Link](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) |
|  | Multi-agent Research | autonomous research | task-local findings | plan; spawn; search; synthesize | B0 | [Link](https://www.anthropic.com/engineering/multi-agent-research-system) |
|  | Managed Agents | long-horizon agent infrastructure | stable interface; harness | run; resume; supervise | L1 enabler | [Link](https://www.anthropic.com/engineering/managed-agents) |
|  | Parallel Claude compiler project | autonomous software engineering | shared codebase; tests | decompose; code; test; coordinate | B0–L1 adj. | [Link](https://www.anthropic.com/engineering/building-c-compiler) |
| **Google DeepMind** | Gemini 4 Argon Safety and Security Report | internal R&D automation | production code and pull requests | write code under human guidance | L1 | [Link](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf) |
|  | AlphaEvolve | task-specific program search | algorithms; kernels; system code | generate; mutate; evaluate; select | B0 | [Link](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) |
|  | AI Co-Scientist (Google Research) | scientific hypothesis search | hypotheses; research proposals | generate; debate; rank; refine | L2 adj. | [Link](https://research.google/blog/accelerating-scientific-breakthroughs-with-an-ai-co-scientist/) |
|  | AlphaChip | AI-for-hardware co-design | chip layouts; design policy | place; score; learn; transfer | L2 adj. | [Link](https://deepmind.google/blog/how-alphachip-transformed-computer-chip-design/) |
|  | SIMA 2 | embodied experience acquisition | embodied policy; practice tasks | skill assessment; targeted task setting; RL | L3 | [Link](https://arxiv.org/abs/2512.04797) |
| **NVIDIA** | Eureka | reward / policy design | reward code; robot policies | reward synthesis; simulation; policy training | L2 | [Link](https://arxiv.org/abs/2310.12931) |
|  | ASPIRE | embodied skill discovery & repair | transferable robot skills; failure fixes | failure diagnosis; repair synthesis; validation | L2 | [Link](https://research.nvidia.com/labs/gear/aspire/) |
| **Microsoft** | Agent Lightning | agent reinforcement learning | policy weights; experience traces | collect; credit; train; evaluate | L2 | [Link](https://www.microsoft.com/en-us/research/project/agent-lightning/) |
|  | Agent Lightning v1.0 | harnessed agentic RL | harness traces; policy weights | interact; retokenize; train; benchmark | L2 | [Link](https://www.microsoft.com/en-us/research/publication/agent-lightning-v1-0-towards-harnessed-agentic-rl/) |
|  | SkillOpt | skill optimization | skill files; instructions | edit; evaluate; optimize | L2 | [Link](https://www.microsoft.com/en-us/research/blog/skillopt-agent-skills-as-trainable-parameters/) |
|  | ReVeal | self-verifying code agents | code; tests; verifier policy | generate; verify; revise; scale | L2 | [Link](https://www.microsoft.com/en-us/research/publication/reveal-self-evolving-code-agents-via-reliable-self-verification/) |
|  | Universal Verifier / auto-research | agent verification R&D | rubrics; verifier; eval pipeline | design; test; compare; refine | L2 adj. | [Link](https://www.microsoft.com/en-us/research/articles/the-art-of-building-verifiers-for-computer-use-agents/) |
| **Meta** | Self-Taught Evaluator | evaluator self-training | judge model; synthetic preferences | generate; judge; train; iterate | L2 | [Link](https://ai.meta.com/blog/fair-news-segment-anything-2-1-meta-spirit-lm-layer-skip-salsa-lingua/) |
|  | HyperAgents | meta-agent self-modification | task agent; meta agent; program | self-edit; reuse meta-agent | L5 | [Link](https://arxiv.org/abs/2603.19461) |
| **Alibaba / Qwen** | Qwen-Agent | long-context data & agent synthesis | synthetic long-context data; weights | agent rollout; data filtering; post-training | L1–L2 | [Link](https://qwenlm.github.io/blog/qwen-agent-2405/) |
|  | AgentWorld | agent training / synthetic environments | training data; environments; post-training | simulation; data synthesis; tool use; RL | L1–L2 | [Link](https://qwen.ai/blog?id=qwen-agentworld) |
|  | Qwen-Scope | mechanistic feature dev tools | sparse features; debugging tools | feature extraction; behavior attribution; steering | L1–L2 enabler | [Link](https://arxiv.org/abs/2605.11887) |
| **DeepSeek** | R1 | reasoning self-bootstrapping | reasoning policy weights; traces | verifiable math/code RL; trace distillation | L1–L2 | [Link](https://github.com/deepseek-ai/DeepSeek-R1) |
|  | Math-V2 | self-verifiable theorem proving | proof generator; learned proof verifier | self-verification; scaled verifier labeling; RL | L2–L3 | [Link](https://github.com/deepseek-ai/DeepSeek-Math-V2) |
| **Tencent AI Lab** | R-Zero | self-play reasoning | tasks; pseudo-labels; policy weights | challenge generation; solve; vote; RL | L2–L3 | [Link](https://arxiv.org/abs/2508.05004) |
| **Tencent Hunyuan** | Hyra 1.0 | experience-driven AI R&D search | solution code; experience bank; eval criteria | context recombination; sandbox runs; evaluator revision | L2; L5 cand. | [Link](https://hy.tencent.com/research/hyra) |
|  | Hyra 2.0 | long-horizon scientific campaigns | scientific models (HyInv, HyPDE); proof archives | hierarchical campaign planning; proving; archive curation | L2–L3 cand. | [Link](https://hy.tencent.com/research/hyra2) |
| **ByteDance Seed** | Seed-Thinking | model / agent post-training | data; reward; policy weights | data filtering; reward verification; RL | L1–L2 | [Link](https://github.com/ByteDance-Seed) |
|  | Seed1.5-VL | multimodal reasoning & agent RL | multimodal trajectories; reward; weights | vision-language RL; GUI/agent rollouts | L1–L2 | [Link](https://arxiv.org/abs/2505.07062) |
| **MiniMax** | M2 | agentic coding & tool model | model weights; coding/tool policy | multi-step tool execution; RL post-training | L1–L2 | [Link](https://www.minimax.io/news/minimax-m2) |
|  | MaxHermes | persistent cloud agents | memory; skills; agent policy | tool use; long-run execution; skill reuse | L1–L2 |  |
|  | MaxClaw | autonomous cloud workspace agent | workspace state; skills; workflows | cloud task execution; skill invocation; handoff | L1–L2 | [Link](https://agent.minimaxi.com/activity/max-claw) |
| **Moonshot AI** | Kimi K3 | frontier MoE & agentic post-training | MoE weights; long-context tool policy | long-horizon tool RL; context management | L1–L2 adj. | [Link](https://www.moonshot.cn/) |
|  | Agent Swarm | long-horizon agents | agent orchestration; tool policy | planning; tool use; swarm coordination | L1–L2 adj. | [Link](https://www.moonshot.cn/) |
| **Zhipu AI / Z.AI** | AutoGLM | computer-use agent training | GUI/phone action policy; trajectories | GUI perception; planning; action execution | L2 | [Link](https://autoglm.z.ai/blog/) |
|  | AgentRL | multi-turn agentic RL framework | policy weights; virtual-phone environments | asynchronous rollouts; credit assignment; RL | L2 | [Link](https://arxiv.org/abs/2510.04206) |
| **ModelBest** | ForgeTrain | autonomous pre-training engineering | training framework code; kernels; knowledge base | architecture-constrained synthesis; cross-stack tuning | L2; L3 cand. | [Link](https://github.com/OpenBMB/ForgeTrain) |
|  | ForgeStencil | scientific kernel optimization | stencil kernels; optimization experience | kernel generation; correctness/perf checks; repair | L2 | [Link](https://github.com/OpenBMB/ForgeStencil) |
| **Deep Cogito** | Cogito v2 | reasoning post-training | reasoning policy; weights | hybrid thinking-mode tuning; trace distillation | L1–L2 | [Link](https://www.deepcogito.com/research/cogito-v2-preview) |
|  | IDA | iterated distillation & amplification | amplified search traces; policy weights | search; distill; iterative alignment | L2 | [Link](https://www.deepcogito.com/research/cogito-v2-1) |
| **Poolside** | Model Factory | automated model R&D | synthetic data; RL; architecture | eval; code-exec RL; ablations; data mix | L1–L2 | [Link](https://poolside.ai/research) |
| **Thinking Machines Lab** | Tinker (Search-R1) | multi-hop question answering | model weights; search policy | RL with search and answer feedback | L1 | [Link](https://tinker-docs.thinkingmachines.ai/cookbook/recipes/search-tool/) |
|  | Inkling | open-weights customizable model | multimodal & agentic MoE weights | controllable thinking effort; agentic RL; fine-tuning | L1–L2 enabler | [Link](https://thinkingmachines.ai/news/introducing-inkling/) |
| **Nous Research** | Hermes Agent | persistent agents | agent runtime; tool gateway; trajectories | multi-turn tool orchestration; persistent execution | L1–L2 | [Link](https://github.com/NousResearch/hermes-agent) |
|  | Hermes Skills & Memory | procedural skill & memory substrate | skill documents; episodic/user memory | skill authoring; memory curation; retrieval | L1–L2 | [Link](https://hermes-agent.nousresearch.com/docs) |

## B. RSI-native / AI4AI companies (14)

Self-improvement, AI-for-AI, self-evolution, or recursive improvement is central to the company/research thesis.

| Organization | Product / Work | Sub-scenario | Target / Artifact | AI-Controlled Scope | RSI Relation | Source |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Ricursive Intelligence** | AI-chip co-design | AI systems / chips | EDA designs; compute stack | design search; verify; iterate | L2; L5 vision | [Link](https://www.ricursive.com/) |
| **Recursive** | Automated AI Research | model-training research | training recipes; kernels; code | ideas; experiments; branch merge | L2 | [Link](https://recursive.com/updates/first-steps-toward-automated-ai-research) |
| **Imbue** | Catalyst | autonomous training-recipe search | nanochat recipes; research memory; code | population search; experiments; interpretation | L2–L3 | [Link](https://github.com/imbue-ai/catalyst) |
|  | Darwinian Evolver | evolutionary code & agent optimizer | candidate programs; prompts; archive | LLM mutation; independent verification; selection | L2 | [Link](https://imbue.com/blog/2026-02-27-darwinian-evolver) |
| **Weco AI** | AIDE² | research harness search | research-agent harness | revise harness; reuse in outer-loop test | L5 (test) | [Link](https://arxiv.org/abs/2609.26457) |
| **Sakana AI** | Darwin G\"odel Machine | self-editing agents / AI research | agent source; research pipeline | self-modify; benchmark; archive; experiments | L5 cand. | [Link](https://arxiv.org/abs/2505.22954) |
|  | AI Scientist | automated scientific discovery | hypotheses; experiment code; papers | idea generation; tree search; execution; review | L2 adj. | [Link](https://github.com/SakanaAI/AI-Scientist) |
|  | MASS | multi-agent self-supervision | multi-agent teams; shared model weights | workflow search; updated model reused as optimizer and evaluator | L2; L5 | [Link](https://arxiv.org/abs/2610.12176) |
| **Agent-Native Research Lab** | ARA | verifiable cross-generation research | executable specs; exploration graphs; RTL designs | guided exploration; EDA verification; trace inheritance | L2–L3 | [Link](https://arxiv.org/abs/2604.24658) |
|  | rit protocol | deterministic claim verification | log-anchored claims; formal proofs | log re-extraction; Lean 4 checks; admission gating | L2–L5 enabler | [Link](https://www.aracommons.com/validating-ai) |
| **Theseus Labs** | Env-Rethink (Env-Model Co-Evolution) | environment–model co-evolution | file environments; event logs; verifier | env curation; 27B file verification; evolution | L3–L4 cand. | [Link](https://arxiv.org/abs/2609.29773) |
|  | MemTrace | state-consistent coding memory | memory trace & repo state graphs | state-bound trace sealing; validated recall | L3–L4 enabler | [Link](https://arxiv.org/abs/2610.04838) |
|  | SelfImprove-Bench | RSI generalization evaluation | G0–G4 eval ladder; trace analyzer | transfer evaluation; refinement attribution | L2–L5 enabler | [Link](https://arxiv.org/abs/2611.02797) |
| **Evolvent AI** | Org self-evolving agents | software-agent evolution | org skills; memory; agent workflows | tasks; feedback; refactor; skill updates | L2–L3 | [Link](https://evolvent.co/zh/blog/org-self-evolving-agents) |
|  | RSIBench | multi-round RSI benchmark | longitudinal eval tasks; trajectories | multi-round agent evaluation; scoring | L2–L3 enabler | [Link](https://evolvent.co/zh/blog/RSIBench-Data) |
|  | Terrarium | multi-round agent environments | interactive sandboxes; environment state | environment synthesis; multi-round rollouts | L3 enabler | [Link](https://evolvent.co/en/blog/terrarium) |
| **MetaCircle** | ComfyResearch | observable ML research workbench | executable training graphs; run logs | workflow composition; run inspection; scoring | L1–L2 enabler |  |
|  | OPHIS | AI4AI / autoresearch | training workflows; research hypotheses | experiment design; coding; hypothesis generation; scoring | L2; L5 vision | [Link](https://meta-circle.com/blog/ophis-a-new-paradigm-for-autoresearch) |
| **Frontis.AI** | Frontis Horizon (ME–WE–MA) | enterprise agent teams | specialist skills; workflows | task orchestration; specialist execution | L2 cand. | [Link](https://www.frontis.ai/horizon.html) |
|  | OpenRSI | ML-engineering program evolution | evolved ML programs; cross-task priors | async parallel search; experience distillation; eval | L2–L3 | [Link](https://github.com/FrontisAI/OpenRSI) |
|  | Frontis-MA1 | AI4AI operator foundation model | 35B operator weights; program candidates | draft/improve/debug/crossover search; post-training | L2–L3 | [Link](https://arxiv.org/abs/2607.28568) |
| **EvoMap** | Evolver | shared code evolution | genes / capsules; code assets | generate; test; publish; reuse; adapt | L2–L3 | [Link](https://github.com/EvoMap/evolver) |
|  | GEP | gene evolution protocol | packaged skill capsules; lineage metadata | capsule validation; versioning; cross-agent exchange | L1–L2 enabler | [Link](https://evomap.ai/wiki/16-gep-protocol) |
|  | GeneBench | code-evolution benchmark | evolution benchmark tasks; metrics | lineage replay; reuse & adaptation scoring | L2 enabler | [Link](https://evomap.ai/wiki/36-gene-bench-report) |
| **Endless Frontier** | BigBang-v1 | AI-research data generation | synthetic programs; training data; critic | generate; execute; critique; meta-critique | L2–L3 | [Link](https://github.com/endless-frontier/BigBang-v1) |
| **Mirendil** | Self-accelerating AI | AI R&D automation | training and inference infrastructure | automated research workflows | L2 vision | [Link](https://mirendil.com/news/scaling-self-accelerating-ai-with-google/) |
|  | Mirendil-Base | agent-assisted pretraining | training code; infrastructure | coding; experiment execution; diagnosis | L1 | [Link](https://mirendil.com/news/pretraining-at-scale-without-a-pretraining-team/) |
| **Adaption Labs** | AutoScientist | AI-research automation | training recipes; datasets; code | research plan; experiments; selection | L2 | [Link](https://docs.adaptionlabs.ai/autoscientist/overview/) |
|  | Forge | data preparation for model adaptation | structured training data | document extraction and transformation | L1–L2 | [Link](https://adaptionlabs.ai/blog/forge) |

## C. Autonomous R&D & scientific-discovery companies (13)

Primary product is automated research/discovery; RSI relevance comes from automating experiment and knowledge-production loops.

| Organization | Product / Work | Sub-scenario | Target / Artifact | AI-Controlled Scope | RSI Relation | Source |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Periodic Labs** | Autonomous laboratory | AI for science | hypotheses; experiment data; models | experiment design; lab run; learning | L3 cand. | [Link](https://periodic.com/) |
| **FutureHouse** | BixBench | AI-scientist evaluation | research tasks; benchmark frontier | bioinformatics workflows; open-ended eval | B0–L2 adj. | [Link](https://github.com/Future-House/BixBench) |
| **Edison Scientific** | Kosmos | autonomous science | hypotheses; code; scientific artifacts | literature; experiments; synthesis | L2–L3 | [Link](https://arxiv.org/abs/2511.02824) |
| **Axiom Math** | Putnam 2025 | competition formal theorem proving | proofs; verifier traces | conjecture; proof search; formal verification | L2 | [Link](https://github.com/AxiomMath/putnam2025) |
|  | IMO 2026 | olympiad formal proof synthesis | Lean proof scripts; lemma libraries | lemma decomposition; proof search; verification | L2 | [Link](https://github.com/AxiomMath/IMO2026) |
| **Harmonic** | Aristotle | theorem proving | formal proofs | translate; prove; verify | L1–L2 | [Link](https://harmonic.fun/pdf/Aristotle_IMO_Level_Automated_Theorem_Proving.pdf) |
| **Core Automation** | AI systems-research stack | automated systems research | systems code; research hypotheses | design; code; benchmark; iterate | L2 cand. | [Link](https://www.coreauto.com/blog) |
| **Discovery Loop** | Autonomous discovery loop | automated experimentation | protocols; findings | hypothesis; experiment; analysis; next step | L3 cand. | [Link](https://www.discoveryloop.com/) |
| **Lila Sciences** | Autonomous Science platform | scientific discovery | hypotheses; experiments; post-training data | design; lab execution; real-time learning | L3 cand. | [Link](https://www.lila.ai/) |
| **Karpathy / autoresearch** | autoresearch | narrow automated research | training code; configs | edit; train; measure; keep | L2 | [Link](https://github.com/karpathy/autoresearch) |
| **Prime Intellect** | Autonomous research | autonomous research evaluation | ML research tasks; experiment harnesses | hypothesis testing; GPU runs; metric evaluation | L2 | [Link](https://www.primeintellect.ai/blog/measuring-autonomous-research) |
|  | Speedrun Frontier | model R&D | NanoGPT training recipe; scratchpad | large-scale GPU search; branch pruning; commit | L2 | [Link](https://github.com/PrimeIntellect-ai/experiments-autonomous-speedrunning) |
| **Analemma** | FARS | autonomous research | proposals; code; logs; papers | topic; experiment; analysis; writing | L2–L3 | [Link](https://fars-live.analemma.ai/blog/introducing-fars/) |
| **Novix** | AutoAgent | self-developing agent framework | agent workflows; tools; subagents | natural-language agent synthesis; tool creation; edit | L2 | [Link](https://github.com/HKUDS/AutoAgent) |
|  | OpenHarness | modular agent harness substrate | research workflow; eval harness | harness orchestration; skill loading; trace logging | L1–L2 enabler | [Link](https://github.com/HKUDS/OpenHarness) |
|  | AI-Researcher | AI research agent | ideas; code implementations; reports | idea; tool use; experiments; reporting | L2 | [Link](https://github.com/HKUDS/AI-Researcher) |
| **UniPat** | UniScientist | autonomous scientific research | hypotheses; experiment code; traces | experiments; coding; multi-agent eval | L2 | [Link](https://www.unipat.ai/blog/UniScientist) |
|  | UniSwarm | multi-agent research orchestration | swarm workflows; role assignments | task decomposition; parallel execution; synthesis | L1–L2 | [Link](https://www.unipat.ai/blog/UniSwarm) |
|  | UniMath | mathematical reasoning & proving | math solutions; verification traces | problem solving; step verification; critique | L1–L2 | [Link](https://www.unipat.ai/blog/UniMath) |

## D. Agent optimization, evaluation & learning infrastructure (14)

Infrastructure for feedback, skills, RL, evaluation, simulators, training data, or production-agent improvement.

| Organization | Product / Work | Sub-scenario | Target / Artifact | AI-Controlled Scope | RSI Relation | Source |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Warp** | Skill optimization loop | coding-agent skills | skills; instructions; examples | feedback mining; skill rewrite; eval | L2 | [Link](https://www.warp.dev/blog/self-improvement-loop-for-skills) |
| **Factory** | Signals | production trace & failure mining | session logs; failure clusters; eval targets | session mining; root-cause clustering; ticket synthesis | L3–L4 enabler | [Link](https://factory.com/news/factory-signals) |
|  | Software Factory | production coding agents | agent behavior; product code | autonomous coding; regression testing; patch PRs | L4 | [Link](https://factory.ai/news/software-factory) |
| **LangChain** | LangSmith self-improving evaluators | evaluator alignment | judge prompts; evaluator model | feedback ingest; judge update; eval | L1–L2 | [Link](https://docs.langchain.com/langsmith/improve-judge-evaluator-feedback) |
| **Replit** | Agent 3 | software engineering | application code; tests | build; test; repair; long runs | L1–L2 | [Link](https://replit.com/blog/introducing-agent-3-our-most-autonomous-agent-yet) |
| **MorphMind** | Caliper | agent calibration / org memory | agent skills; shared experience | measure; route; reuse experience | L1–L2 adj. | [Link](https://morphmind.ai/products/caliper) |
| **DatologyAI** | BeyondWeb | data optimization | training corpus; synthetic data | web rephrasing; synthetic pretraining curation | L1–L2 | [Link](https://www.datologyai.com/blog/beyondweb) |
|  | DatBench | multimodal data-curation evaluation | VLM evaluation tasks; subset selection | discriminative benchmark filtering; curation scoring | L1–L2 enabler | [Link](https://www.datologyai.com/blog/datbench-discriminative-faithful-and-efficient-vision-language-model-evaluations) |
| **Ineffable Intelligence** | RL infrastructure | RL / experience infrastructure | training environments; trajectories | rollouts; reward; distributed RL | L1–L3 enabler | [Link](https://www.ineffable.ai/) |
| **Goodfire** | Ember | mechanistic interpretability platform | SAE features; internal representations | feature discovery; activation auditing; steering | L1–L2 enabler | [Link](https://www.goodfire.com/blog/announcing-our-50m-series-a) |
|  | RLFR | interpretability-driven training | feature activations; reward signals | internal feature scoring; reward shaping; RL | L1–L2 | [Link](https://www.goodfire.com/research/rlfr) |
| **Patronus AI** | Generative Simulators | evaluation / simulation | simulators; eval suites | adaptive scenario generation; environment grading | L2–L3 enabler | [Link](https://www.patronus.ai/blog/introducing-generative-simulators) |
|  | Percival (retired) | agentic trace debugger & copilot | execution traces; prompt / harness patches | failure attribution; root-cause diagnosis; prompt fix | L2 |  |
| **Braintrust** | Loop | production feedback / eval | prompts; evals; datasets | trace ingest; scoring; prompt optimization | L2 | [Link](https://www.braintrust.dev/docs/loop) |
|  | Autoevals | automated evaluation & judge suite | scoring rubrics; CI eval datasets | automated LLM-judge grading; regression checks | L1 enabler | [Link](https://www.braintrust.dev/docs/autoevals) |
| **Lark** | Enterprise KG & GSB Eval | enterprise data & eval flywheel | enterprise knowledge graph; eval standards | graph extraction; GSB judging; error attribution | L1–L2 enabler | [Link](https://www.larksuite.com/) |
| **Xiaohongshu** | Intent-Memory Agent (IMA) | dual-timescale recommendation RSI | 3-layer user memory; post-trained weights | online memory update/decay; hard-case post-training | L2; L4 cand. | [Link](https://www.xiaohongshu.com/) |
| **Humanlaya** | Delivery-Driven QA System | data-quality assurance RSI | QA rules; prompts; exemplars; skills | inner-loop package repair; outer-loop rule proposal & eval | L2; L4 cand. | [Link](https://humanlaya.com/) |
| **Mechanize** | RL environments | experience / eval infrastructure | RL tasks; graders; environments | task design; grading; training signal | L3 enabler | [Link](https://www.mechanize.work/) |
|  | GBA Eval | long-horizon interactive benchmark | stateful game environment; trace metrics | long-horizon planning evaluation; state tracking | B0–L1 enabler | [Link](https://www.mechanize.work/) |

## E. Embodied, world-model & continual-adaptation companies (6)

Persistent adaptation is tied to world models, robotics, environments, or test-time/continual learning.

| Organization | Product / Work | Sub-scenario | Target / Artifact | AI-Controlled Scope | RSI Relation | Source |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **AI2 Robotics** | FiS-VLA | embodied policy learning | fast-in-slow VLA policy weights | dual-frequency reasoning & control; RL/SFT | L2–L3 adj. | [Link](https://arxiv.org/abs/2506.01953) |
|  | Video2Act | video-to-action embodied learning | video demonstrations; action policies | action extraction from video; policy training | L2–L3 adj. | [Link](https://ai2robotics.com/about/) |
| **X Square Robot** | WALL | embodied VLA & world model | VLA policy; generative world simulator | multimodal pretraining; simulated rollouts; control | L2 | [Link](https://x2robot.com/research) |
|  | HOST | one-shot video skill acquisition | manipulation skill library; control policy | single-video skill extraction; continual retention | L1–L2 | [Link](https://x2robot.com/pages/host) |
| **Galaxea AI** | G0 / G0.5 | dual-system VLA foundation model | VLA policy weights; cross-embodiment data | pretraining; post-training; real-robot execution | L2 adj. | [Link](https://arxiv.org/abs/2509.00576) |
|  | GForge | VLA R&D platform | teleoperation data; eval & training stack | data curation; model training; fleet deployment | L1–L2 enabler | [Link](https://galaxea-ai.com/cn/platform) |
| **TARS Robotics** | AWE | embodied foundation model | multimodal VLA policy; world representation | perception; embodied planning; manipulation control | L2–L3 adj. | [Link](https://capital.lenovo.com/news/detail/id/1092/s/1.html) |
|  | TacForeSight | tactile world models | tactile world model; manipulation policy | visuotactile future prediction; contact control | L2–L3 adj. | [Link](https://tacforesight.github.io/ProjectPage/) |
| **Synapx Dynamics** | SYNWorld | embodied foundation & world model | world model; VLA policy; post-training | world simulation; data synthesis; policy training | L2–L3 | [Link](https://www.synapxdynamics.ai/news/25) |
|  | OctoMind | dexterous manipulation policy | bionic-hand control policy; skill traces | dexterous planning; closed-loop execution; eval | L2–L3 adj. | [Link](https://www.synapxdynamics.ai/news/46) |
|  | OctoSense | multimodal embodied data system | visuotactile & motion trajectories | multimodal sensing; demonstration capture; filtering | L1–L2 enabler | [Link](https://www.synapxdynamics.ai/news/46) |
| **MirrOS** | Code as Worlds | executable physical world modeling | executable world code; physical parameters | agentic code discovery; physics simulation; eval | L2 | [Link](https://mirros-lab.github.io/code-as-world/) |
|  | Spatial-TTT | streaming spatial test-time training | fast weights; non-linear spatial memory | online self-supervised fast-weight updates | L1–L2 | [Link](https://arxiv.org/abs/2603.12255) |

## F. Persistent-memory & personal-AI companies (4)

Cross-task memory, identity, or reusable skills are the main substrate of adaptation.

| Organization | Product / Work | Sub-scenario | Target / Artifact | AI-Controlled Scope | RSI Relation | Source |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Engram** | Knowledge Cartridges | persistent enterprise memory | knowledge modules; memory | extract; store; retrieve; adapt | L1–L2 adj. | [Link](https://engram.com/blog/legal-agents-with-memory) |
| **Lemon AI / Hexdo** | LemonAI Evolving | local persistent agents | workspace; memory; experience library | web / files / code; persistence; reuse | L1–L2 | [Link](https://github.com/hexdocom/lemonai) |
| **EverMind** | EverOS | local-first agent memory runtime | Markdown/vector memory; skill records | memory indexing; scoped recall; skill persistence | L1–L2 enabler | [Link](https://github.com/EverMind-AI/EverOS) |
|  | Raven | self-evolving multi-agent harness | modular harness; subagents; skills | harness evolution (Raven Evolver); experiments; eval | L2–L3 | [Link](https://github.com/EverMind-AI/Raven) |
|  | EverMemOS | self-organizing memory OS | structured episodic & profile memory | memory self-organization; user profiling; recall | L1–L2 | [Link](https://arxiv.org/abs/2601.02163) |
| **Mindverse** | Second Me | personal AI identity & memory model | identity model; memory; LoRA | hierarchical memory training; local LoRA adaptation | L1–L2 | [Link](https://github.com/Mindverse/Second-Me) |
|  | Me.bot | personal memory / adaptation | multimodal life-log memory; user graph | experience ingestion; memory organization; recall | L1–L2 adj. | [Link](https://www.mindverse.com/about-us.html) |
