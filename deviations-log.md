# Deviations Log

**Project:** [PROJECT NAME]
**Purpose:** Running record of every deviation from the spec, plan, or locked decisions surfaced during execution. This is not a failure log — it is the evidence that the discipline is working.

A deviation caught and logged is better than a deviation silently accommodated.

---

## How to Use This File

When the investigation step surfaces a mismatch between the spec/plan and reality:

1. Stop execution
2. Add an entry below (newest at top)
3. Present options to the operator
4. Record the operator's decision
5. Proceed only after the operator approves a path forward

**Never** silently accommodate a deviation. Never proceed without an entry here.

---

## Active Deviations

*Deviations that are open and require resolution before the project can close.*

| ID | Phase | Description | Status | Resolution |
|----|-------|-------------|--------|------------|
| | | | | |

---

## Deviation Entries

*Full detail entries. Newest first.*

---

### DEV-[NNN] — [DATE]

**Phase:** [N] — [Phase name]
**Type:** [ ] Spec vs Reality | [ ] Plan vs Reality | [ ] Locked Decision Tension | [ ] Scope Drift

**What the spec/plan/decision said:**
[Verbatim or close paraphrase of what was specified]

**What execution found:**
[What was actually discovered during investigation]

**Impact:**
[What breaks or changes if this deviation is not addressed]

**Options presented to operator:**
- **A)** [Option and consequence]
- **B)** [Option and consequence]
- **C)** [Option and consequence]

**Operator decision:** Option [X] — [DATE]
**Rationale:** [Operator's reasoning, if provided]

**Resolution:**
[What was done, and whether the spec/plan/constitution was amended as a result]

**Status:** [ ] Open | [x] Resolved — [DATE]

---

*[Repeat entry format for each deviation]*

---

## Resolved Deviations Archive

*Deviations closed and resolved. Kept for audit purposes.*

| ID | Phase | Summary | Resolution | Closed |
|----|-------|---------|-----------|--------|
| | | | | |

---

## Notes on Deviation Types

**Spec vs Reality** — The spec described behavior that doesn't match the actual system or user need. May require a spec amendment before proceeding.

**Plan vs Reality** — The plan assumed a technical state (library version, API behavior, schema) that doesn't match what's deployed or available. Usually resolved by updating the plan.

**Locked Decision Tension** — Execution surfaced a constraint or requirement that conflicts with a locked architectural decision. Highest severity — requires explicit operator re-authorization of the locked decision or a formal amendment.

**Scope Drift** — Work expanded beyond what the current phase or spec defines. New scope goes into a new phase or a new spec, not silently into the current build.
