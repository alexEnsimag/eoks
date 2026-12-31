# EOKS research corpus

This directory preserves the **research layer** behind EOKS: questions, ideas, comparisons, experiments and changes in direction. It is less normative than [`docs/`](../docs/); a research note is not automatically an EOKS decision.

## How this relates to `docs/`

- **`docs/`** describes the current working architecture, terminology, decisions, open questions and research agenda.
- **`research/`** preserves the reasoning and evidence behind that architecture, including exploratory notes and prior art.
- **`docs/decisions.md`** contains conclusions strong enough to be treated as project constraints.

When a research conclusion becomes stable, its canonical statement should move into the appropriate `docs/` document. The research note should then point to that canonical statement rather than becoming a competing source of truth.

## Current research map

### Core architecture and context

- [`prior-art/google-agentic-engineering-sdlc-2026.md`](prior-art/google-agentic-engineering-sdlc-2026.md) — deeper synthesis of Google's 2026 agentic engineering, context, skills, harness evaluation, proactivity and execution-state work.

- [`ai-development-environment.md`](ai-development-environment.md) — synthesizes EOKS as a programmable, observable and learning AI development environment; introduces tiles as a capability vocabulary without adding new runtime primitives.
- [`prior-art/agentic-development-environments-2026.md`](prior-art/agentic-development-environments-2026.md) — concrete ADE implementations including Emdash, OpenADE, Warp, ctx and codemcp/ade; separates Work, Run, Workspace, Agent, provider session and Outcome and compares ADE with AI-native SDLC.

- [`knowledge-context-control-plane.md`](knowledge-context-control-plane.md) — synthesis of knowledge, context, execution and control, including the boundaries between OKF, GrapeRoot-like context engines and structural graphs.
- [`durable-engineering-context.md`](durable-engineering-context.md) — durable artifacts, lifecycle, selection, freshness/context rot, learning, and visual/multi-representation context such as diagrams and Excalidraw.
- [`context-engineering.md`](context-engineering.md) — context as a managed resource.
- [`context-quality-model.md`](context-quality-model.md) — dimensions and candidate metrics for context quality.
- [`context-workbench.md`](context-workbench.md) — exploratory workbench model.
- [`context-evaluation.md`](context-evaluation.md) — canonical controlled methodology for evaluating context interventions, durable knowledge, structural evidence and community evaluation tooling.
- [`context-acquisition-comparison.md`](context-acquisition-comparison.md) — evidence-led comparison of raw exploration, retrieval, graphs, FastContext-style delegated exploration and GrapeRoot-style persistent structure.
- [`evidence-at-a-glance.md`](evidence-at-a-glance.md) — concise evidence dashboard: numbers, community signals, conflicts and research priorities.
- [`community-evidence-bottlenecks.md`](community-evidence-bottlenecks.md) — quantitative academic evidence, practitioner/community signals, recurring bottlenecks, contradictory results and prioritized next experiments.
- [`control-loop.md`](control-loop.md) — reconciliation/control-loop model, including uncertainty-aware stop/continue and branching policies.
- [`control-plane.md`](control-plane.md) — scheduling, model selection and workload management.
- [`ai-os-analogies.md`](ai-os-analogies.md) — AI-OS framing and cross-domain analogies.
- [`core-model.md`](core-model.md) — resource and semantic-model exploration.
- [`design-patterns.md`](design-patterns.md) — recurring patterns, including uncertainty-aware graph control.
- [`evolution.md`](evolution.md) — how the EOKS hypothesis changed over time.
- [`validated-reusable-computation.md`](validated-reusable-computation.md) — synthesis of refinement, evaluation, provenance, dependency-aware reuse and incremental recomputation for AI workloads; recent evaluation/optimization tooling is treated as evidence for the empirical execution→trace→evaluation→candidate-refinement side, not as an EOKS primitive.
- [`prior-art/validated-reusable-computation-sources.md`](prior-art/validated-reusable-computation-sources.md) — preserved source register for the validated/reusable-computation synthesis, including foundational research, standards, evaluation/optimization tooling and recent research leads.
- [`prior-art/incremental-context-maintenance.md`](prior-art/incremental-context-maintenance.md) — focused synthesis connecting self-adjusting computation, incremental view maintenance, differential dataflow and dependency-aware build systems to evolving derived context.
- [`prior-art/llm-context-caching.md`](prior-art/llm-context-caching.md) — current LLM caching evidence across vLLM, Hugging Face, Anthropic, Gemini, OpenAI and Redis; distinguishes computational cache reuse from semantic result reuse and connects cache identity, TTL and scope to EOKS validity.
- [`prior-art/knowledge-memory-context-synthesis.md`](prior-art/knowledge-memory-context-synthesis.md) — synthesis of knowledge, experience, context compilation, decision provenance and graph/memory/context representations; argues for sharper existing boundaries rather than new graph primitives.

