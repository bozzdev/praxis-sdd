# Spec: [FEATURE / PROJECT NAME]

**Project:** [PROJECT NAME]
**Feature branch:** [e.g., 001-core-auth]
**Author:** Craig Bosman
**Date:** [DATE]
**Status:** [DRAFT | REVIEWED | LOCKED]

---

## Overview

*What is this feature? 2-3 sentences maximum. Focus on the user problem being solved.*

---

## User Stories

*Write from the user's perspective. No implementation details here — that goes in the plan.*

### Story 1: [Short descriptive title]

**As a** [type of user]
**I want to** [goal / action]
**So that** [outcome / value]

**Acceptance criteria:**
- [ ] [Specific, testable condition]
- [ ] [Specific, testable condition]
- [ ] [Specific, testable condition]

**Edge cases to handle:**
- [What happens when X is missing / malformed / empty]
- [What happens at scale / concurrent access]

---

### Story 2: [Short descriptive title]

**As a** [type of user]
**I want to** [goal / action]
**So that** [outcome / value]

**Acceptance criteria:**
- [ ] [Specific, testable condition]
- [ ] [Specific, testable condition]

**Edge cases to handle:**
- [Edge case]

---

*[Repeat for each user story]*

---

## Functional Requirements

*Explicit statements of what the system must do. Traceable to user stories.*

| ID | Requirement | Story | Priority |
|----|-------------|-------|----------|
| F-01 | [System must do X] | Story 1 | Must |
| F-02 | [System must do Y] | Story 1 | Must |
| F-03 | [System should do Z] | Story 2 | Should |

---

## Non-Functional Requirements

| Requirement | Target | Notes |
|-------------|--------|-------|
| Response time | [e.g., < 500ms p95] | |
| Uptime | [e.g., 99.5%] | |
| Data retention | [e.g., Soft-delete, purge after 90 days] | |
| Authentication | [e.g., Magic link + session token] | |

---

## Explicitly Out of Scope

*List what this spec does NOT cover. Prevents scope creep.*

- [Thing that seems related but is not included]
- [Feature deferred to a later phase]

---

## Open Questions

*Questions that must be answered before the plan can be finalized.*

- [ ] [Question] — Owner: [Craig / Client / TBD]
- [ ] [Question] — Owner: [Craig / Client / TBD]

---

## Review & Acceptance Checklist

Run before locking this spec and moving to plan.

- [ ] All user stories have clear acceptance criteria
- [ ] Edge cases are named explicitly
- [ ] Out-of-scope items are listed
- [ ] Open questions are assigned to an owner
- [ ] Spec has been read by operator and approved for planning

**Approved for planning:** [ ] Yes — Date: [DATE]

---

*After approval, copy to `.specify/specs/[branch-name]/spec.md` and begin plan.*
