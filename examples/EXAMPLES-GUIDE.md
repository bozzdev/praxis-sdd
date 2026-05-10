# Examples

Real filled-in CLAUDE.md files from production tools built with this methodology. Each one demonstrates the WHAT / WHY / HOW pattern in practice.

These are not templates — they are working project specs that were used to build actual systems. Use them as reference for what a filled constitution looks like before you start a build.

---

## What's Here

### `github-sanitizer/`
A tool for safely preparing private production projects for public GitHub publication. Removes secrets, client data, and personal information while preserving architectural value. 5-phase workflow: discovery → sanitization → verification → documentation → manual review.

**Why it's useful as an example:** Shows how to spec a multi-phase automated workflow with explicit stop points and human approval gates — similar to the launcher pattern.

---

### `portfolio-generator/`
A system for creating impressive GitHub portfolios from production projects without exposing proprietary code, business logic, or competitive advantages. Architecture + Snippets approach: show thinking, not implementation.

**Why it's useful as an example:** Shows how to spec a content-generation tool with clear include/exclude rules and a multi-phase review workflow.

---

### `telegram-integration/`
Mobile-first development workflow integrating Telegram Bot with Claude Code. Enables on-the-fly approvals, progress monitoring, and decision-making from a phone during fragmented work blocks.

**Why it's useful as an example:** Shows how to spec an integration layer with async approval patterns, graceful degradation, and mobile-first design principles.

---

## How to Read These

Each CLAUDE.md follows the same structure:

- **WHAT** — what the project is, use cases, tech stack, directory structure
- **WHY** — purpose, design principles, problem being solved
- **HOW** — phases, Claude Code actions, commands, patterns

When starting a new project, copy this structure. Fill in your own WHAT/WHY/HOW. That's your constitution — the governing document Claude Code reads at the start of every session.

For larger or more complex projects, promote the constitution to `.specify/memory/constitution.md` and use the full phase launcher pattern from the templates.