### Memory and learning

- [`memory-and-knowledge.md`](memory-and-knowledge.md) — memory, knowledge lifecycle and retrieval.
- [`memory-lifecycle.md`](memory-lifecycle.md) — lifecycle and invalidation.
- [`session-learning.md`](session-learning.md) — learning from development-session traces.
- [`prior-art/continual-learning-benchmarks-2026.md`](prior-art/continual-learning-benchmarks-2026.md) — continual-learning benchmarks and evidence distinguishing recall, retention, transfer, adaptation, reliability and efficiency; proposes a controlled repository-engineering experiment without adding EOKS primitives.
- [`prior-art/agent-memory.md`](prior-art/agent-memory.md) — memory-system prior art.
- [`prior-art/tencent-agent-memory.md`](prior-art/tencent-agent-memory.md) — TencentDB Agent Memory: multi-resolution memory, Skills, Wiki, CodeGraph, governance/loadouts and hybrid context delivery.
- [`prior-art/knowledge-memory-context-graph.md`](prior-art/knowledge-memory-context-graph.md) — synthesis of knowledge, experience, context compilation and evaluation prompted by the knowledge/memory/context graph distinction.
- [`claude-learning-okf-hindsight.md`](claude-learning-okf-hindsight.md) — Claude Code knowledge/memory mechanisms, OKF and Hindsight.
- [`prior-art/hindsight-and-okf.md`](prior-art/hindsight-and-okf.md) — Hindsight/OKF comparison.

### Evaluation and reliability

- [`evaluation-and-model-switching.md`](evaluation-and-model-switching.md) — reliability, confidence, model/task affinity, safe model migration, and benchmark boundaries for model/harness/workload evaluation.
- [`llm-uncertainty-and-control.md`](llm-uncertainty-and-control.md) — probabilistic model signals, entropy, semantic entropy, calibration, semantic agreement and using uncertainty as a graph/control signal.
- [`intermediate-evidence-and-model-signals.md`](intermediate-evidence-and-model-signals.md) — intermediate evidence across external, execution, process and model-native sources, including token probabilities, semantic uncertainty, hidden-state probing, calibration and the boundary to computation reuse.
- [`llm-observability-and-reliability.md`](llm-observability-and-reliability.md) — observability, uncertainty, external evidence and calibration.
- [`prior-art/agent-trajectory-evaluation.md`](prior-art/agent-trajectory-evaluation.md) — agent trajectory evaluation, outcome-vs-process evidence, stochastic evaluation and trajectory capture.
- [`prior-art/agent-evaluation-observability-platforms-2026.md`](prior-art/agent-evaluation-observability-platforms-2026.md) — provider comparison for coding-agent tracing, task/trajectory evaluation, production feedback, privacy and a proposed EOKS integration experiment.
- [`prior-art/asymmetric-assurance-and-challengers.md`](prior-art/asymmetric-assurance-and-challengers.md) — self-correction limits, adversarial challenge, counterexample generation, verification, correlated failure and assurance topology.
- [`observations-and-questions.md`](observations-and-questions.md) — unresolved questions.
- [`prior-art/faraday-replica.md`](prior-art/faraday-replica.md) — Faraday/Replica: learned scientific judgment over coding agents, constrained experimentation, rubric-based evaluation and trajectory-level credit.

### Probabilistic decisions and control

- [`prior-art/probabilistic-decision-primitives-jev-2026.md`](prior-art/probabilistic-decision-primitives-jev-2026.md) — Jev / System One as prior art for typed probabilistic decisions inside agent harness/control loops; covers Choice, Score, Noul, calibration, composition limits and provider-neutral EOKS interpretation.\n- [`prior-art/laya-rlcd-decision-models-2026-10.md`](prior-art/laya-rlcd-decision-models-2026-10.md) — Laya as open implementation prior art for schema-conditioned non-autoregressive decisions, bounded choice, calibration, hooks and RLCD-based learning.

### Software engineering and tools

- [`agent-code-understanding-and-architecture.md`](agent-code-understanding-and-architecture.md) — code understanding, structural evidence, deterministic analysis and architecture assurance.
- [`software-engineering.md`](software-engineering.md) — software-engineering workload model.
- [`tool-notes.md`](tool-notes.md) — capability-oriented map of investigated tools.
- [`minimal-vertical-slice.md`](minimal-vertical-slice.md) — proposed first proving ground.
- [`research-agenda.md`](research-agenda.md) — earlier agenda; the current canonical agenda is [`docs/research-agenda.md`](../docs/research-agenda.md).

