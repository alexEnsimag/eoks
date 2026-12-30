# Learning from development sessions

## The session as a learning unit

A coding-agent session contains more than a transcript. It can expose a trajectory through a software-engineering task:

```text
intent
  -> plan
  -> repository discovery
  -> evidence gathering
  -> tool calls
  -> hypotheses
  -> implementation attempts
  -> failures / corrections
  -> tests and verification
  -> review
  -> final outcome
```

This trajectory is potentially more useful for learning than the final answer alone.

## What to capture

A practical session trace can combine several evidence sources:

### Agent interaction

- user goal;
- agent plan and decisions;
- prompts and responses where useful;
- tool calls and results;
- files inspected or changed;
- commands executed;
- tests and verification performed.

### Development artifacts

- commits;
- pull requests;
- review comments;
- CI results;
- issue changes;
- runtime or observability signals where available.

### Corrections

Human corrections are especially valuable because they expose a mismatch between the current behavior and desired behavior:

- user rejected an approach;
- reviewer requested a change;
- test exposed a wrong assumption;
- implementation was reverted;
- an unnecessary step was identified.

### Outcome

The trace should connect behavior to an outcome when possible:

- task completed or not;
- tests passed or failed;
- review accepted or required changes;
- number of retries/corrections;
- time or tool cost;
- regressions discovered later.

The exact schema should remain experimental. EOKS should first establish which signals are predictive before committing to a heavyweight event model.

## Pattern mining

A reflection process can analyze individual sessions and then compare patterns across sessions.

A useful pipeline is:

```text
session traces
     |
     v
normalize events
     |
     v
extract episodes
     |
     v
cluster similar tasks / trajectories
     |
     v
identify recurring procedures
     |
     v
compare outcomes
     |
     v
candidate behavioral knowledge
```

The analyzer should look for patterns such as:

- repeated investigation sequences;
- common successful tool combinations;
- recurring dead ends;
- steps that reliably prevent later failures;
- situations where human intervention is repeatedly required;
- workflows that differ by task class;
- unnecessary work that appears repeatedly.

## Example

Suppose several database migration sessions show:

```text
inspect schema
  -> inspect indexes
  -> estimate affected rows
  -> run targeted query
  -> change migration
  -> test on representative data
```

and sessions that skipped the query-estimation step repeatedly caused performance problems.

A reflection agent might produce:

```text
Candidate procedure
-------------------
For large database migrations, inspect the expected affected-row volume
and relevant indexes before finalizing the migration.

Observed in: 8 sessions
Successful: 7
Exceptions: 1
Evidence: migration commits + CI + review comments
Confidence: candidate
```

The candidate can then be tested against historical sessions or future tasks before becoming a trusted workflow rule.

## Anti-pattern: cloning the transcript

Simply embedding all previous conversations is not behavioral learning.

It has several problems:

- retrieval may surface irrelevant history;
- repeated behavior does not imply good behavior;
- contradictions accumulate;
- context cost grows;
- the system cannot distinguish causes from incidental actions.

The goal is to transform traces into **small, evidence-backed abstractions** while retaining the original episodes as provenance.

## Anti-pattern: learning every correction as policy

Human feedback is valuable but not every correction should become a global rule.

For example:

```text
"Don't use approach X here"
```

may mean:

- X is always bad;
- X is bad for this project;
- X is bad for this task;
- X was correct but too expensive;
- X was correct but violated a temporary constraint.

The learning system must preserve scope and conditions rather than generalizing blindly.

## Evaluation loop

Behavioral learning needs its own evaluation layer.

A learned procedure should be evaluated on tasks with similar characteristics, ideally with a baseline that does not use the procedure:

```text
historical tasks
      |
      +---- baseline execution
      |
      +---- learned-procedure execution
      |
      v
compare outcomes
```

Useful measures may include:

- task success;
- regression rate;
- correction count;
- time to completion;
- tool/token cost;
- review acceptance;
- quality of tests;
- unnecessary exploration.

This prevents EOKS from confusing **more agent activity** with **better engineering**.

## Human control

A continuous-learning system should make learned behavior inspectable.

For every promoted procedure, a developer should be able to answer:

- What is the procedure?
- Why does the system believe it works?
- Which sessions support it?
- Which outcomes support it?
- What are its scope and prerequisites?
- What evidence contradicts it?
- When was it last validated?
- How can it be corrected or removed?

This is consistent with EOKS's broader preference for provenance and controlled promotion over opaque adaptation.

## Minimal viable experiment

The first experiment does not require a sophisticated memory database.

Start with:

```text
session JSON/JSONL
        |
        v
reflection script / agent
        |
        v
candidate-pattern Markdown/JSON
        |
        v
human review
        |
        v
small skill/policy set
```

Then replay historical tasks to test whether the learned procedures help.

This provides a falsifiable experiment before building a generalized behavioral-memory service.

## Relationship to EOKS resources

Session learning introduces a useful resource flow:

