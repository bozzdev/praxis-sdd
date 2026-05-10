# Praxis Protocol — Spec-Driven Development Methodology

A production-tested methodology for building software with AI coding agents. Combines the pre-implementation articulation layer from Spec-Driven Development with a rigorous execution discipline derived from real production compliance work.

**Not a framework. Not a tutorial. A discipline.**

---

## What This Is

Most SDD toolkits focus on getting to code faster. This one focuses on not shipping wrong things — and catching drift before it becomes a production problem.

The methodology splits cleanly into two phases:

**Before you write code (spec-kit-inspired):**
- Constitution → Spec → Plan → Tasks
- Defines what you're building and why before any implementation decisions are locked

**While you write code (Praxis-derived):**
- Investigation-first launchers with explicit approval gates
- Locked decisions embedded per phase
- Codified deviation flagging — never silently accommodate
- Reconciliation loop after every commit
- Cross-artifact consistency verified at closure

The second phase is where most AI-assisted development falls apart. This toolkit makes the discipline explicit and repeatable.

---

## Repo Structure

```
.specify/
  memory/
    constitution.md       — Project governing principles + agent operating rules
  templates/
    spec-template.md      — Requirements and user stories
    plan-template.md      — Technical implementation plan
    tasks-template.md     — Phase-ordered task breakdown
    launcher-template.md  — Per-phase execution launcher (investigation-first)

CLAUDE.md                 — Token efficiency rules for Claude Code (copy to project root)

launchers/                — Populated per-phase as project executes
  phase-[N]-[name].md

deviations-log.md         — Running log of spec deviations flagged during execution
locked-decisions.md       — Architectural and design decisions locked against drift
consistency-matrix.md     — Cross-artifact consistency probes run at phase closure
```

---

## How to Start a Project

### 1. Copy CLAUDE.md to your project root
Token efficiency rules that Claude Code enforces strictly during every session.

### 2. Run constitution
Open `.specify/memory/constitution.md`, fill in the project-specific sections. This is your governing document — it defines what the agent must and must not do throughout the entire build.

### 3. Write the spec
Use `.specify/templates/spec-template.md`. Focus on **what** and **why** — not the tech stack. User stories and acceptance criteria only at this stage.

### 4. Write the plan
Use `.specify/templates/plan-template.md`. Now you introduce the tech stack. Map user stories to components. Identify dependencies. Name the risks.

### 5. Break into tasks
Use `.specify/templates/tasks-template.md`. Phase-ordered. Dependency-aware. Each task has a clear completion criterion.

### 6. Execute phase by phase using launchers
Copy `.specify/templates/launcher-template.md` to `launchers/phase-[N]-[name].md`. Fill in the phase-specific details. Run investigation step. Get approval. Execute. Reconcile. Log deviations.

### 7. Verify at closure
Run the consistency matrix (`consistency-matrix.md`) before calling any phase or project complete.

---

## Core Discipline Rules

These are not guidelines. They are invariants.

**Investigation before write.** Every phase begins with a read-and-verify step before any file is touched. Assumptions are checked against deployed reality. Findings are reported. Approval is received. Then execution begins.

**Locked decisions travel with launchers.** Architectural decisions are embedded verbatim in every launcher that depends on them. The agent is instructed to follow them and flag any deviation — not silently accommodate it.

**Deviation flagging is mandatory.** If execution surfaces a reality the spec didn't anticipate, that deviation is reported at investigation time — not after the fact, not silently accommodated, not worked around. The operator chooses how to proceed.

**Descriptive, not aspirational.** Documentation describes what is deployed, not what is intended. Every claim maps to real code or a documented deferral with an explicit trigger for resolution.

**Reconciliation after every commit.** After each commit, documented state is reconciled against deployed state. Gaps are never accepted as ongoing.

**Approval gates are hard stops.** No phase closes without explicit operator approval. The agent reports findings; the operator approves or redirects; the agent proceeds only after approval. Context switches between sessions do not bypass this.

---

## Proven In Production

This methodology was developed through Pawnprint's COPPA compliance implementation — 21 phases across two workplans, production-verified re-consent flows, eight processor DPAs, formal regulatory self-assessment, and end-to-end cross-artifact consistency verification. The execution discipline caught a Phase 3.5 spec-drift error that would have silently shipped incomplete compliance artifacts.

The discipline works because it's applied consistently across every phase, not selectively when things feel risky.

---

## Compatibility

Works with any AI coding agent that supports file-based context: Claude Code, Cursor, Copilot Workspace, Codex CLI, Gemini CLI. CLAUDE.md is Claude Code-specific; rename or adapt for other agents.

Compatible with spec-kit (`github/spec-kit`) — this repo's pre-implementation layer is designed to slot into spec-kit's command structure if you want the CLI scaffolding. The execution layer replaces spec-kit's default `/speckit.implement` behavior with the investigation-first launcher pattern.

---

*Praxis Protocol LLC — Craig Bosman*
