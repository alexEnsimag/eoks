# Harness² — contrastive recursive harness optimization

## Why this is relevant

Google Research's [Harness²](https://github.com/google-research/harness2) (paper: [*Harness²: Recursive Agent Harnessing for an Open World*](https://arxiv.org/abs/2610.14224)) studies how an agent's operating harness can improve from task experience while keeping model weights fixed.

Its central problem is closely related to EOKS's learning thesis, but the contribution is more specific than another memory or reflection mechanism:

> When a task has no reliable ground-truth verifier, can we still make a useful, evidence-led harness change by comparing executions under controlled variations?

Harness² answers with a contrastive **Propose–Probe–Compose** loop, then connects task-local refinement to a persistent improvement harness. This note maps that method onto existing EOKS concepts and identifies what is genuinely additive.

## What Harness² does

A harness is the system around a model that enables it to act: prompts, guardrails, memory, tool guidance, subagents, skills, scripts and plugins. Harness² exposes these as editable components rather than changing model weights.

### Task-level recursion: Propose–Probe–Compose

1. **Reference:** Run the task with the current/base harness and retain the trajectory and deliverable. The reference establishes observed behavior, not correctness.
2. **Propose:** Generate two scoped candidate changes:
   - **Invariant/general:** a procedure or behavior intended to apply beyond the current domain (for example, planning or tool-use guidance).
   - **Domain-specific:** knowledge or constraints tailored to the current task domain.
3. **Probe:** Execute candidate harnesses against the *same task* with the same model and environment, then compare their trajectories and deliverables with the reference.
4. **Compose:** A composer examines behavioral differences and supporting execution evidence, then adopts, revises or rejects edits. It can retain the existing harness when evidence does not support a change.

The important point is not merely A/B testing prompts. The candidate changes are themselves generated, executed and compared; the composer uses differences in behavior as feedback even when a task-specific correctness oracle is unavailable.

The paper describes this as contrastive feedback without ground-truth feedback. That distinction must be preserved: a more coherent, efficient or apparently successful trajectory is not proof that its deliverable is correct.

### Harnessing-level recursion: continual improvement

After a refined harness is adopted, a reflection stage extracts the adopted harness and evidence-supported lessons into a persistent, per-domain improvement library. Later tasks in that domain can use earlier entries.

The implementation makes the ordering explicit: tasks within a domain run sequentially and read only earlier entries; different domains can run concurrently. Libraries are separated by benchmark, executor, recursion mode, budget and seed. This limits accidental mixing of results from materially different experimental configurations.

### Exploration strategies

Harness² offers two task-level recursion modes:

- **Parallel:** probe multiple general and domain-specific candidates, then create multiple independent compositions from the shared candidate/evidence pool. This explores broadly.
- **Sequential:** carry each refined harness and accumulated evidence into the next Propose–Probe–Compose step. This refines progressively.

The modes answer different questions and should not be treated as interchangeable. The published experiment guide also recommends matching benchmark, executor, subset, recursion budget, mode and seed between refinement, judging and reporting.

