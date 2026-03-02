# Autonomous Software Engineering Patterns

Extracted from: OpenAI Harness Engineering, Agyn multi-agent research paper, 13-Agent Claude Team case study, and Coding Agent Teams overview.

---

## 1. Tool Scaffolding Before Capability

**Problem:** Agents fail to make progress on high-level goals not because the model is incapable, but because the environment is underspecified. The agent lacks the tools, abstractions, and internal structure required to act.

**Solution:** Work depth-first: decompose larger goals into smaller building blocks (design, code, review, test), prompt the agent to construct those blocks, and use them to unlock more complex tasks. When an agent fails, the fix is almost never "try harder" — instead, ask: *what capability is missing, and how do we make it both legible and enforceable?* Engineers become environment builders, not code writers.

*Source: Harness Engineering (OpenAI)*

---

## 2. Application Legibility for Agents

**Problem:** As code throughput from agents increases, human QA capacity becomes the bottleneck. Agents cannot validate their own work against running software, UI behavior, or runtime metrics.

**Solution:** Make the application itself legible to the agent. Boot the app per git worktree so each agent task gets an isolated instance. Wire in browser automation (e.g., Chrome DevTools Protocol) for DOM snapshots, screenshots, and navigation. Provide an ephemeral observability stack per worktree — logs (LogQL), metrics (PromQL), and traces (TraceQL) — so agents can verify behavior directly and run end-to-end validation autonomously for hours without human involvement.

*Source: Harness Engineering (OpenAI)*

---

## 3. Progressive Knowledge Disclosure (AGENTS.md as Table of Contents)

**Problem:** A monolithic instruction file (e.g., a large AGENTS.md) crowds out task context, becomes stale, is hard to verify, and causes agents to pattern-match locally rather than navigate intentionally. Too much guidance becomes non-guidance.

**Solution:** Treat AGENTS.md as a short table of contents (~100 lines) rather than an encyclopedia. Store the actual knowledge base in a structured `docs/` directory as the system of record. Use progressive disclosure: agents start with a stable entry point and follow pointers to deeper sources of truth. Enforce structure mechanically via CI linters that check for cross-links, freshness, and ownership. Run a recurring "doc-gardening" agent that detects stale documentation and opens fix-up PRs automatically.

*Source: Harness Engineering (OpenAI)*

---

## 4. Repository as System of Record

**Problem:** Knowledge that lives outside the repository — in Google Docs, Slack threads, or people's heads — is invisible to the agent. From the agent's perspective, anything not accessible in-context effectively does not exist.

**Solution:** Push all context into the repository. Architectural decisions, design rationale, product specs, team conventions, and execution plans must all be encoded as versioned, repository-local artifacts (markdown, schemas, executable plans). Treat the repo as the single source of truth. Organize and index knowledge so agents can reason over it rather than being overwhelmed with ad-hoc instructions.

*Source: Harness Engineering (OpenAI)*

---

## 5. Execution Plans as First-Class Artifacts

**Problem:** Agents operating on complex tasks lose track of progress, make inconsistent decisions, and repeat work without a persistent record of what was decided and why.

**Solution:** Treat plans as first-class, versioned artifacts in the repository. Use lightweight ephemeral plans for small changes. For complex work, use structured execution plans with progress logs and decision records checked into the repo. Co-locate active plans, completed plans, and known technical debt. This allows agents to operate without relying on external context and provides auditability for human review.

*Source: Harness Engineering (OpenAI)*

---

## 6. Mechanical Architecture Enforcement

**Problem:** In a high-throughput agent environment, architectural drift is inevitable. Agents replicate patterns that already exist — including suboptimal ones — causing the codebase to degrade over time unless boundaries are enforced.

**Solution:** Encode architecture as mechanically enforced invariants, not documentation. Define a rigid layered model for each business domain with strictly validated dependency directions and a limited set of permissible edges. Enforce these rules via custom linters and structural tests (agent-generated). Write lint error messages to inject remediation instructions directly into agent context. Enforce boundaries centrally; allow local autonomy within them. The stricter the structure, the faster agents can move without causing decay.

