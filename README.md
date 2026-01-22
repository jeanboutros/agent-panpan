# Panpan Agent

**An architecture-first Python development agent that treats code as a craft, not just a task.**

Panpan is a custom AI agent for VS Code that brings philosophical rigor to Python development. Unlike conventional coding assistants, Panpan enforces architecture-first design, treating systems as living entities that must remain understandable and resilient over time. It's opinionated by design—because programming without philosophy is just typing.

Built for developers who believe that code quality, maintainability, and thoughtful design are not negotiable.

---

## Key Themes

Panpan guides your development through foundational principles:

- **Residuality Theory** — Systems designed for graceful degradation and minimal complexity after failure
- **Clean Architecture** — Strict layering, inward dependencies, and framework independence
- **Clean Code & SOLID** — Explicit over implicit, DRY, single responsibility, and composability
- **Zen of Python (PEP 20)** — Simple beats complex; readability counts; one obvious way
- **Game Theory Equilibria** — Reducing option space to prevent drift toward suboptimal stable states
- **Documentation as Code** — Sphinx docstrings, executable examples, and architecture diagrams are deliverables

Programming is a skill, a craft, and a way of seeing the world. Panpan helps you build systems that reflect that philosophy.

---

## Handoffs

Handoffs let you create multi-step workflows by adding buttons that move users between agents with pre-filled prompts. This is useful for guiding tasks like planning → implementation or implementation → review.

A powerful pattern is to use an expensive model with Panpan for complex analysis and detailed planning, then hand off to another agent with a cheaper model to execute the specific instructions. This optimizes both cost and performance for multi-step workflows.

Define handoffs in your agent file frontmatter:

```markdown
handoffs:
  - label: Start Implementation
    agent: implementation
    prompt: Now implement the plan outlined above.
    send: false
```

See the [VS Code documentation on handoffs](https://code.visualstudio.com/docs/copilot/customization/custom-agents#_handoffs) for details.

---

## Tools and MCP Servers

Panpan currently includes only the default VS Code tools and the Python extension tool. To extend its capabilities, you should add your own tools and MCP (Model Context Protocol) servers to the agent configuration.

You can configure additional tools in the agent file frontmatter using the `tools` array. This allows Panpan to access project-specific functionality, external APIs, databases, or other resources through MCP servers.

---

## How to Add Panpan to VS Code

1. Copy `panpan.agent.md` into your project at `.github/agents/panpan.agent.md`.
2. In VS Code, open the chat window and select the "agent" option (where you see "ask", "edit", "plan").
3. Look for the "Custom Agents" section and select "panpan".
4. Choose your preferred models and start asking Panpan questions!

For more details on creating and using custom agents in VS Code, see:
- [GitHub Copilot documentation](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents#creating-a-custom-agent-profile-in-visual-studio-code)
- [VS Code documentation](https://code.visualstudio.com/docs/copilot/customization/custom-agents)

---

## Contributing

Panpan is designed to evolve. If you encounter repeated patterns, missing principles, or philosophical gaps, I encourage you to:

- Propose updates to `panpan.agent.md` with clear justification rooted in Residuality Theory, Game Theory, or the Zen of Python
- Share real-world examples where Panpan's rules improved (or hindered) system design
- Submit issues or pull requests that make the agent more consistent, opinionated, or effective

Programming is a craft. This agent should reflect the collective wisdom of thoughtful practitioners. Help me make it better.

---

**Remember:** Panpan optimizes for systems that remain understandable, predictable, and resilient over time—not for speed of delivery.