Sources: [repository README](https://github.com/google-research/harness2), [experiment guide](https://github.com/google-research/harness2/blob/main/docs/EXPERIMENTS.md), [paper](https://arxiv.org/abs/2610.14224).

## What is already present in EOKS

Most of the conceptual foundation is not new to EOKS:

| Harness² concept | Existing EOKS concept |
|---|---|
| Harness components as editable operating environment | Replaceable agent/harness/provider resources; integration at existing harness boundaries |
| Reference execution and candidate probes | Versioned Task → Context → Run → Evaluation → Outcome records |
| Execution traces and behavioral differences | Evidence and experience/trajectory records |
| Reflection after adoption | Memory lifecycle: observe → retain → reflect → synthesize |
| Persistent lessons | Learning Records, procedural memory and governed Skills |
| General vs domain-specific lessons | Scope, applicability, provenance and validity metadata |
| Benchmark comparison | Controlled experiments and end-to-end evaluation |
| Keeping model weights fixed | EOKS's provider-agnostic, harness-mediated improvement model |

The strongest overlap is explicit in [Memory](../../docs/memory.md): EOKS already distinguishes evidence, experience, knowledge and capability; defines Learning Records; and requires validation and controlled promotion. [Evaluation](../../docs/evaluation.md) already calls for versioned task/configuration/context/trace/outcome records and controlled interventions. [Research methodology](../../docs/methodology.md) already requires triangulation, reproducibility and workload-specific evidence.

Therefore Harness² does **not** justify adding a new memory store, learning plane, harness abstraction or orchestration primitive to EOKS.

## The incremental contribution

The useful addition is an operational experiment pattern that makes the existing EOKS learning lifecycle more concrete:

### 1. Use a matched reference execution as a behavioral baseline

For a given task, preserve the base harness, configuration, environment, execution trace and deliverable. Run candidate variants against the same task under matched conditions. This gives a comparison point even when no reference answer exists.

A matched comparison controls some sources of variation; it does not establish causal certainty if model sampling, tool state or external conditions differ. Record those differences rather than assuming the runs are equivalent.

### 2. Separate general procedure changes from domain knowledge changes

Generate and evaluate these as separate candidate classes. This helps identify whether an improvement comes from a broadly reusable procedure or a narrow domain-specific instruction. Promotion scope should follow the evidence, not the author's initial label.

### 3. Treat behavioral contrast as evidence, not as a correctness score

Useful differences can include:
- relevant evidence found or missed;
- tool choices, ordering and failed calls;
- repeated exploration or redundant work;
- plan changes and recovery behavior;
- verification performed or skipped;
- deliverable differences;
- latency, token and tool-call cost.

These observations can explain *how* a candidate changed behavior. Correctness, completeness and safety still require independent checks where possible: tests, static analysis, benchmark judges, human review or other domain-specific validators.

### 4. Make adoption and promotion separate decisions

A candidate harness may be useful for the current task without being safe to generalize. Keep the following states distinct:

```text
candidate change
  -> probed on current task
  -> locally adopted (optional)
  -> lesson extracted
  -> scoped / validated for reuse
  -> promoted to reusable procedure or knowledge
  -> monitored for regression / invalidated
```

A local adoption should not automatically become a global Skill, repository instruction or policy. Repeated evidence and counterexamples should affect scope and confidence; policy changes need stronger assurance than ordinary procedural suggestions.

### 5. Keep exploration budget explicit

Parallel and sequential refinement spend additional executions. Their value must be measured against the incremental task benefit, not just the quality of the final harness. A sensible EOKS experiment should report the cost of proposing, probing, composing and validating, as well as the downstream savings or quality change on later tasks.

## Limitations and interpretation of results

Harness² reports results across three professional benchmarks and four model–harness configurations, including gains for GLM-5 and Gemini 3.5 Flash. The reported maximum gains are benchmark-specific (WorkBuddy-Bench, JobBench and LAB); they should not be read as a general guarantee that recursive harness edits improve arbitrary agents or software-engineering tasks.

Important limitations for EOKS:

- **No oracle does not mean no evaluation.** Contrastive execution evidence can guide refinement, but independent outcome validation remains necessary.
- **The composer can rationalize noise.** A difference between stochastic runs may be incidental. Repeated probes, stable environments and held-out tasks are needed before generalizing.
- **Task-local gains may not transfer.** A change that helps one task can hurt another. Scope lessons narrowly until cross-task evidence supports broader applicability.
- **Harness changes can overfit.** Repeatedly probing the same task risks optimizing for that task's idiosyncrasies. Use later, unseen tasks for transfer evaluation.
- **Cost and coordination matter.** Candidate generation and execution can multiply model/tool usage. Report total cost and marginal gain per additional probe.
- **Benchmark integrity matters.** The repository warns that executor network access can expose public rubrics or grading criteria; evaluation environments should restrict access to answers and grading artifacts.

The published benchmark gains are useful evidence that the method can work in its tested settings, not independent validation of the mechanism for EOKS workloads.

## EOKS interpretation and recommendation

**Adopt the method as a research/experiment pattern, not as a new architectural subsystem.**

A small EOKS proving experiment could compare:

- **A — Baseline:** current harness/configuration.
- **B — Candidate:** one scoped general or domain-specific harness change, proposed from a recorded failure or opportunity.
- **C — Contrastive composition:** a composed change informed by matched execution differences from multiple candidate probes.

Use a fixed task set and model/environment where possible. Evaluate both the current task and later held-out tasks. Preserve task/configuration/harness versions, traces, candidate diffs, evidence, adoption decision, validation, outcomes and full probe cost.

Measure:
- task correctness/completeness and regressions;
- evidence coverage and verification behavior;
- repeated work, tool failures and recovery;
- latency, tokens, tool calls and total cost;
- transfer to held-out tasks;
- false promotions and later invalidations.

Start with a small, low-risk workflow and human-reviewed promotion. Do not let a self-reported reflection or a better-looking trace automatically rewrite canonical knowledge, Skills or policy.

### Bottom line

Harness² contributes a concrete **contrastive optimization loop** to EOKS's already-defined governed learning lifecycle: propose scoped harness changes, probe them under matched conditions, compose only evidence-supported edits, and test whether lessons transfer to later tasks.

The architecture already has the right places for the resulting evidence and learning records. The next question is empirical: whether this pattern improves EOKS-relevant workflows enough to justify its extra execution cost.
