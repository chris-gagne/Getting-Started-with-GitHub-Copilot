# Topic 4: Copilot's Surfaces

## A Quick Reference

Before getting into Phase 3, here's the full picture. These aren't separate products — they're different ways to interact with the same AI.

| Surface | What It Does | Best For |
|---|---|---|
| **Code Completions** | Inline suggestions as you type (ghost text) | Writing new code, filling in boilerplate, implementing patterns |
| **Copilot Chat (Panel)** | Conversational AI in a sidebar panel | Longer questions, multi-file reasoning, exploration, learning |
| **Copilot Chat (Inline)** | Quick contextual chat attached to a code selection | Fast edits, explanations, transformations on specific code |
| **Copilot in CLI** | `gh copilot suggest` and `gh copilot explain` | Shell commands, git operations, scripting, automation |
| **Copilot on GitHub.com** | AI integrated into pull requests, issues, and code review | PR summaries, review comments, issue triage, code navigation |
| **Agent Mode** | Autonomous multi-step execution with tool use | Complex tasks spanning multiple files, running commands, iterating on errors |

## Agent Mode

Agent mode deserves extra attention. Unlike the other surfaces where you prompt and Copilot responds, agent mode lets Copilot *act*. It can edit files across your project, run terminal commands, observe the output, fix errors, and iterate, all from a single high-level instruction. Capabilities and naming vary across editors and are evolving quickly, so check your editor's docs for the latest. This is the surface that makes Phase 3 possible.

## ✎ Which Surface Should I Try Next?

If you're not sure where to expand, ask yourself:

- **"I keep re-typing the same kind of question in Chat."** → Look at prompt files and instruction files. You're ready for Phase 2 refinement.
- **"I want Copilot to just *do* the thing, not tell me how."** → Try agent mode. Start with a small, well-defined task (generate a test file, scaffold a component) and see how far it gets.
- **"I do a lot of work in the terminal already."** → Try `gh copilot suggest`. It meets you where you are.
- **"I spend time summarizing PRs and triaging issues."** → Check out Copilot on GitHub.com. PR summaries alone can save you real time.

---

| | |
|---|---|
| **Previous** | [← Topic 3: Phase 2 — Refine](03-phase-2-refine.md) |
| **Next** | [Topic 5: Phase 3 — Re-envision →](05-phase-3-re-envision.md) |
