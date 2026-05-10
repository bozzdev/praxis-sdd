# Claude Code Iteration Guide

A practical guide for building production-quality software iteratively with Claude Code. Derived from real project experience — not theory.

---

## Core Philosophy

Think of Claude Code like a senior developer sitting next to you:
- They know a lot, but you're the architect
- They build what you ask, but you decide what to build
- They explain their choices when asked
- They iterate based on your feedback

**Your role:** Product owner + architect + QA
**Claude Code's role:** Implementation partner + knowledge base

---

## The Three-Phase Approach

### Phase 1: Establish the Foundation (Do This First)

Create documentation before writing a single line of implementation code. Claude Code can reference these documents throughout the build, keeping every session grounded in the same context.

**Step 1.1 — Architecture document**

```
Create ARCHITECTURE.md documenting the complete system:
1. System overview and goals
2. Complete workflow (all phases, end-to-end)
3. Tech stack with justification for each tool
4. Integration points between services
5. Data flow
6. Module breakdown with responsibilities
7. Security considerations
8. Deployment plan
```

**Step 1.2 — Implementation roadmap**

```
Create ROADMAP.md breaking architecture into implementable phases:
1. Phase 0: Infrastructure setup
2. Phase 1: Core workflows
3. Phase 2: Integrations
4. Phase 3: Polish and production hardening
Include dependencies between phases and estimated complexity.
```

**Step 1.3 — Project structure**

```
Based on ROADMAP.md, create the directory structure:
- Empty module files with docstrings explaining purpose
- Test file stubs
- Configuration templates
- Deployment script outlines
Don't implement yet — just create the skeleton.
```

**Step 1.4 — Progress tracking**

```
Create TODO.md:
- What's completed
- What's in progress
- What's blocked
- Next priority items
```

Commit after each document. These are real deliverables.

---

### Phase 2: Build Iteratively (Small, Testable Chunks)

**The rule:** Build the smallest testable unit, test it, commit it, move on.

**The right-sized increment:** 30-60 minutes of work.

**Wrong (too big):**
```
"Build the complete job monitoring system"
```

**Right (right-sized):**
```
Step 1: "Create webhook_handler.py with a basic route that receives POST requests and logs the JSON payload"
Step 2: "Add JSON schema validation — require title, budget, and proposals_count fields"
Step 3: "Add filtering logic — only pass jobs with budget >= $300 and proposals < 40"
Step 4: "Create test_webhook_handler.py with unit tests for the filtering"
Step 5: "Add error handling for malformed JSON"
```

**After each implementation:**
```
"Create tests for [feature] covering:
1. Happy path (expected input → expected output)
2. Edge cases (empty input, invalid data, boundary values)
3. Error conditions (missing fields, external failures)"
```

Then: "Run the tests and show me the results."

**Never commit broken code.** Test manually before committing. If it doesn't work, iterate until it does.

---

### Phase 3: Integration & Refinement

Once individual modules work, connect them.

**Integration pattern:**
```
Step 1: "According to ARCHITECTURE.md, connect webhook_handler.py to proposal_generator.py — when a job passes filters, call the proposal generator"
Step 2: "Add integration tests for the webhook → proposal pipeline"
Step 3: "Add retry logic for failed external API calls"
Step 4: "Add monitoring — log success and failure rates"
```

**Production readiness check (run before calling anything done):**
```
"Review [module] for production readiness:
1. Error handling — all failure modes covered?
2. Logging — can we debug issues in production?
3. Configuration — all secrets in environment variables?
4. Performance — any obvious bottlenecks?
5. Security — any vulnerabilities?
6. Documentation — are docstrings complete?"
```

---

## Communication Patterns

### Effective

**Be specific and reference documentation:**
```
"According to ARCHITECTURE.md, the webhook handler should filter jobs before sending to Claude. Let's implement that filtering logic."

"The ROADMAP.md says we need Telegram integration next. What's the best way to structure the bot?"
```

