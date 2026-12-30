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

This December 2026 preprint studies six ultra-long-horizon suites spanning data science, financial/API workflows, operational ticketing, algorithmic optimization and software engineering. It evaluates continual transfer across streams of 6–35 million new tokens, with policy changes and irrelevant interruptions, as well as self-improvement through repeated attempts. It compares in-context learning and external memory across nine frontier and open-weight models.

The full paper reports that external memory can reduce repeated exploration without consistently improving task success. Memory writes vary across seeds, and task-specific or incorrect lessons can be retrieved as if they were reusable procedures. Early errors can propagate across later tasks, while mid-stream policy changes test whether stale knowledge is revised. In one reported model/benchmark configuration, pass-rate standard deviation reaches 41 percentage points for a file-store memory arm, versus 1.1 points for its control; this is an example of configuration-specific variance, not a general effect size.

**What to take from it:** evaluate memory hygiene and outcome reliability, not just retrieval or average efficiency. Preserve multi-seed results, inspect memory writes and reads, test invalidation after policy changes, and distinguish validated rules from task-specific observations. A cheaper trajectory that consistently follows a wrong lesson is not learning.

**Limitations:** this is a recent preprint, and the large variance figures are specific to reported task/model/configuration settings rather than a universal estimate. Its controlled task suites cannot capture all the complexity of production engineering workflows.

### SWE-Bench-CL (Joshi, Chowdhury and Uysal, 2025)

[Paper](https://arxiv.org/abs/2507.00014) · [Code](https://github.com/thomasjoshi/agents-never-forget)

SWE-Bench-CL reorganizes SWE-bench issues into chronological task sequences to study retention, transfer and forgetting in coding agents. It proposes metrics including average accuracy, forgetting, forward/backward transfer and tool-use efficiency, and a memory-enabled versus memory-disabled evaluation protocol.

**What to take from it:** software engineering has a natural sequential structure—repository evolution, recurring conventions, related fixes and changing dependencies—that static one-task-at-a-time benchmarks miss.

**Limitations:** treat this as an earlier benchmark proposal and framework, not as equivalent in maturity or evidence strength to a widely replicated benchmark. Chronological ordering and repository/task construction can introduce confounds; validate the exact task snapshots and evaluation harness before relying on reported comparisons.

## Selected follow-up literature

The papers below are selected because they add a useful evaluation design or a concrete mechanism comparison. This is a focused reading list, not an attempt to catalogue the continual-learning field.

### Evaluation design

- **[AgentCL (2026)](https://arxiv.org/abs/2606.02461)** contrasts arbitrary task streams with compositional streams where earlier sub-solutions or evidence are deliberately reusable by later tasks. Its Plasticity Gain, Stability Gain and Generalization Gain metrics separate immediate benefit, durable reuse and held-out transfer. **EOKS use:** design task streams with explicit reuse relationships and unrelated controls.
- **[SkillLearnBench (2026)](https://arxiv.org/abs/2604.20087) · [code](https://github.com/cxcscmu/SkillLearnBench)** evaluates 20 verified skill-dependent tasks across 15 subdomains (100 instances) at three levels: skill quality, execution trajectory and task outcome. It finds that gains are task/model-dependent; external feedback helps iterative improvement, while self-feedback alone can drift. **EOKS use:** inspect candidate quality and actual procedure use, not just final success.
- **[ContinualSkillBench (2026)](https://arxiv.org/abs/2608.03874)** contains five domains with 100 interconnected subtasks each. Sequential context and feedback perform comparably to explicit skill maintenance on average, while explicit skills help selectively on reusable-procedure and precise-output tasks. **EOKS use:** keep ordinary history/context as a serious baseline; show that governed abstraction adds value beyond exposure.
- **[ServeLearnBench (2026)](https://arxiv.org/abs/2610.07792) · [code and results](https://github.com/Infini-AI-Lab/ServeLearnBench)** tests agents learning hidden rules from serving feedback as policies change. Its nine scenarios span 53 environment windows, 4,508 serving tasks and 3,210 held-out tests. It measures acquisition, revision and non-monotonic changes, including regressions on behavior whose rules did not change. **EOKS use:** test invalidation, adaptation cost and collateral regressions—not merely whether a new rule is learned.

### Learning mechanisms

- **[Trace2Skill (2026)](https://arxiv.org/abs/2603.25158)** analyzes a pool of successful and failed trajectories in parallel, then hierarchically consolidates local lessons into reusable skills. Its experiments cover spreadsheet, VisionQA and math tasks, including transfer across model scales. **EOKS use:** the strongest mechanism-level comparison for batch/multi-trajectory induction versus EOKS's existing cross-session pattern mining; test it without assuming its reported gains transfer to coding.
- **[ArcMemo (2025)](https://arxiv.org/abs/2509.04439) · [code](https://github.com/matt-seb-ho/arc_memo)** stores concept-level abstractions distilled from ARC solution traces rather than instance-specific answers. It reports a 7.5% relative gain over its no-memory baseline in its tested ARC setup. Continual-ARC discusses it as prior ARC memory work. **EOKS use:** a representation/retrieval comparator only; ARC results do not establish software-engineering transfer.

### Adjacent approaches (not current EOKS design recommendations)

- **[Self-Direction (2026)](https://arxiv.org/abs/2610.31846)** converts failures into individually routable LoRA repair adapters while keeping the base model frozen. This is parametric adaptation and belongs in a separate open-weight-model experiment, not the current external-knowledge lifecycle.
- **[Continual Harness (2026)](https://arxiv.org/abs/2605.09998) · [project](https://continual-harness.github.io/)** adapts prompts, subagents, skills and memory online in embodied environments. It is a useful comparison for harness-level self-modification and evidence auditing, not a reason to duplicate EOKS's existing governance/control concepts.
- Earlier experience-based foundations include [Reflexion](https://arxiv.org/abs/2303.11366), [ExpeL](https://arxiv.org/abs/2308.10144) and [CLIN](https://arxiv.org/abs/2310.10134). They provide historical context, but do not replace controlled evaluation on current coding-agent workloads.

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
