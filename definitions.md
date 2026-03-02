A note on agent harnesses: An agent harness is the scaffolding that wraps around an LLM to turn it into an agent. It handles the loop, tool execution, context management, safety guardrails, and state. Think of it this way: the LLM is the brain, the harness is everything else that lets it actually do things.
It handles:

• The loop: prompting the model, parsing its output, executing tools, feeding results back
• Tool execution: actually running the code/commands the model asks for
• Context management: what goes in the prompt, token limits, history
• Safety/guardrails: confirmation prompts, sandboxing, disallowed actions
• State: keeping track of the conversation, files touched, etc.