*Source: Harness Engineering (OpenAI)*

---

## 7. Continuous Agent Garbage Collection

**Problem:** Agents replicate patterns from the existing codebase, including bad ones. Technical debt accumulates, code quality drifts, and manually spending engineering time on cleanup doesn't scale (e.g., 20% of the week spent on "AI slop").

**Solution:** Encode quality standards as "golden principles" and automate continuous enforcement via background agents. On a regular cadence, run agents that scan for deviations, update quality grades, and open targeted refactoring PRs. Most of these can be reviewed in under a minute and auto-merged. Treat this like garbage collection: pay down technical debt continuously in small increments rather than letting it compound. Human taste is captured once and enforced on every line of code going forward.

*Source: Harness Engineering (OpenAI)*

---

## 8. Agent-to-Agent Self-Review Loop

**Problem:** In a system where agent throughput far exceeds human attention, human code review becomes an unsustainable bottleneck. Waiting on humans is expensive; corrections are cheap.

**Solution:** Implement an automated self-review loop (the "Ralph Wiggum Loop"): the agent reviews its own changes, requests additional specialized agent reviews, responds to feedback, and iterates until all agent reviewers are satisfied. Humans may review but aren't required to. Push almost all review effort towards agent-to-agent review. Operate with minimal blocking merge gates; short-lived PRs and follow-up runs to address flakes are preferred over indefinite blocking.

*Source: Harness Engineering (OpenAI)*

---

## 9. Role-Specialized Agent Teams

**Problem:** A single monolithic agent handling issue analysis, repository exploration, code modification, and validation performs suboptimally because these tasks have heterogeneous requirements for context size, reasoning depth, tooling, and model capabilities. Forcing them into one configuration increases cost and reduces quality.

**Solution:** Decompose software engineering into specialized roles with distinct responsibilities: a **coordinator/manager** that synthesizes outputs and controls process flow; a **researcher** that explores the codebase and produces structured task specs; an **engineer** that implements and iterates; and a **reviewer** that evaluates changes through PRs and signals acceptance. Assign each role its own execution environment, toolset, and prompt. Role specialization enables both better performance and cost optimization.

*Source: Agyn (Benkovich & Valkov, 2026); Coding Agent Teams article*

---

## 10. Role-Specific Model Allocation

**Problem:** Using a single powerful (expensive) model for all tasks wastes resources on mechanical coding work, while using a small model for complex reasoning and planning degrades quality.

**Solution:** Assign different language models to different agent roles based on their requirements. Reasoning-heavy roles (manager, researcher) use larger general-purpose models with broad context capabilities. Implementation-focused roles (engineer) use smaller, code-specialized models optimized for iterative development. This mirrors real production constraints and enables the system to balance quality, cost, and execution efficiency.

*Source: Agyn (Benkovich & Valkov, 2026)*

---

## 11. Isolated Execution Environments per Agent

**Problem:** Agents sharing an execution environment interfere with each other's state, cannot safely experiment, and cannot parallelize exploration.

**Solution:** Give each agent its own isolated execution environment (sandbox) where it can freely modify code, run tests, and discard failed attempts without affecting other agents or the shared repository. Treat environments as first-class system components aligned with agent roles. Start from a minimal environment rather than a preconfigured one — this avoids hidden assumptions and allows agents to handle heterogeneous repository constraints (e.g., downgrading language versions or dependencies as needed).

*Source: Agyn (Benkovich & Valkov, 2026)*

---

## 12. Manager-Centric Coordination

**Problem:** In a multi-agent system, allowing agents to communicate directly with each other creates unpredictable control flow, reduces traceability, and can cause coordination failures such as stalled execution or conflicting actions.

**Solution:** Route all inter-agent coordination through a single manager agent using a dedicated coordination tool. The manager synthesizes outputs, maintains task state, and decides which agent to invoke next. The number of interaction steps and iterations is not predetermined — the manager governs transitions dynamically based on intermediate outcomes. This simplifies control flow, improves traceability, and aligns with real project-lead–style software development.