```text
Trace -> Episode -> Pattern -> Procedure -> Policy -> Context
```

Each stage has different trust and lifecycle semantics. A raw trace should not have the same retrieval weight as a validated procedure, and a project policy should not be silently replaced by an inferred pattern.

This is another example of why EOKS is better modeled as a control plane than as a single memory store.


## Learning claims: retention is not generalization

The continual-learning literature makes it important to distinguish several claims that are often compressed into "the agent learned":

- **Recall:** relevant information persisted and was retrieved.
- **Retention:** experience helps on a fresh instance of a previously encountered task family.
- **Transfer / generalization:** experience helps on a related task the agent has not encountered.
- **Adaptation:** the agent revises or invalidates prior knowledge when the repository, dependencies, environment or policy changes.
- **Efficiency:** prior experience reduces exploration or resource use.
- **Outcome improvement:** correctness, reliability or engineering quality improves.

These claims require different tests. A successful retrieval demonstrates recall, not retention. Reusing a procedure demonstrates retention only if it improves a fresh instance against a same-system reset. Transfer requires held-out tasks; adaptation requires deliberate changes or contradictory evidence. Efficiency should be reported separately from task success and regression rate.

### Evaluation contract for a learned procedure

Before a candidate procedure is promoted as a demonstrated improvement, record:

1. **Scope:** task family, repository, version/environment and prerequisites.
2. **Baseline:** same model, harness, tools, instructions and budget without the candidate.
3. **Retention test:** fresh instances of the task family that produced the candidate.
4. **Transfer test:** related but unseen tasks, avoiding renamed or near-duplicate examples.
5. **Adaptation test:** at least one changed condition that should invalidate or revise some prior knowledge.
6. **Reliability:** repeated runs/seeds where practical, with variance and regressions.
7. **Resource accounting:** success, retries, exploration/tool calls, tokens, wall time and cost reported separately.

A candidate can be worth retaining for a narrow recurring task even if it does not generalize. It must simply be labelled accurately: task-specific procedure, not general capability. Likewise, reduced exploration is a useful efficiency result but not proof of better engineering outcomes.

### Relevant benchmark prior art

See [Continual learning: from agent memory to capability improvement](prior-art/continual-learning-benchmarks-2026.md) for Continual-ARC, CL-Bench, DejaVuBench and SWE-Bench-CL. Together they motivate same-system reset baselines, held-out transfer, concept drift, repeated runs and explicit resource accounting.

The resulting loop remains the existing EOKS model:

```text
trace -> episode -> candidate pattern/procedure
  -> controlled evaluation -> promotion / reject / scope
  -> context and policy -> execution -> outcome
```

This does not require a new EOKS primitive or autonomous weight updates. It makes the existing learning path falsifiable.


## Contextual strategy portfolios: preserve alternatives, learn when to use them

A learned procedure should not be reduced to a single global "best" strategy. Different procedures can be effective under different task conditions, constraints and risk profiles. EOKS already records scope, prerequisites, evidence, outcomes and counterexamples in Learning Records; the additional question is how those records support **selection among validated alternatives at execution time**.

This is a research direction, not a new mandatory EOKS primitive or a proposal to adopt a particular optimizer.

### Distinguish three problems

These are related but should be evaluated separately:

1. **Candidate discovery:** find potentially relevant procedures in a growing library.
2. **Applicability and admission:** determine whether a candidate's preconditions, environment, dependencies and risk constraints hold, and whether it should be exposed at all.
3. **Execution-time selection:** choose among admitted alternatives (or choose none), given the current workload, budget and assurance requirements.

Retrieval relevance is not proof of applicability; applicability is not proof that using the procedure will improve the outcome. A retrieved Skill may also be unnecessary when the base agent can already solve the task.

### Prior art and what it does—and does not—establish