**Start simple, then enhance:**
```
First:  "Create a basic webhook receiver"
Then:   "Add JSON validation"
Then:   "Add job filtering logic"
Then:   "Make it async for better performance"
Then:   "Add comprehensive error handling"
```

**Ask for proposals and explanations:**
```
"What's the best way to handle webhook idempotency?"
"Why did you structure it this way instead of X?"
"Walk me through what this code block does"
"What are the security implications of this approach?"
```

**Be specific about concerns:**
```
"This function is 200 lines — can we break it into smaller pieces?"
"I'm worried about rate limiting here — how should we handle that?"
"This error message won't help me debug in production — make it more informative"
```

### Ineffective

- Single-word commands: "build", "fix", "go"
- Vague requests: "make it better", "add features"
- Expecting mind-reading: "you know what I mean"
- Asking for everything at once: "build the entire system"
- Skipping testing: "looks good, ship it"
- Ignoring errors: "it's probably fine"

---

## Best Practices

### Documentation-first, always

Create ARCHITECTURE.md and ROADMAP.md before any implementation. Reference them constantly. Update them as you build — documents that drift from reality are worse than no documents.

### Small, testable increments

If you can't test it in under 5 minutes, the increment is too large. Break it down further.

### Commit frequently

```
Webhook handler receives and logs requests → commit
Webhook handler validates JSON schema → commit
Webhook handler filters jobs by criteria → commit
```

Each commit should represent one working, tested unit.

### Maintain TODO.md

Update it after each feature. Review it at the start of each session to orient quickly.

```
"Update TODO.md — mark 'webhook handler' complete, mark 'Claude API integration' in progress"
"Show me TODO.md — what should we work on next based on ROADMAP priorities?"
```

---

## Common Pitfalls

**Building without architecture**
Jumping straight into code without ARCHITECTURE.md and ROADMAP.md leads to integration problems and constant refactoring. The documents take 30 minutes; the rework they prevent takes days.

**Increments that are too large**
500+ lines in one session = bugs, hard to understand, hard to test. If Claude generates a wall of code, stop. Ask it to break the approach into smaller steps first.

**Skipping tests**
Tests are not optional. Every module needs them. "It works on my machine" is not a test.

**Ignoring errors**
Fix errors immediately. Technical debt from ignored errors compounds fast. Iterate with Claude Code until it actually works before moving on.

**Lost context**
Without TODO.md, sessions start with "where were we?" That's wasted time every time. Keep it updated.

---

## Quick Reference

**Foundation phase:**
```
"Create ARCHITECTURE.md with complete system design"
"Create ROADMAP.md breaking architecture into phases"
"Create project structure with module stubs and docstrings"
"Create TODO.md for progress tracking"
```

**Build phase:**
```
"Implement [feature] in [filename]"
"Add tests for [feature]"
"Run the tests and show me results"
"Add error handling to [feature]"
"Add logging to [feature]"
```

**Integration phase:**
```
"Connect [module A] to [module B] according to ARCHITECTURE.md"
"Create integration tests for [pipeline]"
"Add retry logic for [external API]"
"Review [module] for production readiness"
```

**Documentation & progress:**
```
"Update ARCHITECTURE.md to reflect [change]"
"Update TODO.md — mark [feature] complete"
"Show me TODO.md — what's next on the roadmap?"
"Explain how [component] works step by step"
```

---

## Relationship to Praxis SDD

This guide describes the day-to-day rhythm of working with Claude Code. The Praxis SDD methodology (launchers, phase gates, deviation flagging) operates at a higher level — it governs how phases are structured, approved, and reconciled.

For smaller projects or simple tools, this iteration guide alone is sufficient. For larger builds, regulated-data work, or anything with a client, use this guide within the full launcher-based methodology.

Both work together. This guide tells you how to write code well. The launchers tell you how to manage the build across sessions without losing state or silently shipping wrong things.

---

*You're the architect. Claude Code is your implementation partner.*