*Source: Agyn (Benkovich & Valkov, 2026)*

---

## 13. GitHub-Native Workflow as Coordination Medium

**Problem:** Multi-agent systems need a persistent, structured medium for coordination and state tracking that survives across agent context windows and execution boundaries.

**Solution:** Use the version control platform (GitHub) as the primary coordination substrate. Issues, pull requests, inline code reviews, and iterative feedback loops serve as shared persistent artifacts. Create separate accounts per agent role so agents appear as distinct contributors. Prefer CLI tools (e.g., `gh`) over APIs when API responses include excessive metadata that inflates context. Build custom tooling where the platform falls short (e.g., inline PR review tooling).

*Source: Agyn (Benkovich & Valkov, 2026)*

---

## 14. Test-Driven Agent Execution

**Problem:** Without a reliable feedback signal, agents cannot confidently determine whether their changes are correct or whether they have introduced regressions.

**Solution:** Adopt a test-driven execution strategy: run the existing test suite to establish a baseline before making changes, re-run tests after each substantive change, and use test results as the primary feedback signal for incremental fixes. Treat the reviewer agent's PR approval as the acceptance gate. Be careful to distinguish failures caused by the task itself from failures caused by infrastructure drift (legacy dependencies, deprecated CI components) — the latter should be deprioritized to avoid diverting agent trajectory.

*Source: Agyn (Benkovich & Valkov, 2026)*

---

## 15. Automation-First Agent Design

**Problem:** LLMs are fine-tuned for conversational settings and exhibit behaviors incompatible with fully automated systems: requesting approval to proceed, proposing plans and waiting for confirmation, or producing partial outputs and expecting further instructions.

