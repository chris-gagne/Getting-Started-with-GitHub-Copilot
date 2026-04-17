# Topic 3: Phase 2 — Refine

## Pushing Your Practices Further

Once you've built the habit of reaching for Copilot, you'll start noticing patterns. Certain prompts work well. Certain workflows get faster. Phase 2 is about taking those patterns and making them better, more consistent, and more repeatable.

## ☑ Are You Ready for Phase 2?

You don't need a formal transition. But if most of these are true, you're there:

- [ ] You use Copilot multiple times a day without consciously deciding to
- [ ] You've found at least 3–4 tasks where Copilot reliably helps
- [ ] You've started mentally comparing "do it myself" vs. "ask Copilot" for new tasks
- [ ] You've caught yourself wishing Copilot would "just know" your team's conventions

That last one is the tell. When the generic output starts frustrating you, you're ready to start shaping it.

## Iterative Prompting

The simplest refinement is learning to iterate. Don't accept the first response — push back:

- "That's close, but use async/await instead of callbacks."
- "Rewrite this test to use the Arrange-Act-Assert pattern."
- "This is too verbose. Simplify it."

Each follow-up narrows the output. You're training yourself to communicate precisely, which (incidentally) makes you better at writing specs, tickets, and documentation too.

## Giving Copilot the Right Context

Copilot's quality is directly proportional to the context you give it. In Phase 2, you start being deliberate about this:

- **Reference specific files**: Use `#file` to point Copilot at relevant source files, schemas, or configs.
- **Use your selection**: Highlight the exact code you want to discuss or transform.
- **Provide examples**: "Follow the same pattern as the `UserService` class" is infinitely better than "Write a service class."

In my experience, bad results from Copilot are almost always a context problem, not a model problem.

## Instruction Files: Codifying What "Good" Looks Like

This is where Phase 2 really clicks. Instruction files let you define conventions that Copilot follows automatically — they're *always-on* context that shapes every response in your workspace.

These instructions can live at multiple levels: a `.github/copilot-instructions.md` file in your repository for project-wide conventions, organization-level instructions for company-wide standards, or editor settings for personal preferences. They stack, so your org's security rules apply alongside your repo's coding standards and your personal formatting preferences.

You can specify things like:

- "All TypeScript functions must have explicit return types."
- "Use `pnpm`, not `npm`."
- "Error messages should include the operation that failed and the resource ID."
- "Follow the repository pattern for data access."

Prompt files (`.github/prompts/*.prompt.md`) are the on-demand counterpart. Unlike instruction files, which are always active, prompt files are templates you invoke explicitly — reusable prompts your team shares for specific tasks. Instead of everyone crafting their own "write a unit test" prompt, you create one that encodes your testing conventions, your mocking patterns, your assertion style. Anyone on the team can invoke it.

This is where Copilot stops being a generic tool and starts feeling like it actually read your contributing guide.

## ✎ Your First Moves in Phase 2

Don't try everything at once. Pick one:

1. **Create your first instruction file.** Open `.github/copilot-instructions.md` and write three conventions your team already follows. Nothing aspirational — just things you'd put in a code review comment. Use it for a week, then add more.
2. **Turn your best prompt into a prompt file.** Take a prompt you keep re-typing (test generation, doc drafting, code review) and save it as a `.github/prompts/` file. Share it with one teammate and see if they find it useful.
3. **Try the CLI for one recurring task.** Pick a command you always have to look up and use `gh copilot suggest` instead. If it works, alias it.

## The CLI Enters the Picture

Phase 2 is when most developers start using Copilot in the terminal. The trigger is usually repetition: you've typed the same git command with slightly different flags for the fifth time, and you realize Copilot can just generate it.

`gh copilot suggest` gives you shell commands from natural language. "Find all files modified in the last 24 hours larger than 10MB" becomes the right `find` command without you googling the flags. `gh copilot explain` goes the other direction: paste a gnarly command and get a plain-English breakdown.

The CLI isn't a replacement for the IDE experience. It's an extension. IDE for exploration and complex reasoning; CLI for speed, scripting, and automation. You'll bounce between them constantly.

---

| | |
|---|---|
| **Previous** | [← Topic 2: Phase 1 — Discover](02-phase-1-discover.md) |
| **Next** | [Topic 4: Copilot's Surfaces →](04-copilot-surfaces.md) |
