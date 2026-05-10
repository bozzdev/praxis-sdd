# Project Constitution

**Project:** [PROJECT NAME]
**Operator:** Craig Bosman / Praxis Protocol LLC
**Version:** 1.0
**Date:** [DATE]
**Status:** [DRAFT | ACTIVE | SUPERSEDED]

---

## 1. Purpose & Problem Statement

*What problem does this project solve? Who has it? Why does it matter to solve it now?*

[Write 2-4 sentences. Be specific. No marketing language.]

---

## 2. Success Definition

*What does done look like? How will you know this project succeeded?*

**Minimum success (must achieve):**
- [ ] [Specific, verifiable outcome]
- [ ] [Specific, verifiable outcome]

**Full success (target):**
- [ ] [Specific, verifiable outcome]
- [ ] [Specific, verifiable outcome]

**Out of scope (explicitly excluded):**
- [Thing that might seem related but is not in this build]
- [Thing that might seem related but is not in this build]

---

## 3. Tech Stack & Architecture

*Lock the stack here. Changes require a deviation log entry and operator approval.*

**Core stack:**
- Backend:
- Frontend:
- Database:
- Hosting:
- AI/LLM:
- Key integrations:

**Architecture pattern:** [serverless / monolith / microservices / etc.]

**Deployment target:** [Railway / DigitalOcean / Vercel / AWS / etc.]

---

## 4. Locked Decisions

*Architectural decisions that are fixed for this project. Do not deviate without explicit approval and a log entry.*

| Decision | Rationale | Locked By |
|----------|-----------|-----------|
| [e.g., PostgreSQL over SQLite] | [Why] | [Date / context] |
| [e.g., No client-side state management library] | [Why] | [Date / context] |
| [e.g., All runtime API routes force-dynamic] | [Why] | [Date / context] |

---

## 5. Production Standards (non-negotiable)

These apply to every line of code shipped in this project.

- **Error handling:** Try/catch on all external calls. Graceful degradation — no silent failures, no unhandled promise rejections.
- **No hardcoded values:** All config in environment variables. Never commit secrets.
- **Edge cases tested:** Unhappy paths, malformed inputs, rate limits, concurrent access.
- **Zero data loss architecture:** Append-only for audit/consent records where applicable.
- **Monitoring:** Log key events. Know when things break before users do.
- **Descriptive documentation:** Only document what is actually deployed. Deferred items noted with explicit triggers.

---

## 6. Agent Operating Rules

Rules the AI coding agent (Claude Code) must follow throughout this project.

- Read CLAUDE.md at the start of every session
- Investigation before write — verify assumptions against deployed state before touching files
- Surface deviations at investigation time — never silently accommodate
- One task at a time — complete and report before proceeding
- Locked decisions in Section 4 are hard constraints — flag any tension immediately
- Prefer Edit over Write for existing files
- Never mark a phase complete without explicit operator sign-off

---

## 7. Workplan Overview

*High-level phase structure. Detailed launchers live in `/launchers/`.*

| Phase | Name | Deliverable | Status |
|-------|------|-------------|--------|
| 1 | [Name] | [What's produced] | [ ] |
| 2 | [Name] | [What's produced] | [ ] |
| 3 | [Name] | [What's produced] | [ ] |
| N | [Name] | [What's produced] | [ ] |

---

## 8. Open Questions & Deferred Items

*Things that need resolution before or during the build. Close these before starting affected phases.*

| Item | Blocker for | Owner | Status |
|------|-------------|-------|--------|
| [Question or unresolved decision] | [Phase N] | [Craig / Client / TBD] | [ ] |

---

## 9. Amendments

*Log changes to this constitution here. Do not edit sections 3 or 4 without an amendment entry.*

| Date | Section | Change | Reason |
|------|---------|--------|--------|
| | | | |

---

*This constitution is the governing document for this project. All phase launchers reference it. All locked decisions originate here.*
