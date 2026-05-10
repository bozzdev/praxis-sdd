# Launchers

This directory holds per-phase execution launchers for the current project.

**To create a launcher for Phase N:**
1. Copy `.specify/templates/launcher-template.md` to this directory
2. Name it `phase-[N]-[short-name].md` (e.g., `phase-1-schema-setup.md`)
3. Fill in the phase-specific sections before starting execution
4. Run the investigation step first — no exceptions

**Naming convention:** `phase-[N]-[descriptive-name].md`

**Launcher lifecycle:**
- Created during task planning (before phase begins)
- Investigation report added during Step 1
- Operator approval recorded during Step 2
- Execution notes added during Step 3
- Reconciliation report added during Step 4
- Phase close approval recorded in Step 5

Launchers are the execution record for the project. Preserve them — they serve as the audit trail for what was investigated, decided, and built.
