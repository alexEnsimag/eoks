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

### DejaVuBench (Fan et al., 2026)

[Paper](https://arxiv.org/abs/2612.10884)

This December 2026 preprint studies ultra-long-horizon task streams across six suites, including software engineering, data science, financial/API workflows and operational ticketing. It evaluates continual transfer across streams of 6–35 million new tokens, with policy changes and irrelevant interruptions, as well as self-improvement through repeated attempts. It compares in-context learning and external memory across nine frontier and open-weight models.

The abstract reports that external memory can reduce exploration cost without consistently improving task success; retained lessons can produce substantial run-to-run variation; and memory-based self-improvement depends on model capability and the detail/frequency of verifier feedback.

**What to take from it:** long-horizon evaluation needs multiple seeds, interruptions, policy changes and explicit verification signals. Retention quality and reliability across runs matter, not only average performance.

**Limitations:** this is a recent preprint; its abstract-level findings should be treated as preliminary until the task suites, methods and full results are examined and independently replicated.

### SWE-Bench-CL (Joshi, Chowdhury and Uysal, 2025)

[Paper](https://arxiv.org/abs/2507.00014) · [Code](https://github.com/thomasjoshi/agents-never-forget)

SWE-Bench-CL reorganizes SWE-bench issues into chronological task sequences to study retention, transfer and forgetting in coding agents. It proposes metrics including average accuracy, forgetting, forward/backward transfer and tool-use efficiency, and a memory-enabled versus memory-disabled evaluation protocol.

**What to take from it:** software engineering has a natural sequential structure—repository evolution, recurring conventions, related fixes and changing dependencies—that static one-task-at-a-time benchmarks miss.

**Limitations:** treat this as an earlier benchmark proposal and framework, not as equivalent in maturity or evidence strength to a widely replicated benchmark. Chronological ordering and repository/task construction can introduce confounds; validate the exact task snapshots and evaluation harness before relying on reported comparisons.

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
- Compare: (a) stateless baseline, (b) ordinary session/context history, (c) retrieved memory, and (d) a small set of human-reviewed, evidence-backed procedures.
- Evaluate on later tasks from the same repository, related held-out tasks, and a repository switch.
- Include at least one deliberate change that makes previously valid knowledge stale.
- Repeat runs with multiple seeds where practical; preserve trajectories, memory writes, retrievals, verification evidence and outcomes.
- Report task success, regression/review quality, exploration/tool use, tokens, wall time and cost separately.

The first experiment should answer whether governed, validated procedures outperform both no memory and naive history/retrieval. Only then should EOKS consider more complex learning mechanisms.

## Decision

**Research / experiment, not architecture promotion.** The current EOKS model already represents experience, knowledge, skills/procedures, context, policy, execution evidence and evaluation. The current gap is an explicit, falsifiable definition of learning gain and a workload-specific experiment that measures retention, transfer, adaptation, reliability and cost separately.

Do not conclude that persistent memory is useless, that weight updates are always superior, or that ARC results transfer directly to coding agents. The defensible conclusion is narrower: persistence alone is not evidence of learning, and memory mechanisms need to earn their place through controlled outcome and transfer measurements.
