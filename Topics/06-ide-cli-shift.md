# Topic 6: The IDE ↔ CLI Shift

The relationship between IDE and CLI usage isn't a linear progression. It's a loop.

**Phase 1** is almost entirely IDE. That's where the buttons are, where Chat has a visual panel, where completions appear inline. Discoverable and low-friction.

**Phase 2** introduces the CLI. You start with small things, generating git commands, explaining error messages, and gradually use it for more: scripting repetitive tasks, piping Copilot's output into other tools, integrating it into CI scripts.

**Phase 3** blends both. IDE when you need spatial context: understanding code structure, reviewing diffs, exploring a new codebase. CLI when you need speed and composability: chaining commands, automating workflows, running things headlessly.

## ✎ Signals

**Move to the CLI when...**
- You're doing the same IDE interaction for the third time today
- The task is a one-liner you'd normally google
- You want to chain Copilot's output with other tools (pipes, scripts, CI)
- You're already in the terminal and switching to the IDE breaks your flow

**Come back to the IDE when...**
- You need to understand how code fits together across files
- You're reviewing a diff and want to ask questions about specific changes
- The task involves exploration, not execution
- You want agent mode to edit files and run commands for you

The most productive users don't pick a side. They switch based on the task, sometimes mid-workflow. Start an investigation in Chat, drop to the terminal to run a command Copilot suggested, jump back to the editor to apply the fix. It's messy and it works.

---

| | |
|---|---|
| **Previous** | [← Topic 5: Phase 3 — Re-envision](05-phase-3-re-envision.md) |
| **Next** | [Topic 7: Beyond Code →](07-beyond-code.md) |
