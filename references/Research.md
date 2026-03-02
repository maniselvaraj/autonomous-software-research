https://openai.com/index/harness-engineering/

# Goal

- To do that, we needed to understand what changes when a software engineering team’s primary job is no longer to write code, but to design environments, specify intent, and build feedback loops that allow Codex agents to do reliable work.
- maximize our one truly scarce resource: human time and attention.

# Challenge #1 Lack of tools

- The agent lacked the tools, abstractions, and internal structure required to make progress toward high-level goals. The primary job of our engineering team became enabling the agents to do useful work.

## Solution for #1
    
- Solution: depth-first: breaking down larger goals into smaller building blocks (design, code, review, test, etc), prompting the agent to construct those blocks, and using them to unlock more complex tasks

## Loop

- To drive a PR to completion, we instruct Codex to review its own changes locally, request additional specific agent reviews both locally and in the cloud, respond to any human or agent given feedback, and iterate in a loop until all agent reviewers are satisfied (effectively this is a Ralph Wiggum Loop⁠(opens in a new window)). 

# Challenge #2 QA Capacity
- As code throughput increased, our bottleneck became human QA capacity. 

## Solution for #2
- add more capabilities to the agent by making things like the application UI, logs, and app metrics themselves directly legible to Codex.
    - For example, we made the app bootable per git worktree, so Codex could launch and drive one instance per change. We also wired the Chrome DevTools Protocol into the agent runtime and created skills for working with DOM snapshots, screenshots, and navigation. This enabled Codex to reproduce bugs, validate fixes, and reason about UI behavior directly.
    - We did the same for observability tooling. Logs, metrics, and traces are exposed to Codex via a local observability stack that’s ephemeral for any given worktree

# Challenge #3 Context management
- context is a scarce resource
- too much guidance becomes non-guidance
- monolithic manual rots instantly
- large agents.md is hard to verify

## Solution for #3
    - So instead of treating AGENTS.md as the encyclopedia, we treat it as the table of contents.
    - Take a workflow like approach - Plans are treated as first-class artifacts. Ephemeral lightweight plans are used for small changes, while complex work is captured in execution plans⁠(opens in a new window) with progress and decision logs that are checked into the repository. Active plans, completed plans, and known technical debt are all versioned and co-located, allowing agents to operate without relying on external context.
    - keep steering guides up-to-date as well. A recurring “doc-gardening” agent scans for stale or obsolete documentation that does not reflect the real code behavior and opens fix-up pull requests.


# Challenge #4 Code legibility for agents
- In the same way teams aim to improve navigability of their code for new engineering hires, our human engineers’ goal was making it possible for an agent to reason about the full business domain directly from the repository itself.
- Knowledge that lives in Google Docs, chat threads, or people’s heads are not accessible to the system. 

## Solution for #4
- Use the repo - We learned that we needed to push more and more context into the repo over time.


# Challenge #5 Enforcing architecture
- Agents are most effective in environments with strict boundaries and predictable structure⁠(opens in a new window), so we built the application around a rigid architectural model. 

## Solution for #5
- Each business domain is divided into a fixed set of layers, with strictly validated dependency directions and a limited set of permissible edges. These constraints are enforced mechanically via custom linters (Codex-generated, of course!) and structural tests.
-In a human-first workflow, these rules might feel pedantic or constraining. With agents, they become multipliers: once encoded, they apply everywhere at once.
- At the same time, we’re explicit about where constraints matter and where they do not. This resembles leading a large engineering platform organization: enforce boundaries centrally, allow autonomy locally. You care deeply about boundaries, correctness, and reproducibility. Within those boundaries, you allow teams—or agents—significant freedom in how solutions are expressed.
- Human taste is fed back into the system continuously.

# Challenge #6 - Code review
- In a system where agent throughput far exceeds human attention, corrections are cheap, and waiting is expensive.

## Solution for #6
- The repository operates with minimal blocking merge gates. 

# Summary
- What’s become clear: building software still demands discipline, but the discipline shows up more in the scaffolding rather than the code. The tooling, abstractions, and feedback loops that keep the codebase coherent are increasingly important.
