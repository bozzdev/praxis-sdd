# Portfolio Generator — Architecture + Snippets Approach

## Project Overview (WHAT)

System for creating impressive GitHub portfolios from production projects WITHOUT exposing proprietary code, business logic, or competitive advantages. Shows architectural thinking and problem-solving skills while preserving intellectual property.

**Use Cases:**
- Converting production projects to portfolio pieces
- Creating case studies under NDA
- Demonstrating skills without full code exposure
- Interview preparation materials

**Philosophy:**
- **Show thinking, not implementation**
- **Prove you can architect, not that you can type**
- **Architecture > Code volume**
- **Results > Implementation details**

**Tech Stack:**
- Markdown (documentation)
- Mermaid (architecture diagrams)
- Draw.io / Excalidraw (optional visual diagrams)

**Output Directory Structure:**
```
project-portfolio/
├── README.md                    # Main portfolio piece
├── docs/
│   ├── architecture.md          # System architecture
│   ├── technical-decisions.md   # Why you chose X over Y
│   ├── case-study.md            # Problem → Solution → Results
│   └── challenges.md            # Technical challenges solved
├── examples/
│   ├── algorithm-pseudocode.md  # Logic, not implementation
│   ├── integration-pattern.md   # How systems connect (20 lines)
│   ├── error-handling.md        # Pattern example (20 lines)
│   └── state-management.md      # Architecture pattern (20 lines)
├── diagrams/
│   ├── architecture.png
│   ├── data-flow.png
│   └── workflow.png
└── LICENSE
```

---

## Project Purpose (WHY)

**The Problem:**
Developers need GitHub portfolios to get hired or win clients, but:
- NDAs prevent sharing client code
- Full code repos expose competitive advantages
- Proprietary algorithms are valuable IP
- Business logic shouldn't be public

**The Solution:**
Architecture + Snippets approach that shows:
- System design thinking
- Problem-solving approach
- Technical decision-making
- Results and impact

Without exposing implementation details.

**Design Principles:**
- **Minimum code, maximum insight** — 100 lines of snippets > 10,000 lines of code
- **Pseudocode over real code** — Show logic, not implementation
- **Architecture over implementation** — Diagrams tell the story
- **Results over features** — "Reduced latency 60%" > "Here's my cache code"
- **Preserve competitive advantage** — Your secret sauce stays secret

---

## What to Include vs. Exclude

### Always Include (Safe)

**Architecture & Design:**
- System architecture diagrams (high-level components only)
- Technology stack choices with rationale
- Integration points (which services talk to which)
- Data flow diagrams (what moves where)
- Deployment architecture

**Problem & Solution:**
- Problem statement (what you solved)
- Why it matters (business impact)
- Technical challenges faced and how you approached them
- Alternative solutions considered

**Technical Decisions:**
- Why you chose technology X over Y
- Trade-offs evaluated
- Architecture patterns used
- Design principles followed

**Results & Impact:**
- Performance metrics (latency reduced 60%)
- Time saved (8-10 hours/week)
- Business outcomes (increased revenue, reduced costs)
- Scale achieved (handles 1000 requests/sec)

**Code Patterns (Generic):**
- Error handling patterns (20 lines max)
- State management patterns (20 lines max)
- API integration patterns (20 lines max)
- Pseudocode for algorithms (concept only)

### Never Include (Proprietary)

**Business Logic:**
- Actual scoring or ranking algorithms
- Pricing or billing logic
- Business rules specific to the use case
- Proprietary heuristics or weights

**Implementation Details:**
- Complete workflow files (n8n JSON, etc.)
- Full API integration code
- Database schemas with real field names
- Actual SQL queries
- Complete class implementations

**Competitive Advantages:**
- The "secret sauce" (what makes the solution unique)
- Refined prompts (if AI-based)
- Optimized parameters or configurations
- Custom algorithms

**Sensitive Information:**
- API keys
- Client names (if under NDA)
- Real URLs or domains
- Infrastructure details (IPs, server configs)
- Cost or pricing information

---

## Portfolio Generation Workflow (HOW)

### Phase 1: Information Gathering

**Claude Code asks:**
1. Project name and one-line description?
2. What problem does it solve?
3. What's the tech stack?
4. What were the main technical challenges?
5. What results were achieved?
6. What should NOT be exposed? (competitive advantages, client data, proprietary logic)

**Operator provides brief answers. Claude Code does not proceed without answers to all six.**

---

### Phase 2: README Generation

**Claude Code creates draft README with:**
- Problem statement
- High-level solution description
- Mermaid architecture diagram
- Tech stack table with rationale
- Key technical decisions (challenge → options considered → choice → result)
- Results and impact metrics
- Links to docs/ and examples/
- Note on code availability (proprietary)

**STOP — show draft to operator. Do not write file until approved.**

---

### Phase 3: Architecture Documentation

**Claude Code creates `docs/architecture.md` with:**
- High-level design (diagram or description)
- Component breakdown (purpose, technology, interfaces)
- Data flow (numbered steps)
- Integration points (external services, method, data exchanged at high level)
- Design decisions (options considered, choice made, reasoning)

**STOP — show draft to operator. Do not write file until approved.**

---

### Phase 4: Code Examples (Pseudocode Only)

**Claude Code creates `examples/` files:**
- `algorithm-pseudocode.md` — logic concept only, no real implementation
- `integration-pattern.md` — how services connect, 20 lines max
- `error-handling.md` — pattern example, 20 lines max
- `state-management.md` — architecture pattern, 20 lines max

**Hard limit: no example file exceeds 30 lines of code. Pseudocode preferred over real code.**

**STOP after each file — show to operator before writing.**

---

### Phase 5: Case Study

**Claude Code creates `docs/case-study.md` with:**
- Role, timeline, team size
- The challenge (business terms, key constraints)
- The solution (high-level architecture and strategy)
- Technical challenges (problem → approach → outcome)
- Results (performance metrics, business impact)
- Skills demonstrated
- Key learnings

**STOP — show draft to operator. Do not write file until approved.**

---

### Phase 6: Final Review Checklist

**Before publishing:**

- [ ] No business logic exposed
- [ ] No complete algorithms
- [ ] No competitive advantages revealed
- [ ] No client-specific details (if NDA)
- [ ] No pricing or cost information
- [ ] Only high-level architecture shown
- [ ] Code snippets are < 30 lines each
- [ ] Pseudocode only (not real implementation)
- [ ] No database schemas with real fields
- [ ] No API endpoints with real paths
- [ ] No API keys
- [ ] No production URLs or IPs
- [ ] No real company names (if confidential)
- [ ] README is clear and complete
- [ ] Diagrams are readable
- [ ] Results and metrics included
- [ ] "Proprietary" notice included

**Sign-off:** [ ] Reviewed and approved — Date: ___

---

## File Editing Efficiency

- Generate files one at a time — README first, then docs, then examples
- Show each draft to operator before writing to disk
- Use `str_replace` for revision requests (not full file rewrites)
- Never batch-generate all files without approval gates between them

---

## Core Reminders

- **Less code, more thinking** — 100 lines of snippets > 10,000 lines of implementation
- **Results matter more** — "Reduced latency 60%" beats "Here's my cache code"
- **Architecture over implementation** — Show how systems connect, not how they work internally
- **Pseudocode is your friend** — Demonstrates logic without exposing IP
- **Manual review is non-negotiable** — Automated tools miss context-dependent exposure