- **GEPA** preserves and samples candidates that perform well on different validation instances rather than always mutating the aggregate-best candidate. This helps avoid greedy search getting stuck and retains useful per-instance strengths. Its Pareto frontier is an optimization/search mechanism, however, not a complete runtime policy for deciding which reusable procedure applies to a new task. The current GEPA candidate-selection documentation also describes a per-key frontier: candidates that are competitive but never best on any key can be omitted by that selector. See [GEPA (ICLR 2026)](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0e9e708b6f48e14fd0ac29e167413f76-Abstract-Conference.html) and [Candidate Selection Strategies](https://gepa.dev/guides/candidate-selection/).
- **Quality-Diversity / MAP-Elites** explicitly maintains high-performing solutions across behavior descriptors or niches, rather than optimizing only one scalar winner. This suggests preserving alternatives across meaningful task/solution characteristics. The hard EOKS question is choosing descriptors that predict applicability without creating a brittle, overfit taxonomy. See [Quality-Diversity Algorithms](https://members.loria.fr/JBMouret/qd.html).
- **SkillRet** studies retrieval over a large skill library and reports substantial headroom for skill retrieval. It motivates measuring discovery quality independently from downstream task success. See [SkillRet](https://arxiv.org/abs/2605.05726).
- **Skill Retrieval Augmentation (SRA)** evaluates retrieval, skill incorporation and end-task execution as separate stages. Its reported skill-incorporation gap is particularly relevant: retrieving a useful skill does not ensure that the agent loads or uses it appropriately. See [Skill Retrieval Augmentation for Agentic AI](https://arxiv.org/abs/2604.24594).
- **COBRA-Skills** explores contextual-bandit-guided prioritization and evidence-grounded skill evolution under an evaluation budget. It is relevant prior art for allocating experiments and adapting selection, but does not establish that a contextual bandit is the right EOKS runtime selector across arbitrary engineering tasks. See [COBRA-Skills](https://arxiv.org/abs/2609.11682).

These works cover different parts of the problem. They should not be collapsed into a claim that one algorithm solves strategy learning, admission, selection and adaptation end to end.

### A possible EOKS model

Keep the existing Learning Record and Skill concepts. Make the portfolio an emergent set of governed procedural assets, not a new resource type:

```text
sessions / traces
      |
      v
candidate procedures
      |
      v
evidence + scope + prerequisites + counterexamples
      |
      v
controlled evaluation
      |
      v
validated procedure portfolio
      |
      v
current workload + constraints + budget
      |
      v
discover -> check applicability -> select / abstain
      |
      v
execute -> evaluate outcome
      |
      v
update evidence, confidence, scope or lifecycle status
```

A procedure's useful profile should describe the conditions under which it has evidence of working, not just its average score. Candidate descriptors may include task family, repository/environment characteristics, available tools, change size, uncertainty, risk/assurance level and resource budget. These are hypotheses for evaluation, not a required fixed schema.

Selection should be allowed to return **no procedure**. It should also be allowed to return multiple compatible procedures when composition is justified; otherwise, overlapping or conflicting procedures should not all be injected merely because retrieval ranked them highly.

The selector should respect hard policy and prerequisite checks before optimizing softer preferences such as expected quality, latency or cost. A learned success rate must never override a failed precondition or required assurance level.

### What should be learned

Keep distinct evidence for:

- **Applicability:** did the task satisfy the procedure's declared conditions?
- **Selection quality:** was this the right procedure among the available alternatives?
- **Adoption:** was it loaded and actually followed?
- **Execution quality:** did following it improve the task outcome?
- **Transfer:** does it help on held-out tasks or repositories?
- **Adaptation:** does the selector stop choosing it when conditions or evidence change?
- **Efficiency:** did it improve outcome per unit cost, rather than merely reduce tokens or exploration?

This separation helps locate the failure. A bad result may come from retrieval, an incorrect applicability judgment, poor execution, or a procedure whose evidence no longer generalizes.

### Minimal experiment: global winner versus contextual portfolio

Use a fixed task corpus with a mix of task families and controlled environmental/constraint variations. Derive candidate procedures from a training partition, then compare:

1. **No learned procedure:** the same capable baseline agent and harness.
2. **Global winner:** always expose the single best aggregate procedure.
3. **Top-k retrieval:** retrieve procedures by semantic/task relevance, without explicit applicability admission.
4. **Contextual portfolio:** retrieve candidates, check declared prerequisites and scope, then select or abstain using task descriptors and held-out evidence.
5. **Oracle upper bound:** select the best validated procedure for each test instance using its measured outcome. This is diagnostic only, not a deployable baseline.

Keep model, harness, tools, context budget, verification and retry budget identical. Split by task family/repository and, where possible, time or environment version so near-duplicate tasks do not leak across train and test.

Measure:

- task success and artifact quality;
- regression and policy/precondition violations;
- selection precision/recall and harmful-procedure exposure;
- unnecessary skill loading and non-use after loading;
- performance by task/environment slice, not only aggregate;
- transfer to held-out task families;
- adaptation after deliberate environment or dependency changes;
- tokens, tool calls, wall time and cost;
- selector overhead and regret relative to the oracle.

Run repeated trials where stochasticity matters. Report uncertainty and per-slice regressions; a higher aggregate score must not hide a serious failure in a high-risk slice.

### Questions before implementation

1. Which task descriptors predict a meaningful difference between procedures, rather than merely correlate with historical examples?
2. How should EOKS distinguish an unknown applicability condition from a known failed prerequisite?
3. When is a portfolio worth its maintenance and selection cost compared with recomputing or using the baseline?
4. How should delayed outcomes, contradictory evidence and concept drift change selection confidence?
5. When should the system preserve a narrow specialist that helps a small task slice, even if its global average is lower?
6. How can we detect that a procedure was selected but not followed, so retrieval/admission is not mistaken for execution benefit?

The practical conclusion is deliberately modest: **preserve multiple validated procedures with explicit scope, then evaluate contextual admission and selection as separate decisions.** Do not introduce a bandit, MAP-Elites archive, graph or new policy service until a workload demonstrates that the simpler portfolio and selector baselines are insufficient.
