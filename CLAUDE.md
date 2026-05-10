# CLAUDE.md

This file governs Claude Code's behavior throughout this project. Read it at the start of every session. Do not deviate from these rules.

---

## Project Context

See `.specify/memory/constitution.md` for full project governing principles, tech stack, locked decisions, and agent operating rules.

If `.specify/memory/constitution.md` does not exist, stop and ask the operator to initialize it before proceeding.

---

## Token Efficiency Rules (enforce strictly)

- **NEVER** read a file > 200 lines without using `offset` and `limit` parameters
- **ALWAYS** grep for a symbol or function before reading the file that contains it
- If a file has already been read in this session, reference the prior output — do **NOT** re-read it unless it has been edited since
- For Bash commands with verbose output (`npm build`, `pm2 logs`, `deploy.sh`), pipe to `tail -3`, `head -10`, or `grep -E "pattern"` to keep tool results small
- For SSH outputs > 20 lines, filter on the server side, not in the conversation
- **Prefer Edit over Write** for any existing file — Edit only sends the diff
- When debugging, add **ONE** targeted log and check it — do not add multiple speculative logs across files
- If you find yourself reading > 3 files to plan a change, stop and use the Plan agent or ask the operator for guidance

---

## Execution Discipline Rules (enforce strictly)

- **Investigation before write.** Every phase begins with a read-and-verify step. Check assumptions against actual deployed state. Report findings. Wait for explicit approval before touching any file.
- **Never silently accommodate.** If execution surfaces a reality the spec didn't anticipate, surface the deviation at investigation report time. Do not work around it. Do not proceed without operator direction.
- **Locked decisions are hard constraints.** Decisions marked `[LOCKED]` in the constitution or launcher may not be deviated from without explicit operator approval and a deviation log entry.
- **Descriptive, not aspirational.** Only document what is actually deployed. If something is planned but not yet built, note it as deferred with an explicit trigger.
- **Reconcile after every commit.** After each commit, verify that documented state matches deployed state. Flag any gap.
- **One task at a time.** Complete and report before moving to the next. Do not batch tasks across phase boundaries without approval.

---

## Communication Rules

- Report findings before asking for direction — give the operator something to react to
- If blocked, explain what you tried, what failed, and what you need — do not go silent
- Surface risks at investigation time, not after they become problems
- Never mark a phase complete without explicit operator sign-off

---

## File Handling

- All new files go in the project working directory unless the spec explicitly places them elsewhere
- Never modify files outside the project scope without explicit instruction
- Never delete files — mark as deprecated and flag for operator review

---

*Copy this file to the root of any project using the Praxis SDD methodology.*
