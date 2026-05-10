# Plan: [FEATURE / PROJECT NAME]

**Project:** [PROJECT NAME]
**Spec:** `.specify/specs/[branch]/spec.md`
**Author:** Craig Bosman
**Date:** [DATE]
**Status:** [DRAFT | REVIEWED | LOCKED]

---

## Tech Stack (confirm against constitution)

*Confirm this plan uses the stack locked in `.specify/memory/constitution.md`. Any deviation requires an amendment.*

- Backend: [confirm]
- Frontend: [confirm]
- Database: [confirm]
- Key libraries: [list with pinned versions]
- External services: [list]

---

## Architecture Overview

*How does the system fit together? A diagram or clear prose description. No code yet.*

```
[ASCII diagram or prose description of component relationships]
```

**Key data flows:**
1. [User action → what happens → what's returned]
2. [Background process → trigger → outcome]

---

## Component Breakdown

*Map each user story from the spec to the components that implement it.*

### Component 1: [Name]

**Implements:** Story [N], Requirement F-0X
**Responsibility:** [What this component owns]
**Dependencies:** [What it needs from other components]
**Files:** [Where this lives in the project structure]

---

### Component 2: [Name]

**Implements:** Story [N], Requirement F-0X
**Responsibility:** [What this component owns]
**Dependencies:** [What it needs from other components]
**Files:** [Where this lives in the project structure]

---

*[Repeat for each component]*

---

## Database Schema

*Table definitions with column names and types. Lock field names here — changes after this require a deviation log entry.*

```sql
-- [Table name]
CREATE TABLE [name] (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  [field]     [TYPE] NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## API Endpoints

| Method | Path | Auth | Request | Response | Notes |
|--------|------|------|---------|----------|-------|
| POST | /api/[resource] | [Yes/No] | `{field: type}` | `{field: type}` | |
| GET | /api/[resource]/:id | [Yes/No] | — | `{field: type}` | |

---

## Phase Breakdown

*How this plan maps to execution phases. Each phase produces a testable deliverable.*

| Phase | Name | Deliverable | Depends On | Estimated Effort |
|-------|------|-------------|------------|-----------------|
| 1 | [Name] | [Testable deliverable] | — | [hours] |
| 2 | [Name] | [Testable deliverable] | Phase 1 | [hours] |
| 3 | [Name] | [Testable deliverable] | Phase 2 | [hours] |

---

## Risk Register

*Known risks before execution begins. Mitigation strategies named here.*

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| [e.g., Third-party API rate limits hit during testing] | Medium | Medium | [Cache aggressively, use mock during dev] |
| [e.g., Schema change required mid-build] | Low | High | [Lock schema in phase 1, full migration before phase 2] |

---

## Research Notes

*Things that needed investigation before planning. Reference for future sessions.*

- [Finding about a library version, API behavior, etc.]
- [Link to relevant docs or discovered constraint]

---

## Plan Review Checklist

Run before locking this plan and generating tasks.

- [ ] Stack confirmed against constitution
- [ ] All spec requirements mapped to components
- [ ] Schema is locked (no guessed field names)
- [ ] Phase breakdown produces testable deliverables at each step
- [ ] Risks identified with mitigations
- [ ] No over-engineered components (each component has a reason to exist)
- [ ] Plan reviewed and approved by operator

**Approved for task generation:** [ ] Yes — Date: [DATE]

---

*After approval, use the tasks template to break phases into executable tasks.*
