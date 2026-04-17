# Topic 2: Phase 1 — Discover

## Building the "Can Copilot Help?" Habit

Before every task, ask yourself: **"Can Copilot help with this?"**

Not "Can Copilot do this for me?" That sets the bar too high. Just: can it help? Can it give me a starting point, save me a search, generate something I'd refine anyway?

It sounds obvious. But most people only reach for Copilot when they're already writing code. They never think to ask it during a PR review, while drafting a commit message, when writing a test plan, or while trying to understand an unfamiliar codebase. I've watched experienced developers go months without realizing Copilot Chat can explain code — they thought it was just autocomplete. The habit of *asking* is what surfaces use cases you'd never discover otherwise.

## What This Looks Like in Practice

**Code completions** are where most people start. Copilot suggests the next line, the next block, sometimes an entire function. Accept with Tab, reject by keeping typing. Useful, but also the shallow end of the pool.

**Copilot Chat** is where Phase 1 gets interesting. Open the chat panel in your editor and start asking questions about your code. "What does this function do?" "Why is this test failing?" "Write a unit test for this method." Inline chat is even faster: highlight a block, hit the shortcut, ask a question right there in context.

The key insight in Phase 1 is that Copilot understands context. It can see your open file, your workspace, your selection. The more context it has, the better its answers. You don't need to explain your entire codebase. Just point it at the right files and ask clear questions.

## Phase 1 Pitfalls

**Blind trust** is the big one. Copilot generates plausible output, and beginners often accept suggestions without really reading them. Treat every suggestion like a pull request from a junior developer: probably useful, possibly wrong, always worth reviewing.

**Vague prompts** are the other trap. "Fix this code" gives Copilot almost nothing to work with. "This function throws a null reference exception when the input array is empty — add a guard clause" gives it what it needs to actually help.

## ✎ Try This Week

Pick one day and commit to asking "Can Copilot help?" before *every* task — not just coding. PR reviews, email drafts, debugging sessions, meeting prep, writing docs. Keep a scratch note of what you tried and what surprised you. Most people find at least two or three use cases they'd never considered. That's the habit taking root.

---

| | |
|---|---|
| **Previous** | [← Topic 1: Introduction](01-introduction.md) |
| **Next** | [Topic 3: Phase 2 — Refine →](03-phase-2-refine.md) |
