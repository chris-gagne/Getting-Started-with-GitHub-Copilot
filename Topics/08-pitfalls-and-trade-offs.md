# Topic 8: Pitfalls and Honest Trade-offs

No tool is universally positive. Here's what to watch for.

## Phase 1 Risks

Over-reliance without understanding. If you accept Copilot's output without reading it, you're accumulating tech debt you can't explain. Every suggestion is a starting point. Not a final answer.

## Phase 2 Risks

Over-engineering your setup. I've seen teams spend weeks perfecting instruction files and prompt templates before they've even settled on their actual coding conventions. If you're spending more time tuning Copilot than doing work, stop. Instruction files should capture decisions you've *already* made, not become a second codebase to maintain.

## Phase 3 Risks

Premature agentic-first thinking. Not every workflow benefits from full autonomy. Some tasks are simple enough that agent mode is overkill, and the overhead of setting up custom agents and MCP integrations only pays off for workflows you repeat frequently. Start with high-volume, well-understood processes.

## Security

Always review generated code for hardcoded secrets, injection vulnerabilities, insecure defaults, and risky dependencies. Copilot generates plausible code, and "plausible" and "secure" aren't synonyms. The good news is Copilot's own extensibility can help. An instruction file that says "never generate code with hardcoded credentials; always use environment variables or secret managers" catches a whole class of issues automatically. A custom `@security` agent that cross-references generated code against your threat model takes it further. The tool that creates the risk can also mitigate it, if you set it up to do so.

## Context Starvation

If your results feel mediocre, the problem is almost always insufficient context, not the model. Give it more. Reference files. Provide examples. Write clearer instructions. Use instruction files. Then see if the output improves. It usually does.

## ✎ Quick Self-Check

Glance through these every few weeks. No guilt — just awareness.

- Am I reviewing Copilot's output as carefully as I would a teammate's code?
- Have my instruction files drifted from what the team actually practices?
- Am I trying to force agent mode on tasks where a simple Chat prompt would be faster?
- When Copilot gives me bad output, do I blame the tool or check whether I gave it enough context?
- Am I sharing what works with my team, or hoarding my best prompts?

---

| | |
|---|---|
| **Previous** | [← Topic 7: Beyond Code](07-beyond-code.md) |
| **Next** | [Topic 9: What "Hero" Looks Like →](09-what-hero-looks-like.md) |
