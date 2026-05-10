# Phase [N] Launcher: [PHASE NAME]

**Project:** [PROJECT NAME]
**Phase:** [N] of [TOTAL]
**Launcher version:** 1.0
**Date created:** [DATE]
**Operator:** Craig Bosman

---

## Purpose of This Phase

*What this phase produces. One sentence.*

---

## Deliverable

*The specific artifact, feature, or state change that exists when this phase is complete and approved.*

**Concrete completion criteria (all must be true):**
- [ ] [Specific verifiable condition]
- [ ] [Specific verifiable condition]
- [ ] [Specific verifiable condition]

---

## Locked Decisions Governing This Phase

*Copy relevant locked decisions from `constitution.md` and `locked-decisions.md` verbatim. These are hard constraints — the agent must flag any tension immediately rather than silently accommodate.*

- **[Decision name]:** [Verbatim decision statement]
- **[Decision name]:** [Verbatim decision statement]

---

## STEP 1: INVESTIGATION (required before any write)

**Do not touch any files until this step is complete and the operator has approved.**

The agent must:

1. Read the current state of all files relevant to this phase
2. Verify that assumptions in the plan match deployed reality
3. Check for any conflicts with locked decisions
4. Identify any pre-flight blockers (missing dependencies, schema drift, environment issues)
5. Produce an investigation report in the format below

### Investigation Report Template

```
INVESTIGATION REPORT — Phase [N]: [Phase Name]
Date: [DATE]

FILES REVIEWED:
- [file path] — [current state / relevant finding]
- [file path] — [current state / relevant finding]

PLAN vs REALITY:
- [Assumption in plan] → [What actually exists] → [Match / Mismatch]
- [Assumption in plan] → [What actually exists] → [Match / Mismatch]

LOCKED DECISIONS CHECK:
- [Decision] → [Compliant / Tension found]

PRE-FLIGHT BLOCKERS:
- [None] OR [Blocker: description — resolution required before proceeding]

DEVIATIONS FROM SPEC:
- [None] OR [Deviation: what spec says vs what reality shows — flagged for operator]

RECOMMENDED APPROACH:
[1-2 sentences on how to proceed given the above findings]

OPTIONS FOR OPERATOR (if blockers or deviations exist):
A) [Option A — what it means]
B) [Option B — what it means]
C) [Option C — what it means]
```

**HALT HERE.** Do not proceed to Step 2 until the operator has reviewed the investigation report and given explicit approval to proceed.

---

## STEP 2: OPERATOR APPROVAL

**Operator response required before execution:**

- [ ] Approved to proceed as planned
- [ ] Approved with modifications: [describe]
- [ ] Halted — reason: [describe]

**Operator sign-off:** [NAME] — [DATE]

---

## STEP 3: EXECUTION

*Only begin after Step 2 approval is recorded above.*

Execute tasks in the order listed. Complete and verify each task before starting the next. Do not batch tasks across boundaries.

### Task 1: [Name]

**What to do:** [Specific instruction]
**File(s):** `[path/to/file]`
**Completion check:** [How to verify this task is done]

---

### Task 2: [Name]

**What to do:** [Specific instruction]
**File(s):** `[path/to/file]`
**Completion check:** [How to verify this task is done]

---

*[Repeat for each task in this phase]*

---

## STEP 4: RECONCILIATION

After all tasks are complete:

1. Compare documented state (this launcher + spec + plan) against actual deployed state
2. Verify each completion criterion from the Deliverable section above
3. Run any phase-specific tests or checks listed below
4. Produce reconciliation report

### Phase-Specific Verification

- [ ] [Test or check specific to this phase]
- [ ] [Test or check specific to this phase]

### Reconciliation Report Template

```
RECONCILIATION REPORT — Phase [N]: [Phase Name]
Date: [DATE]

COMPLETION CRITERIA CHECK:
- [Criterion] → [Met / Not Met — reason if not met]
- [Criterion] → [Met / Not Met]

DOCUMENTED vs DEPLOYED:
- [What docs say] → [What is actually deployed] → [Match / Gap]

DEVIATIONS LOGGED:
- [None] OR [See deviations-log.md entry [DATE]]

OPEN ITEMS:
- [None] OR [Item that needs resolution in a future phase — trigger: X]

RECOMMENDATION:
[Proceed to Phase N+1] OR [Resolve [item] before proceeding]
```

---

## STEP 5: PHASE CLOSE APPROVAL

**Operator must explicitly approve phase close before the next phase begins.**

- [ ] Reconciliation report reviewed
- [ ] All completion criteria met (or deferred items logged with triggers)
- [ ] Deviations recorded if any
- [ ] Phase N+1 launcher assigned

**Phase [N] approved closed:** [NAME] — [DATE]

---

## Deviation Log Reference

Any deviations surfaced during this phase go in `deviations-log.md` with this phase number as the reference. Do not proceed past a deviation without logging it and receiving operator direction.

---

*This launcher is the execution authority for Phase [N]. Preserve it as the record of what was investigated, decided, and built.*
