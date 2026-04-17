# Topic 7: Beyond Code

## The Journey Across SDLC Roles

The three-phase framework isn't limited to developers. Anyone in the software delivery lifecycle can walk the same path. The features and surfaces just differ by role.

## QA and Test Engineers

QA has maybe the most dramatic progression. Phase 1: asking Copilot to generate test cases from requirements. Phase 2: refining prompts to include edge cases, boundary conditions, and your team's test patterns (one team I've talked to started baking their page object model and accessibility checks into every test prompt). Phase 3 is where it gets interesting: an agent that reads a spec, generates a Playwright suite, runs it, and triages the failures, with instruction files ensuring tests meet your coverage and assertion standards. What used to take a day becomes a review task.

## Product Managers

PMs can start by drafting user stories or acceptance criteria in Chat. In Phase 2, prompt templates handle your team's story format and definition of done. Phase 3? Connect Copilot to your feedback tool via MCP. Ask it to summarize the top themes from the last 200 support tickets. Use that output to draft next sprint's stories, grounded in real customer language instead of guesswork.

## DevOps and Platform Engineers

DevOps often starts with the CLI before anyone else, since their work already lives in the terminal. Phase 1 is Copilot suggesting kubectl and Terraform commands. Phase 2 brings instruction files that encode infrastructure conventions: "always use managed identity, never hardcode credentials." Phase 3 is agent-driven IaC where Copilot generates, validates, and plans infrastructure changes from high-level descriptions.

## Technical Writers

Technical writers follow a slightly different arc. Phase 1 is drafting from code with Chat. Phase 2 is style guide instruction files. Phase 3 is an agent that detects code changes, identifies affected documentation, and drafts updates automatically. The writer's job shifts from drafting to editing and approving.

## ✎ Start Here

Whatever your role, the entry point is the same: pick one task you'll do this week and try Copilot for it. Not your most critical task — something low-stakes where a bad result costs you nothing but a few minutes. Here's a starter for each role:

- **QA**: Ask Chat to generate test cases for a feature you're currently testing. Compare them to what you'd write manually.
- **PM**: Paste a rough feature idea into Chat and ask it to draft acceptance criteria in your team's format.
- **DevOps**: Next time you need a CLI command you can't remember, try `gh copilot suggest` before googling it.
- **Docs**: Pick a function or API endpoint and ask Chat to draft a short doc for it. See how close it gets.

---

| | |
|---|---|
| **Previous** | [← Topic 6: The IDE ↔ CLI Shift](06-ide-cli-shift.md) |
| **Next** | [Topic 8: Pitfalls and Trade-offs →](08-pitfalls-and-trade-offs.md) |
