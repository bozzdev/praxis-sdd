# Cross-Artifact Consistency Matrix

**Project:** [PROJECT NAME]
**Purpose:** Verify that all project artifacts agree on the same operational facts before calling a phase or project complete. Catches documentation drift before it becomes a compliance or maintenance problem.

Run this at the end of major phases and always at project closure.

The standard: **15-of-15 consistency probes passing, 10-of-10 operational reality probes passing** before closure is declared.

---

## How to Run

For each probe below:
1. Check the stated artifact(s)
2. Verify the claim against deployed reality or other artifacts
3. Mark Pass, Fail, or N/A
4. For any Fail: log in `deviations-log.md` and resolve before closing

Do not mark a project complete with open Fail entries.

---

## Section 1: Constitution vs Deployed State

*Does the constitution accurately describe what is actually built?*

| # | Probe | Check Against | Result | Notes |
|---|-------|---------------|--------|-------|
| C-01 | Tech stack in constitution matches actual dependencies | `package.json` / `requirements.txt` | [ ] Pass / Fail / N/A | |
| C-02 | Architecture pattern matches actual deployment structure | Deployed infrastructure | [ ] Pass / Fail / N/A | |
| C-03 | All locked decisions in constitution are honored in code | Codebase review | [ ] Pass / Fail / N/A | |
| C-04 | Out-of-scope items from constitution are absent from codebase | Codebase review | [ ] Pass / Fail / N/A | |
| C-05 | Open questions from constitution are resolved or documented with triggers | Constitution section 8 | [ ] Pass / Fail / N/A | |

---

## Section 2: Spec vs Plan vs Implementation

*Do the spec, plan, and code agree on what was built?*

| # | Probe | Check Against | Result | Notes |
|---|-------|---------------|--------|-------|
| S-01 | Every user story in spec maps to at least one component in plan | Plan component breakdown | [ ] Pass / Fail / N/A | |
| S-02 | Every functional requirement in spec is implemented and verifiable | Codebase + tests | [ ] Pass / Fail / N/A | |
| S-03 | Database schema in plan matches actual schema | Migration files / `\d tablename` | [ ] Pass / Fail / N/A | |
| S-04 | API endpoints in plan match actual routes | Route files | [ ] Pass / Fail / N/A | |
| S-05 | Out-of-scope items in spec are absent from plan and code | Plan + codebase | [ ] Pass / Fail / N/A | |

---

## Section 3: Tasks vs Completion vs Deviations

*Does the task completion record match what was actually built?*

| # | Probe | Check Against | Result | Notes |
|---|-------|---------------|--------|-------|
| T-01 | All tasks marked `[x]` have a verifiable artifact in codebase | `tasks.md` vs codebase | [ ] Pass / Fail / N/A | |
| T-02 | No tasks marked `[x]` that were actually deferred or skipped | `tasks.md` vs deviations log | [ ] Pass / Fail / N/A | |
| T-03 | All deviations in deviations log are resolved or have documented triggers | `deviations-log.md` | [ ] Pass / Fail / N/A | |
| T-04 | All phase close approvals are recorded in launchers | `launchers/` | [ ] Pass / Fail / N/A | |
| T-05 | Locked decisions log reflects final state (no silent changes) | `locked-decisions.md` vs code | [ ] Pass / Fail / N/A | |

---

## Section 4: Operational Reality Probes

*Does the deployed system actually behave as documented?*

Run these against the live or staging environment, not just by reading code.

| # | Probe | How to Verify | Result | Notes |
|---|-------|---------------|--------|-------|
| O-01 | Core user flow works end-to-end | Manual test or automated test run | [ ] Pass / Fail / N/A | |
| O-02 | Error states are handled gracefully (not 500s or uncaught exceptions) | Trigger known error conditions | [ ] Pass / Fail / N/A | |
| O-03 | Environment variables are externalized (no hardcoded secrets) | Grep for known secret patterns | [ ] Pass / Fail / N/A | |
| O-04 | Dependencies match pinned versions (no drift since lockfile) | `npm ci` / `pip install --dry-run` | [ ] Pass / Fail / N/A | |
| O-05 | Monitoring / logging captures key events | Trigger an event, check logs | [ ] Pass / Fail / N/A | |
| O-06 | Auth gates work (unauthorized requests are rejected) | Attempt unauthenticated access | [ ] Pass / Fail / N/A | |
| O-07 | Data persists correctly (write → read → match) | Create a record, retrieve it | [ ] Pass / Fail / N/A | |
| O-08 | No test/debug code in production paths | Grep for `console.log`, `debugger`, `TODO` in critical paths | [ ] Pass / Fail / N/A | |
| O-09 | All third-party integrations are live (not mocked) | Trigger each integration | [ ] Pass / Fail / N/A | |
| O-10 | Project README / handoff doc describes actual deployed state | Compare README to reality | [ ] Pass / Fail / N/A | |

---

## Summary

**Consistency probes:** [N] Pass / [N] Fail / [N] N/A out of 15
**Operational probes:** [N] Pass / [N] Fail / [N] N/A out of 10

**Open Fail entries:** [None] OR [List with deviations log references]

**Closure approved:** [ ] Yes — all Fail entries resolved or documented
**Approved by:** [NAME] — [DATE]

---

## Notes on Failure Handling

**Fail on consistency probe:** Log in `deviations-log.md`. Either fix the code to match documentation, or fix the documentation to match code — but never accept the gap as ongoing.

**Fail on operational probe:** This is a ship-blocker unless explicitly deferred. Log in `deviations-log.md` with the trigger condition for resolution.

**N/A:** Only mark N/A if the probe genuinely does not apply to this project type. Document why in the Notes column.