### Prior art

- [`prior-art/ai-native-sdlc.md`](prior-art/ai-native-sdlc.md) — AI-native SDLC and spec-driven development mapped onto EOKS control loops, durable artifacts, context compilation and continuous maintenance.
- [`prior-art/beyond-the-agent.md`](prior-art/beyond-the-agent.md) — primary-source synthesis of context engineering, vendor-neutral coding-agent execution, persistent workspaces, evidence/authority boundaries and multi-timescale feedback.
- [`prior-art/harness2-recursive-harness-optimization-2026.md`](prior-art/harness2-recursive-harness-optimization-2026.md) — Google's Harness²: contrastive Propose–Probe–Compose, task-local versus continual harness refinement, and the fit with EOKS's existing governed learning/evaluation lifecycle.
- [`prior-art/openchoreo.md`](prior-art/openchoreo.md) — OpenChoreo's implemented platform control plane, agent context/evidence, policy/audit, operational agents, execution topology, and lessons for EOKS; maps findings to existing concepts without proposing new primitives.
- [`prior-art/reflection-harness-sdd.md`](prior-art/reflection-harness-sdd.md) — practitioner evidence on reflection over intermediate SDD artifacts, progressive validation/freezing, persistent review state and the boundary between durable artifacts and reusable computation.
- [`prior-art/posthog-context-lifecycle.md`](prior-art/posthog-context-lifecycle.md) — PostHog practitioner evidence on resident context cost, stale guidance, context regression evaluation and feedback-driven maintenance; mapped to existing EOKS context and control-loop concepts.
- [`prior-art/continuous-engineering-maintenance-2026.md`](prior-art/continuous-engineering-maintenance-2026.md) — Cube's data-model factory pattern triangulated with OpenAI and Anthropic; identifies gaps in cross-asset maintenance, operational triggers, isolated change validation, protected evaluation criteria, accountability and maintenance economics without adding EOKS primitives.
- [`prior-art/github-copilot-task-efficiency.md`](prior-art/github-copilot-task-efficiency.md) — GitHub Copilot practitioner evidence that local token/tool-output savings can create downstream recovery work; maps task-level efficiency onto existing EOKS evaluation and intervention semantics.
- [`prior-art/structured-knowledge-and-context-graphs.md`](prior-art/structured-knowledge-and-context-graphs.md) — ontology, knowledge graphs, context graphs and recent agent-memory research; argues for structured/contextualized evidence as the abstraction rather than a mandatory graph primitive.
- [`prior-art/codebase-knowledge-graph-relationships.md`](prior-art/codebase-knowledge-graph-relationships.md) — Sachin Kasana's 500K-line codebase knowledge-graph case study, connected to Code Property Graphs, relationship-aware context construction, provenance and evaluation of traversal.
- [`prior-art/graph-engineering.md`](prior-art/graph-engineering.md) — Lunar Researcher's graph-engineering guide mapped to execution topology, coordination, reduction, verification and graph-level evaluation.
- [`prior-art/agent-executor-ax.md`](prior-art/agent-executor-ax.md) — Google AX as agent-execution prior art: Task, Workspace, Gateway, Model, durable suspend/resume and the Agent Substrate boundary.
- [`prior-art/openshell-policy-enforcement-2026.md`](prior-art/openshell-policy-enforcement-2026.md) — NVIDIA OpenShell as prior art for trusted runtime enforcement, policy verification, credential mediation, delegated authority and security evidence; maps findings to existing EOKS boundaries without adding primitives.
- [`prior-art/agent-execution-sandbox-landscape-2026.md`](prior-art/agent-execution-sandbox-landscape-2026.md) — cross-project comparison of Google ACE/AX, NVIDIA OpenShell, AWS Strands Box/Dogwood, Microsoft MXC, OpenSandbox, OpenAI, Anthropic, Docker and Cloudflare; focuses on provider portability, policy enforcement, lifecycle and evidence without adding EOKS primitives.
- [`prior-art/deepseek-elastic-compute-2026.md`](prior-art/deepseek-elastic-compute-2026.md) — DeepSeek Elastic Compute (DSec) as production-scale prior art for heterogeneous sandbox backends, layered environment composition, durable execution state, checkpoint/suspend/resume and elastic agent execution.

The [`prior-art/`](prior-art/) directory contains deeper notes on individual projects. The consolidated landscape is [`docs/prior-art.md`](../docs/prior-art.md).

## Useful rule

The repository should not optimize for the appearance of coherence. If two approaches conflict, record the conflict. If an experiment disproves an assumption, preserve the failed assumption and the evidence. The history is part of the knowledge system.
