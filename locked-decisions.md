# Locked Decisions

**Project:** [PROJECT NAME]
**Purpose:** Central record of architectural and design decisions that are fixed for this project. Referenced by the constitution and embedded verbatim in phase launchers.

Changing a locked decision requires: a deviation log entry, a reason, and explicit operator approval. The decision is then amended here, not deleted — old versions are preserved.

---

## How to Use This File

1. Log decisions here as they are made during planning
2. Copy relevant decisions verbatim into each phase launcher that depends on them
3. If execution surfaces a conflict with a locked decision, log it in `deviations-log.md` immediately — do not proceed
4. If a decision must change, add an amendment entry below (do not overwrite the original)

---

## Active Locked Decisions

| ID | Decision | Rationale | Phase | Locked |
|----|----------|-----------|-------|--------|
| LD-001 | [Decision statement] | [Why] | [Phase that first requires it] | [DATE] |
| LD-002 | [Decision statement] | [Why] | [Phase] | [DATE] |

---

## Decision Detail Entries

*Full context for each decision. These are what get embedded in launchers.*

---

### LD-001 — [DATE]

**Decision:**
[Full statement of what was decided, written precisely enough to detect a violation]

**Rationale:**
[Why this decision was made — the reasoning that future phases should honor]

**Implications:**
- [What this allows]
- [What this prohibits]

**First required by:** Phase [N]
**Affected phases:** [N, N+1, ...]

**Amendment history:**
- [None] OR [DATE: amended because X — see DEV-NNN in deviations log]

---

### LD-002 — [DATE]

**Decision:**
[Full statement]

**Rationale:**
[Why]

**Implications:**
- [Allows]
- [Prohibits]

**First required by:** Phase [N]
**Affected phases:** [N, ...]

**Amendment history:**
- [None]

---

*[Repeat for each locked decision]*

---

## Common Locked Decisions for Reference

*Examples from Praxis Protocol production projects. Use as starting points.*

**Append-only audit records**
No UPDATE or DELETE statements may target audit, consent, or event log tables in production code. All corrections are new rows. Rationale: auditability, regulatory defensibility.

**Force-dynamic on all runtime API routes**
All API routes that call external services or read live data must use `export const dynamic = 'force-dynamic'`. Rationale: prevents stale cached responses from build time.

**ARV/MAO calculations in Python, not prompts**
Numeric financial calculations run in Python code, not inside LLM prompts. Rationale: prevents numeric drift from model outputs.

**Exact npm/pip version pinning**
All dependencies pinned to exact versions in package.json / requirements.txt. No `^` or `~` ranges. Rationale: reproducible builds, security audit traceability.

**No AI tool disclosure to clients**
Client-facing communications do not reference AI tools used in development. Rationale: clients care about results, not tooling.
