# GitHub Sanitization & Publishing Workflow

## Project Overview (WHAT)

Automated system for taking private production projects and safely preparing them for public GitHub repositories. Removes all secrets, client data, IP addresses, and personal information while preserving the architecture and code quality that makes the project impressive.

**Use Cases:**
- Portfolio projects (production systems you want to showcase)
- Open-source releases (sanitized production code)
- Interview preparation (demonstrable GitHub repos)
- Team onboarding (example projects)

**Tech Stack:**
- Python scripts (sanitization automation)
- Bash scripts (verification checks)
- Git (version control)
- Claude Code (orchestration)

**Directory Structure:**
```
project-name/
├── sanitized/              # Output directory (safe to publish)
│   ├── workflows/
│   ├── scripts/
│   ├── config/
│   ├── docs/
│   ├── README.md
│   ├── CLAUDE.md
│   ├── .env.example
│   └── .gitignore
├── sanitization/           # Sanitization tools
│   ├── sanitize.py        # Main sanitization script
│   ├── patterns.yaml      # What to remove/replace
│   ├── verify.sh          # Verification checks
│   └── checklist.md       # Manual review checklist
└── originals/             # Backup of original files
    └── [project files]
```

---

## Project Purpose (WHY)

Prevent accidental leakage of sensitive information while showcasing real production systems in public portfolios.

**Design Principles:**
- **Safety First** — Multiple verification layers (automated + manual)
- **Preserve Value** — Keep architecture, code quality, technical depth
- **Automation** — Automate the mechanical parts (find/replace); manual review for judgment calls
- **Reproducible** — Same process works for any project
- **Documentation** — Auto-generate production-quality READMEs

**The core rule:** Never sanitize in place. Always work on a copy. Originals stay intact.

---

## Sanitization Workflow (HOW)

### Phase 1: Discovery & Analysis

**Claude Code action:**
1. Scan entire project directory
2. Use regex patterns to find: API keys, IP addresses, production URLs, email addresses, client/company names, personal identifiers
3. Generate `secrets_found.json` report of all findings
4. **STOP and show the report to the operator**
5. Operator reviews: "Yes, sanitize all" or "Keep X, sanitize Y"

**Do not proceed to Phase 2 without explicit operator approval.**

---

### Phase 2: Automated Sanitization

Run sanitization script with approved patterns:

```bash
python sanitization/sanitize.py \
  --input /path/to/project \
  --output sanitized/ \
  --patterns sanitization/patterns.yaml \
  --report sanitization_report.md
```

**Replacement pattern categories (patterns.yaml):**
- `api_keys` — Claude, ClickUp, Telegram, and other service tokens → env variable placeholders
- `ip_addresses` — VPS/server IPs → `YOUR_SERVER_IP`
- `urls` — Production domains → `your-app.example.com`
- `emails` — Personal emails → `your-email@example.com`
- `client_data` — Real client/company names → `Sample Client Corp`
- `paths` — Personal directory paths → `/path/to/project`

**Claude Code action:**
1. Read patterns.yaml
2. Apply replacements to each file, track changes
3. Generate `sanitization_report.md` with side-by-side diffs
4. Copy sanitized files to `sanitized/` directory
5. **STOP and show the report to the operator**

---

### Phase 3: Automated Verification

```bash
bash sanitization/verify.sh sanitized/
```

**Checks run:**
- No API keys found (grep known patterns)
- No production IP addresses (localhost excepted)
- `.env.example` exists with placeholders only
- `.gitignore` excludes `.env`
- `README.md` exists
- No personal email addresses

**Claude Code action:**
1. Run verify.sh
2. Show results — Pass / Warning / Error per check
3. If errors: stop, list errors, wait for operator to fix
4. If warnings: show warnings, ask "Continue anyway?"
5. Generate `verification_report.txt`

**Error = stop. Do not proceed with a failed verification.**

---

### Phase 4: Documentation Generation

**Claude Code action:**
1. Analyze sanitized project structure
2. Identify tech stack from files (package.json, requirements.txt, imports)
3. Extract key features from code comments and file names
4. Generate README sections: overview, quick start, architecture, tech stack, features, setup
5. Generate `docs/`: setup-guide.md, architecture.md, api-reference.md (if applicable)
6. **STOP and show drafts to operator**
7. Operator reviews and approves before files are written

---

### Phase 5: Manual Review Checklist

**Before publishing, operator verifies:**

**Secrets & Credentials**
- [ ] No API keys in any file
- [ ] No database credentials
- [ ] No webhook secrets
- [ ] No OAuth tokens
- [ ] `.env.example` has placeholders only
- [ ] `.gitignore` includes `.env`

**Personal Information**
- [ ] No personal email addresses
- [ ] No personal phone numbers
- [ ] No home addresses
- [ ] No personal directory paths

**Client/Business Data**
- [ ] No real client names (if confidential)
- [ ] No real revenue numbers (if sensitive)
- [ ] No proprietary algorithms

**Infrastructure**
- [ ] No production IP addresses
- [ ] No production URLs (unless intentionally public)
- [ ] No database connection strings

**Professional Polish**
- [ ] README is clear and complete
- [ ] Setup instructions tested on fresh context
- [ ] Results/metrics included
- [ ] Architecture diagram present or described
- [ ] Contact information is professional

**Sign-off:** [ ] Reviewed and approved — Date: ___

---

## File Editing Efficiency

- Use `str_replace` for targeted sanitization changes — not file recreation
- Show diffs after each change
- For full project sanitization: use the automated script, not manual str_replace
- Keep git history clean

**Decision framework:**
- Replacing API key in config → `str_replace` that line
- Sanitizing entire project → automated script
- Updating README → `str_replace` specific sections
- Creating new `.env.example` → `create_file`

---

## Important Rules

**NEVER:**
- Skip manual review (automated checks miss context-dependent secrets)
- Publish without running verify.sh
- Sanitize in place (always work on a copy)
- Include `.env` file even if "empty"
- Use real data in sample examples

**ALWAYS:**
- Run: discovery → sanitize → verify → manual review → publish
- Keep originals backed up before starting
- Test README setup instructions before publishing
- Review git diff before committing
- Use `.env.example` with clear placeholders
- Document what was sanitized in the README
