# Continual learning: from agent memory to capability improvement

## Why this belongs in EOKS

Recent continual-learning benchmarks make a distinction that is easy to lose in agent-memory discussions:

- **Persistence / recall:** information survives between tasks and can be retrieved.
- **Task-specific retention (memorization):** experience with a particular task helps when a new instance of that task returns.
- **Transfer / generalization:** experience improves performance on related but previously unseen tasks.
- **Adaptation:** the system revises previously useful knowledge when the environment, codebase or policy changes.
- **Operational efficiency:** prior experience reduces exploration, tool use, latency or cost, whether or not task success improves.

These are separate outcomes. A memory system can improve recall or reduce exploration without improving task success. A reusable procedure can help recurring tasks without transferring to new ones. A system can also appear to learn while merely exploiting a stronger base model, leakage, or an easier task sequence.

The useful question for EOKS is therefore not "does it have memory?" but:

> Does accumulated, governed experience cause a measurable improvement over the same system without that experience, on the task distribution where the improvement is claimed?

This note records benchmark evidence and its implications. It does not propose a new EOKS primitive or prescribe model-weight training.

## Benchmark landscape

### Continual-ARC (Lenton, Arif and Mahmood, 2026)

[Paper](https://arxiv.org/abs/2611.14505) · [Benchmark and leaderboard](https://continual-arc.unify.ai/) · [Code and trajectories](https://github.com/unifyai/continual-arc)

Continual-ARC turns ARC-AGI tasks into a stream: tasks recur after gaps with fresh inputs while new tasks arrive. Demonstrations and incorrect answers consume a shared feedback budget. After the stream, the learner is frozen and evaluated on fresh instances of previously encountered tasks (memorization) and tasks it never encountered (generalization). The reset baseline is the same learner with its retained state removed, evaluated on the same instances.

The study compares frozen-weight harnesses, persistence variants, prompting/program-library baselines and weight updates trained through teacher imitation. Its central result is that out-of-the-box persistence in the tested harnesses generally did not produce measurable learning; explicit expert guidance could make task-specific program libraries useful, but this did not establish transfer to unseen tasks. Weight-based training showed gains on both seen and held-out tasks in the reported setup.

**What to take from it:** separate seen-task retention from held-out transfer; compare a system with its own reset; include simple cache/program-library baselines; and inspect the actual trajectories and retained artifacts rather than trusting a memory feature's description.

**Limitations:** ARC is an abstract puzzle domain, not software engineering. The paper itself cautions that it tests a limited set of models and one domain. Its benchmark score is feedback-budget efficiency, not engineering quality. The weight-training result also includes learning to use the harness, so it should not be interpreted as pure abstract reasoning improvement. Compute is logged separately rather than folded into the learning score.

### Continual Learning Bench / CL-Bench (Asawa et al., 2026)

[Paper](https://arxiv.org/abs/2606.05661)

CL-Bench is more directly relevant to EOKS. It spans six expert-validated domains, including software engineering, and designs task sequences around latent structure that an agent can discover through experience. Its software-engineering Codebase Adaptation task sequences 19 real-world bug-fix issues across two repositories. The agent can learn repository layout, relevant test locations and test commands, then transfer general debugging strategies while repository-specific knowledge should be reset at a repository switch.

The benchmark introduces a **gain** comparison: stateful and stateless versions of the same system are evaluated on the same instances, isolating the contribution of accumulated experience from the model's underlying capability. It also includes concept drift, where a migration invalidates some earlier knowledge.

The paper reports that agents often fail to reuse knowledge across instances; dedicated memory systems did not automatically solve this, and naive in-context learning outperformed some dedicated memory approaches in the tested configurations.

**What to take from it:** evaluate both within-repository learning and cross-repository transfer; include stale-knowledge invalidation and concept drift; measure gain against a same-system stateless baseline rather than absolute task score alone.

**Limitations:** the software-engineering task is a small curated sequence (19 issues across two repositories), and its reward emphasizes step efficiency. It is useful evidence and a task-design template, not a definitive ranking of memory architectures or a production SWE benchmark.

The benchmark now has a public Task Suite 1.0 leaderboard reporting six task sequences, 301 task instances and 12 evaluated systems. Its live results include in-context baselines, Claude Code and dedicated memory configurations; the page reports reward, gain and cost separately. This makes it useful as a continuing empirical reference, but leaderboard positions are snapshots tied to a particular suite, model set and implementation rather than general rankings of memory architectures. [Live benchmark and leaderboard](https://snorkel.ai/leaderboard/continual-learning-bench/).

### VibeMemBench (Fan et al., 2026)

[Paper](https://arxiv.org/abs/2609.23570)

VibeMemBench evaluates persistent memory on executable repository-coding outcomes rather than recall. It contains 111 coding targets from 90 SWE-rebench V2 repositories and 3,634 historical trajectories. Targets cover bug fixes, feature requests, interface changes and configuration work; executable tests determine whether a task is resolved.

Its key design separates the **value of available experience** from the **ability of a memory system to discover and deliver it**. Each target is retained only when injected historical experience improves its executable outcome in a reference setting. That verified experience is then frozen and transferred to five held-out solvers. Direct injection improves task resolution by 1.1–4.5 percentage points on four of the five solvers and reduces agent steps on all five. However, when four existing memory systems must construct and retrieve experience from the same histories, 11 of 12 solver/system pairings fail to beat the matched memory-off baseline.

**What to take from it:** add an oracle/verified-experience condition to repository-engineering experiments. It estimates the attainable value of useful prior experience independently of the system that mines, represents, stores and retrieves it. Comparing this condition with the actual EOKS learning path can localize the bottleneck: unavailable or low-value history, extraction, representation, retrieval, or application.

**Limitations:** the targets are deliberately selected because injected experience helped in a reference setting. This makes the benchmark useful for testing whether systems can exploit known-useful experience, but it does not estimate how often arbitrary repository history contains useful lessons. The reported gains are modest and solver-dependent; the benchmark does not establish that any one memory architecture generalizes broadly.

### DejaVuBench (Fan et al., 2026)

[Paper](https://arxiv.org/abs/2612.10884)

This December 2026 preprint studies ultra-long-horizon task streams across six suites, including software engineering, data science, financial/API workflows and operational ticketing. It evaluates continual transfer across streams of 6–35 million new tokens, with policy changes and irrelevant interruptions, as well as self-improvement through repeated attempts. It compares in-context learning and external memory across nine frontier and open-weight models.

The full paper reports that external memory can reduce repeated exploration without consistently improving task success. Memory writes vary across seeds, and task-specific or incorrect lessons can be retrieved as if they were reusable procedures. Early errors can propagate across later tasks, while mid-stream policy changes and unrelated interruptions test whether stale or out-of-scope knowledge is revised. In some reported settings, pass-rate standard deviations reach 41 percentage points with memory, compared with at most five without it. The authors also find that increasing the memory-extractor model's capability does not clearly remove this variability.

**What to take from it:** evaluate memory hygiene and outcome reliability, not just retrieval or average efficiency. Preserve multi-seed results, inspect memory writes and reads, test invalidation after policy changes, and distinguish validated rules from task-specific observations. A cheaper trajectory that consistently follows a wrong lesson is not learning.

**Limitations:** this is a recent preprint, and the large variance figures are specific to reported task/model/configuration settings rather than a universal estimate. Its controlled task suites cannot capture all the complexity of production engineering workflows.

### SWE-Bench-CL (Joshi, Chowdhury and Uysal, 2025)

[Paper](https://arxiv.org/abs/2507.00014) · [Code](https://github.com/thomasjoshi/agents-never-forget)

SWE-Bench-CL reorganizes SWE-bench issues into chronological task sequences to study retention, transfer and forgetting in coding agents. It proposes metrics including average accuracy, forgetting, forward/backward transfer and tool-use efficiency, and a memory-enabled versus memory-disabled evaluation protocol.

**What to take from it:** software engineering has a natural sequential structure—repository evolution, recurring conventions, related fixes and changing dependencies—that static one-task-at-a-time benchmarks miss.

**Limitations:** treat this as an earlier benchmark proposal and framework, not as equivalent in maturity or evidence strength to a widely replicated benchmark. Chronological ordering and repository/task construction can introduce confounds; validate the exact task snapshots and evaluation harness before relying on reported comparisons.

## Citation-driven follow-up: benchmarks and learning mechanisms

This section follows the references outward from Continual-ARC through the most relevant continual-agent benchmarks and skill-learning papers. Not every paper below is a direct citation in Continual-ARC itself: some are found through the related-work sections of AgentCL, SkillLearnBench and ServeLearnBench. The distinction matters; this is a citation-network expansion, not a claim that all works belong to Continual-ARC's bibliography.

### The strongest benchmark connections

#### ArcMemo (Ho et al., 2025)

[Paper](https://arxiv.org/abs/2509.04439) · [Code](https://github.com/matt-seb-ho/arc_memo)

ArcMemo stores reusable concept-level abstractions rather than instance-specific query/answer memories, and retrieves relevant concepts for new ARC problems. It reports gains over a no-memory baseline in its tested ARC setup, while requiring feedback to distinguish productive traces from incorrect ones. Continual-ARC explicitly discusses ArcMemo as prior ARC memory work, noting that it uses a fixed pass rather than the recurring fresh-instance stream introduced by Continual-ARC.

**EOKS relevance:** a useful representation-level comparator for abstraction granularity and retrieval. It reinforces that candidate concepts need correctness evidence; it does not establish long-horizon maintenance, drift handling or software-engineering transfer.

#### AgentCL (Shu et al., 2026)

[Paper](https://arxiv.org/abs/2606.02461)

AgentCL's key contribution is **controlled task relationships**. It contrasts arbitrary task streams with compositional streams in which earlier sub-solutions, evidence or workflows are deliberately reusable by later tasks. It measures plasticity gain, stability gain and generalization gain separately, and finds that naive streams can hide differences between memory systems while compositional streams expose them. It also reports interference and degradation in held-out or weakly related settings.

**EOKS relevance:** this is a stronger recipe for constructing our task stream than simply selecting a chronological sequence of repository issues. Tasks should have explicit, defensible reuse relationships, plus unrelated controls. This is an evaluation-design refinement, not a new EOKS concept.

#### SkillLearnBench (Zhong et al., 2026)

[Paper](https://arxiv.org/abs/2604.20087) · [Code](https://github.com/cxcscmu/SkillLearnBench)

SkillLearnBench has 20 verified, skill-dependent tasks across 15 subdomains, multiple parameterized instances, and deterministic verifiers. It evaluates three distinct stages: the generated skill specification, whether execution follows the intended procedure, and the final task outcome. Generated skills improve over no-skill baselines but remain far below human-authored reference skills; benefits depend on whether tasks have clear reusable workflows. Iterative improvement is more reliable with external feedback, while self-feedback alone can drift.

**EOKS relevance:** our experiment should not only score task success. It should inspect whether a promoted procedure is actually selected and followed, and whether it is correct and useful. This is already compatible with EOKS's candidate → validation → promotion model; the paper sharpens what to measure at each stage.

#### ContinualSkillBench (Guan et al., 2026)

[Paper](https://arxiv.org/abs/2608.03874)

This benchmark sequences 100 interconnected subtasks in each of five domains. Sequential execution often improves performance, but explicit skill maintenance performs similarly to retaining context and feedback on average. Explicit skills help selectively on reusable procedures and precise-output tasks; weaker models tend to accumulate larger, more fragmented skill collections.

**EOKS relevance:** it is not enough to show that sequential tasks improve. The experiment needs an in-context/history baseline and must show that EOKS's abstraction and governance add value beyond simply having seen prior tasks.

#### ServeLearnBench (Zheng et al., 2026)

[Paper](https://arxiv.org/abs/2610.07792) · [Code](https://github.com/Infini-AI-Lab/ServeLearnBench)

ServeLearnBench tests agents that must infer hidden rules from serving interactions, then revise them as the environment changes. It evaluates five harnesses across six models and 53 environment windows. The authors report a large gap between being able to follow a disclosed rule and learning that rule from experience; continual adaptation can be expensive, can damage already-correct behavior, and is often limited by insufficient exploration.

**EOKS relevance:** this is the strongest evidence in this set for treating freshness, invalidation and exploration as first-class experimental conditions. Measure not only whether a procedure helps after a change, but how quickly the agent detects the change, how much exploration it spends, and whether unaffected behavior regresses.

### The strongest learning-mechanism connections

#### Trace2Skill (Ni et al., 2026)

[Paper](https://arxiv.org/abs/2603.25158)

Trace2Skill analyzes a broad pool of success and failure trajectories in parallel, proposes trajectory-level lessons, and hierarchically consolidates them into portable skills. Its central contrast is with sequentially editing a skill after each new trace, which can fragment knowledge and make results depend on update order. The authors report transfer across model scales and out-of-distribution tasks in their tested domains.

**EOKS relevance:** this is the most interesting mechanism to study for EOKS's existing session-learning pipeline. EOKS already proposes comparing patterns across sessions; Trace2Skill suggests a concrete alternative to test: batch-level, multi-trajectory induction with parallel success/failure analysis, followed by consolidated candidate generation. Do not adopt it on paper claims alone; test whether it improves on EOKS's current extraction path, and whether its output remains auditable and scoped.

#### Self-Direction (Kansal et al., 2026)

[Paper](https://arxiv.org/abs/2610.31846) · [Project](https://self-direction.github.io/)

Self-Direction turns a failed execution into a small LoRA adapter containing a behavioral repair, keeps the base weights frozen, and routes relevant adapters to future tasks. It reports improvements over retries, in-context reflection and a Skills.md baseline on its open-weight Qwen-based agents, including transfer to some unseen tasks.

**EOKS relevance:** this is a distinct *parametric* learning path, not a replacement for EOKS's governed external knowledge. It is relevant only where EOKS can control open-weight model training and adapter lifecycle. It does not justify adding adapter management to the current architecture. It does, however, make the model-boundary distinction concrete: external procedures change the context/policy presented to a model; adapters change its learned behavior.

#### Continual Harness / Prime Agent (Karten et al., 2026)

[Paper](https://arxiv.org/abs/2605.09998) · [Prime Agent implementation](https://github.com/PrimeIntellect-ai/prime-agent)

Continual Harness lets an agent refine prompts, sub-agents, skills and memory online from its own trajectories, including within a continuing episode. Prime Agent packages a related approach with a persistent RLM environment and small evidence-backed refinements to supplemental harness state, with snapshots for rollback.

**EOKS relevance:** these are useful implementation and comparison targets for harness-level adaptation, but their self-editing loop overlaps with EOKS's existing control-plane and governed-change concerns. The important question is not whether EOKS should copy the harness, but whether its own validation, approval, rollback and scope controls can demonstrate better outcomes than direct self-adoption.

### Older foundations surfaced by the citation trail

- **Reflexion** ([paper](https://arxiv.org/abs/2303.11366)), **ExpeL** ([paper](https://arxiv.org/abs/2308.10144)) and **CLIN** ([paper](https://arxiv.org/abs/2310.10134)) are foundational context/experience-based approaches: retain reflections or abstractions from attempts and use them to guide later behavior. They are useful historical baselines, not evidence that current coding-agent memory systems learn reliably.
- **LifelongAgentBench** ([paper](https://arxiv.org/abs/2505.11942)), **Evo-Memory** ([paper](https://arxiv.org/abs/2511.20857)) and **StreamBench** (2024) are earlier streaming/continual-agent benchmarks. AgentCL's critique is useful: a sequential stream alone does not prove that tasks have meaningful reusable relationships.
- **SkillRL** ([paper](https://arxiv.org/abs/2602.08234)) and **ProcMEM** ([paper](https://arxiv.org/abs/2602.01869)) explore turning trajectories into reusable procedures, with explicit skill evolution or verification mechanisms. They are mechanism candidates to compare, not architecture templates to import wholesale.

### Updated synthesis for EOKS

The literature now points to four distinct failure locations in an experience-to-improvement pipeline:

1. **Experience value:** does the history contain a lesson that would actually help? VibeMemBench's verified/oracle experience condition isolates this.
2. **Induction:** can the system extract a reusable abstraction rather than a task-specific anecdote? Trace2Skill and SkillLearnBench make this a measurable stage.
3. **Selection and application:** does the right procedure reach the agent, and does the agent follow it? SkillLearnBench's trajectory-level evaluation and Continual-ARC's inspection of actual stores/retrievals are relevant.
4. **Stability under change:** does the system retain useful knowledge while detecting stale or harmful lessons? AgentCL, ServeLearnBench and DejaVuBench make this an explicit test.

These are diagnostic stages for the existing EOKS lifecycle, not four new resources or subsystems.

### Experiment implications

Refine the proposed EOKS experiment as follows:

- Build a **compositional task stream**: each later task should have a documented relationship to earlier tasks (reusable sub-solution, tool workflow, repository convention, or debugging procedure). Include unrelated tasks as negative controls.
- Keep the existing stateless, history/context, EOKS-learning and human-reviewed-procedure comparisons. Add the verified/oracle-experience condition where feasible.
- Evaluate at three points: **candidate quality** (is the extracted procedure supported, scoped and non-contradictory?), **application** (was it retrieved and followed correctly?), and **outcome** (did tests, review quality, success, retries and cost improve?).
- Include a controlled change that invalidates one previously useful procedure, plus unaffected tasks to measure collateral regressions.
- Compare EOKS's current cross-session pattern-mining approach with a batch/parallel multi-trajectory consolidation variant only if the experiment can hold the underlying evidence and task stream constant.
- Keep adapter/weight updates out of the first experiment. They require a separate open-weight model track and different operational costs.

**Disposition:** research is sufficient to refine the experiment, but not to add architecture. The highest-value next step remains a controlled repository-engineering experiment. Trace2Skill is the most promising mechanism-level comparison; AgentCL and SkillLearnBench are the most useful evaluation-design references; ServeLearnBench is the strongest source for drift and adaptation-cost conditions.

## Synthesis: what counts as evidence of learning?

A useful evaluation should report these dimensions separately:

| Dimension | Question | Example signal |
|---|---|---|
| Recall / retrieval | Was relevant prior information found? | retrieval precision, coverage, stale retrieval |
| Retention | Does experience help when a task pattern returns? | same-task fresh-instance gain vs reset |
| Transfer | Does experience help on related unseen tasks? | held-out task gain vs reset |
| Adaptation | Can the system revise knowledge after change? | recovery after migration, policy change or contradictory evidence |
| Reliability | Is the gain repeatable? | multi-seed distribution, variance, regression rate |
| Efficiency | Does it use fewer resources? | exploration steps, tool calls, tokens, wall time, cost |
| Outcome quality | Did the engineering result improve? | tests, hidden tests, review acceptance, regressions |

Do not collapse these into one "learning score" without a justified workload-specific weighting. In particular:

- A reduction in exploration steps is useful, but it is not automatically an improvement in correctness.
- Better retrieval is a mechanism-level result, not proof of transfer.
- Repeating a stored procedure is retention, not necessarily generalization.
- A new task that is merely a renamed copy of a known task is not a strong transfer test.
- A result that only appears on one seed may be a lucky trajectory or unstable memory selection.
- A memory update that survives a codebase or policy change can be harmful; invalidation and forgetting are part of learning.

## Implications for EOKS

EOKS already has the relevant conceptual path in [Learning from development sessions](../session-learning.md):

```text
trace -> episode -> pattern -> procedure -> policy -> context
   ^                                               |
   |                                               v
   +------------- execution / outcome <------------+
```

The benchmarks sharpen the missing evaluation contract; they do not justify another memory store, skill subsystem, or ontology primitive.

1. **Keep representations distinct.** Preserve raw traces and episodes as provenance; treat extracted patterns as candidates; treat procedures and policies as governed resources with scope, evidence and freshness.
2. **Separate candidate promotion from proven improvement.** A candidate may be useful enough to test, but it should not be described as a learned capability until a controlled comparison demonstrates a benefit.
3. **Use same-system controls.** Compare stateful and reset/stateless runs with the same model, tools, instructions, budgets and task instances. Also compare against a simple, strong baseline such as explicit example caching or a hand-written procedure.
4. **Test transfer and drift.** Include both repeated task families and held-out related tasks. Change repository, dependency, schema or policy conditions to test whether the agent transfers the right abstractions and invalidates the wrong specifics.
5. **Preserve resource accounting.** Report task success and regression alongside exploration, tool calls, tokens, wall time and compute. A lower-cost failure is not a successful learning outcome.
6. **Repeat stochastic runs.** Report distributions and uncertainty, not a single successful trajectory.
7. **Respect model boundaries.** With hosted models whose weights EOKS cannot update, evaluate learning in external state, context, procedures and control policies. Do not claim model-level learning. Weight updates and distillation are a separate optional path for models where they are available.

## Proposed EOKS experiment

Start with a narrow, reproducible repository-engineering stream rather than adopting ARC as EOKS's benchmark.

- Select a repository with a sequence of related issues or maintenance tasks and immutable task snapshots.
- Establish a stateless baseline using a fixed model, harness, tools, instructions and verification budget.
- Compare: (a) stateless baseline, (b) ordinary session/context history, (c) the EOKS candidate extraction / validation / retrieval path, and (d) a small set of human-reviewed, evidence-backed procedures.
- Where feasible, add an **oracle / verified-experience condition**: inject a prior trace, patch or procedure already shown to help that target. Treat this as a diagnostic upper bound, not a deployable baseline. It separates the potential value of available experience from the ability of EOKS to discover and deliver it.
- Evaluate on later tasks from the same repository, related held-out tasks, and a repository switch.
- Include at least one deliberate change that makes previously valid knowledge stale.
- Repeat runs with multiple seeds where practical; preserve trajectories, memory writes, retrievals, verification evidence and outcomes.
- Report task success, regression/review quality, exploration/tool use, tokens, wall time and cost separately.

The first experiment should answer whether governed, validated procedures outperform both no memory and naive history/retrieval. Only then should EOKS consider more complex learning mechanisms.

## Decision

**Research / experiment, not architecture promotion.** The current EOKS model already represents experience, knowledge, skills/procedures, context, policy, execution evidence and evaluation. The current gap is an explicit, falsifiable definition of learning gain and a workload-specific experiment that measures retention, transfer, adaptation, reliability and cost separately.

Do not conclude that persistent memory is useless, that weight updates are always superior, or that ARC results transfer directly to coding agents. The defensible conclusion is narrower: persistence alone is not evidence of learning, and memory mechanisms need to earn their place through controlled outcome and transfer measurements.
