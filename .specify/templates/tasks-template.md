# Tasks: [FEATURE / PROJECT NAME]

**Project:** [PROJECT NAME]
**Plan:** `.specify/specs/[branch]/plan.md`
**Generated:** [DATE]
**Status:** [ACTIVE | COMPLETE]

---

## How to Execute

1. Work phase by phase — do not start Phase N+1 until Phase N is approved
2. Copy `launcher-template.md` to `launchers/phase-[N]-[name].md` before starting each phase
3. Run the investigation step in the launcher before touching any files
4. Mark tasks `[x]` only after the deliverable is verified, not when code is written
5. Log any deviations in `deviations-log.md` before proceeding past them

---

## Phase 1: [Name]

**Deliverable:** [What the operator can verify when this phase is done]
**Launcher:** `launchers/phase-1-[name].md`
**Depends on:** Nothing

### Tasks

- [ ] `[P]` [Task that can run in parallel — mark with P]
- [ ] [Task that must run sequentially]
- [ ] [Task]
  - File: `[path/to/file.ts]`
  - Acceptance: [How to verify this specific task is done]
- [ ] [Task]
  - File: `[path/to/file.ts]`
  - Acceptance: [How to verify]

**Phase 1 checkpoint:**
- [ ] [Verify the deliverable works end-to-end]
- [ ] Operator approves Phase 1 before Phase 2 begins

---

## Phase 2: [Name]

**Deliverable:** [What the operator can verify when this phase is done]
**Launcher:** `launchers/phase-2-[name].md`
**Depends on:** Phase 1 approved

### Tasks

- [ ] [Task]
  - File: `[path/to/file.ts]`
  - Acceptance: [How to verify]
- [ ] [Task]
  - File: `[path/to/file.ts]`
  - Acceptance: [How to verify]

**Phase 2 checkpoint:**
- [ ] [Verify the deliverable works end-to-end]
- [ ] Reconcile documented state against deployed state
- [ ] Operator approves Phase 2 before Phase 3 begins

---

*[Repeat for each phase]*

---

## Completion Checklist

Run before calling the project or feature complete.

- [ ] All phase tasks marked complete
- [ ] All phase checkpoints passed
- [ ] Cross-artifact consistency matrix run (`consistency-matrix.md`)
- [ ] Deviations log reviewed — all open items resolved or documented with triggers
- [ ] Locked decisions log reflects final state
- [ ] Documented state matches deployed state
- [ ] Operator final sign-off

**Project complete:** [ ] Yes — Date: [DATE]

---

## Task Notation Reference

| Marker | Meaning |
|--------|---------|
| `[ ]` | Not started |
| `[x]` | Complete and verified |
| `[~]` | In progress |
| `[!]` | Blocked — see deviations log |
| `[P]` | Can run in parallel with other `[P]` tasks |
| `[D]` | Deferred — see deviations log for trigger |