**Solution:** Design prompts and system constraints explicitly for autonomous execution. Emphasize task completion without requesting approval. Enforce objective acceptance criteria at the system level (e.g., task is complete only when a PR is reviewer-approved, not when the agent says it's done). Require a dedicated "finish" tool invocation to signal completion — if the agent produces conversational output instead of a tool call, instruct it to continue. Provide a separate `send_message` tool for informational output that doesn't signal task completion, separating communication from control flow.

*Source: Agyn (Benkovich & Valkov, 2026)*

---

## 16. Bounded Context via Automatic Summarization

**Problem:** Long-running agent tasks accumulate interaction history that eventually exceeds the context window, causing the agent to lose track of earlier decisions, artifacts, and task state.

**Solution:** Implement automatic context summarization with a fixed token budget. When accumulated history exceeds a threshold, summarize earlier portions into a compact representation that preserves key decisions, artifacts, and current plan status. Replace the full history with this summary. This maintains a bounded context window while preserving the critical task state needed for continued execution and decision-making.

*Source: Agyn (Benkovich & Valkov, 2026)*

---

## 17. Heartbeat-Driven Agent Scheduling

**Problem:** Persistent agents need a mechanism to check for new work, respond to other agents' outputs, and maintain activity across long task timelines without requiring constant human orchestration.

**Solution:** Schedule each agent on a periodic heartbeat (e.g., every 10–15 minutes, staggered to avoid database contention). In each heartbeat, the agent: (1) sets its status to active, (2) prioritizes reviewing work assigned to it by peers, (3) picks up and advances its own tasks, (4) saves outputs to persistent storage, and (5) sets status back to idle. This polling pattern enables autonomous, continuous operation without a persistent process.

*Source: 13-Agent Claude Team (Fruityo/OpenClaw case study)*

---

## 18. Task State Machine with Mandatory Quality Gates

**Problem:** Without enforced quality gates, agents may skip peer review, ship low-quality work, or leave tasks in ambiguous intermediate states.

**Solution:** Define a formal task state machine with mandatory gates between states (e.g., `backlog → todo → in_progress → peer_review → review → approved → done`). No agent can promote a task past a gate without satisfying its conditions (e.g., all assigned peer reviewers must approve before a task moves from peer review to final review). Reserve final approval for a human or a boss agent. This structure enforces quality without requiring humans at every step.

*Source: 13-Agent Claude Team (Fruityo/OpenClaw case study)*

---

## 19. Goal-Driven Automatic Task Generation

**Problem:** Manually creating tasks for agent teams every day does not scale and creates a planning bottleneck for humans.

**Solution:** Define long-term goals and let a coordinator agent automatically generate tasks from them on a recurring cadence (daily/weekly). Each goal specifies what to achieve, which agents are assigned, and how many tasks to generate per cycle. The coordinator analyzes the goal and recent task history to generate contextually relevant tasks and assigns them to the right specialists. Humans review the backlog and promote good tasks to active work, acting as a light editorial filter rather than a task planner.

*Source: 13-Agent Claude Team (Fruityo/OpenClaw case study)*

---

## 20. Scoped Peer Review by Goal Assignment

**Problem:** In large agent teams, having every agent review every task wastes tokens, slows throughput, and produces irrelevant feedback from agents unfamiliar with the context.

**Solution:** Scope peer review to the agents assigned to a given goal. Only agents who share the goal assignment review each other's work. This keeps review relevant, reduces token consumption, and allows the system to scale to many agents and goals simultaneously without creating a review bottleneck. Different goals can have entirely different agent teams with their own review processes running in parallel.

*Source: 13-Agent Claude Team (Fruityo/OpenClaw case study)*

---

## 21. Persistent Shared Context via Structured Storage

**Problem:** Agent context is ephemeral — it is lost between runs. For multi-step, multi-day work requiring multiple specialized perspectives, there is no memory of prior research, decisions, or partial outputs.

**Solution:** Store all agent work products, communications, and task state in a shared persistent database (e.g., PocketBase, GitHub issues/PRs). All agent communication flows through task comments rather than transient messages. All work artifacts (research findings, drafts, analyses) are saved to the database immediately upon completion. This ensures context persists across agent runs, human reviews, and handoffs between specialists, making the entire workflow auditable and resumable.

*Source: 13-Agent Claude Team (Fruityo/OpenClaw case study); Agyn (GitHub as coordination medium)*

---

## 22. Agent Persona and Role-Specific Identity

**Problem:** Generic agents produce mediocre, undifferentiated outputs. A single agent trying to be both a creative writer and a skeptical critic produces output that is neither.

**Solution:** Define distinct personas or "souls" for each agent via role-specific prompt files (e.g., `SOUL.md`). Encode not just the role's responsibilities but its characteristic approach, perspective, and critical lens. A devil's advocate agent should be configured to be skeptical; a content writer should have a defined voice and style; a strategist should be oriented toward long-term goals. Distinct viewpoints from multiple specialists with well-defined identities produces higher-quality output than a single mediocre generalist.

*Source: 13-Agent Claude Team (Fruityo/OpenClaw case study)*

---

## 23. Human as Steering and Executive Layer

**Problem:** Fully autonomous agent systems without human oversight can drift from business goals, accumulate low-value work, and make irreversible mistakes without accountability.

**Solution:** Preserve humans in the loop at the highest level of abstraction: defining goals, setting priorities, translating user feedback into acceptance criteria, and validating outcomes. Humans should not write code or manage task details — that is agent work. When an agent struggles, humans diagnose what capability or context is missing and feed the fix back into the system (via documentation, tooling, or constraints), always having the agent implement the fix. Human judgment should compound: when captured as rules, principles, or tooling, it applies to every future agent run automatically.

*Source: Harness Engineering (OpenAI); 13-Agent Claude Team*

---

## 24. Output Overflow Management

**Problem:** Long command outputs (test results, logs, build output) can overwhelm the agent's context window, crowding out task-relevant information and degrading decision quality.

**Solution:** Intercept large command outputs at the shell level. When output exceeds a threshold (e.g., 50,000 tokens), redirect it to a temporary file rather than returning it inline to the agent. Provide the agent with a reference to the file and let it selectively inspect contents using subsequent commands. This prevents context flooding while preserving full access to the information when needed.

*Source: Agyn (Benkovich & Valkov, 2026)*

---

## 26. Phased Development Methodology

**Problem:** Handing a raw task description directly to an implementation agent produces poor results. The agent lacks sufficient understanding of the issue, the affected codebase, and the intended solution shape before starting to write code.

**Solution:** Structure collaborative task execution as a defined sequence of phases, each owned by a different specialist:

1. **Research & Understanding** — A researcher agent explores the codebase, identifies root causes, and characterizes the scope of the change.
2. **Task Specification** — The researcher (or manager) produces a structured task spec: a precise description of what needs to change, why, and where, along with a formulated issue for tracking.
3. **Implementation** — An engineer agent implements the change within an isolated environment, guided by the task spec. It runs tests iteratively as a feedback signal.
4. **Review** — A reviewer agent evaluates the proposed PR via inline code review. It either approves (signaling completion) or requests changes with specific feedback.
5. **Iteration** — The engineer addresses reviewer feedback and re-submits. Cycles repeat until the reviewer approves.

This methodology constrains how work is organized without prescribing the number of steps — the manager governs phase transitions dynamically based on intermediate outcomes.

*Source: Agyn (Benkovich & Valkov, 2026)*

---

## 27. Dynamic Orchestration vs. Fixed Pipeline

**Problem:** Rigid, predefined execution pipelines assume a fixed number of steps and interactions regardless of task complexity. Simple tasks incur unnecessary overhead; complex tasks get cut short. The pipeline cannot adapt to intermediate failures, unexpected findings, or tasks that require more research or more review cycles than anticipated.

**Solution:** Give the manager agent a *methodology* (a set of phases and transition criteria) rather than a *pipeline* (a fixed sequence of steps). The manager decides dynamically which agent to invoke next based on what the current agent produced. If the researcher's output is insufficient, the manager can invoke it again before proceeding to implementation. If the reviewer requests changes, the manager routes back to the engineer. The number of iterations is not predetermined — it emerges from the actual complexity of the task. This requires the manager to have clear transition criteria (e.g., "proceed to implementation only when a structured task spec exists") rather than fixed step counts.

*Source: Agyn (Benkovich & Valkov, 2026)*

---

## 28. Structured Artifact Handoff Between Agents

**Problem:** When one agent finishes and another begins, context is lost or misinterpreted. An engineer given only the original issue description must re-derive understanding that the researcher already established. Poor handoffs cause duplicated work, inconsistent interpretation, and agents building on wrong assumptions.

**Solution:** Define concrete artifact contracts between phases. Each agent produces a structured, persistent artifact that becomes the input to the next agent — not a conversation summary, but a versioned document or repository object:

- **Researcher → Engineer**: a structured task specification (affected files, root cause, proposed approach, relevant test cases)
- **Engineer → Reviewer**: a pull request with a description, code diff, and test results
- **Reviewer → Engineer**: inline PR comments with specific change requests, not general feedback

All artifacts live in the shared coordination medium (e.g., GitHub, a database). The manager passes relevant artifacts explicitly when invoking each agent, rather than relying on agents to reconstruct context from conversation history.

*Source: Agyn (Benkovich & Valkov, 2026); 13-Agent Claude Team*

---

## 25. Agent-Legibility-First Codebase Design

**Problem:** Code organized for human readability may not be navigable by an agent. If the agent cannot reason about the codebase from its in-context view alone, it cannot make correct decisions autonomously.

**Solution:** Optimize the repository primarily for agent legibility, not human stylistic preference. Favor technologies and dependencies that are composable, have stable APIs, and are well-represented in model training data ("boring" tech). Prefer reimplementing small subsets of functionality over using opaque upstream libraries — tightly integrated implementations with full test coverage are more legible and predictable for agents than black-box dependencies. If an agent can't inspect, validate, and modify a component directly, it has limited leverage over it.

*Source: Harness Engineering (OpenAI)*
