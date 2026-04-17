# Topic 5: Phase 3 — Re-envision

## Thinking Agentic-First

Phases 1 and 2 are about making your existing workflows faster. Phase 3 is different. It's about questioning whether those workflows should exist in their current form at all.

The question changes from "How can Copilot help with my workflow?" to **"What would this workflow look like if I designed it around agentic capabilities from the start?"**

## What Agentic-First Looks Like

Take a typical feature implementation workflow:

1. Read the ticket and understand requirements
2. Create a feature branch
3. Write the implementation
4. Write tests
5. Update documentation
6. Open a pull request
7. Address review feedback

In an agentic-first approach, you describe the feature to agent mode, point it at the ticket (via MCP integration with your project tracker), and let it scaffold the implementation, generate tests based on your team's patterns (defined in instruction files), and draft the PR description. One pass. You then review, adjust, and iterate.

You're not removed from the process. You're elevated from *doing* the mechanical work to *directing and reviewing* it. The judgment calls (architecture decisions, edge case handling, UX choices) are still yours. The boilerplate isn't.

## Extensibility: The Engine of Phase 3

Phase 3 doesn't work without extensibility. Out-of-the-box Copilot is helpful. Copilot tuned to your team, your codebase, and your tools is a different thing entirely.

**Custom Agents** are purpose-built conversational agents scoped to specific domains. A `@security` agent that reviews code against OWASP guidelines. A `@docs` agent that generates documentation from code changes in your team's format. A `@onboarding` agent that answers new hire questions using your internal wiki.

**MCP (Model Context Protocol)** connects Copilot to external data sources and tools. MCP servers are lightweight processes that Copilot communicates with over a standardized protocol. Many are open-source and community-built, so you can often find an existing server for the tool you want to connect rather than building from scratch. This is what lets Copilot *see* beyond your codebase:

- Connect to your issue tracker so Copilot can read tickets and understand sprint context.
- Connect to your monitoring system so Copilot can reference recent errors when debugging.
- Connect to your design system so Copilot can generate UI code that uses your actual components.

MCP turns Copilot from a tool that knows about programming in general into one that knows about *your systems*.

**Skills** are the built-in actions agent mode can take: running terminal commands, fetching web content, searching code. Combined with custom agents and MCP, they form the action layer that makes autonomous workflows possible.

## A Concrete Example

Say your team has a microservices architecture and standing up a new service is a recurring chore. Today it involves copying a template repo, updating configs, registering the service in your API gateway, adding monitoring dashboards, and updating the service catalog. Nobody enjoys it.

An agentic-first version: you build a custom agent that orchestrates the whole thing. It reads an instruction file defining your service template conventions. It connects via MCP to your infrastructure tooling. You say, "Create a new order-processing service that consumes events from the payments queue," and it scaffolds the project, configures the deployment pipeline, generates the initial event handlers based on your queue's schema, and opens a PR for review.

You didn't automate each step individually. You rethought the entire workflow as a single operation.

## ✎ Reflection: Sketch Your Own Agentic Workflow

Pick one workflow you or your team does at least weekly. Something with multiple steps, some waiting, some copy-paste, some context-switching. Write it down as a numbered list (like the feature implementation example above). Now ask:

1. Which steps are mechanical — things that follow a pattern and don't require real judgment?
2. Which steps require context from an external system (issue tracker, monitoring, docs)?
3. Which steps require *your* taste, opinion, or domain expertise?

Steps in category 1 are candidates for agent mode. Steps in category 2 tell you which MCP connections you'd need. Steps in category 3 are where you stay in the loop.

You don't have to build this tomorrow. But sketching it out changes how you see the workflow, and that shift in perspective is what Phase 3 is really about.

---

| | |
|---|---|
| **Previous** | [← Topic 4: Copilot's Surfaces](04-copilot-surfaces.md) |
| **Next** | [Topic 6: The IDE ↔ CLI Shift →](06-ide-cli-shift.md) |
