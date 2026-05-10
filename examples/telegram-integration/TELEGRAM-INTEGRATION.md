# Claude Code + Telegram Integration

## Project Overview (WHAT)

Mobile-first development workflow that integrates Telegram Bot with Claude Code, enabling on-the-fly approvals, decision-making, and progress monitoring from a phone during fragmented work blocks.

**Use Cases:**
- Approve file changes while away from desk
- Make architectural decisions from phone
- Monitor long-running tasks (sanitization, testing, deployment)
- Review code or content before Claude writes it to disk
- Emergency notifications for build failures
- Quick yes/no decisions without context-switching to desktop

**Philosophy:**
- **Mobile-first** — Don't block on desktop access
- **Async-friendly** — Claude works, operator approves when available
- **Context-preserving** — Telegram messages include enough detail to decide without switching to desktop
- **Low-friction** — One tap to approve, minimal typing to modify

**Tech Stack:**
- Telegram Bot API (can reuse existing bot)
- Claude Code (bash_tool for Telegram API calls)
- Shell scripts for send/receive
- State management via JSON files

**Directory Structure:**
```
project-with-telegram/
├── CLAUDE.md                    # This file
├── .telegram/
│   ├── send_message.sh         # Send notification to Telegram
│   ├── wait_for_approval.sh    # Poll for user response
│   ├── pending_approvals.json  # Track pending decisions
│   └── config.sh               # Bot token, chat ID (loads from .env)
└── [project files]
```

---

## Project Purpose (WHY)

Enable productive development work during fragmented time blocks — homeschooling, commuting, meetings, any time where desktop access is unavailable but decisions can still be made on a phone.

**Real Scenario: Long-Running Task Monitoring**
```
You start a project sanitization at 10:30 AM.
Claude begins scanning 150 files.

[10 minutes later — you're in a homeschool session]
Telegram: "Phase 1 complete: Found 8 secrets. Proceed?"
[Buttons: Proceed | Review | Abort]

You tap "Proceed" from your phone.

Claude continues sanitizing.

[20 minutes later]
Telegram: "Sanitization complete. Verification passed. Publish?"
[Buttons: Yes | Not yet | Show me commands]

You tap "Not yet" — review when back at desk.
```

**Design Principles:**
- Keep Telegram messages < 200 characters when possible — lead with the decision needed
- Smart defaults: low-risk decisions can auto-approve after timeout; high-risk require explicit approval
- Always include enough context in the message to decide without opening a laptop
- Graceful degradation: if Telegram is unavailable, fall back to terminal prompts

---

## Integration Patterns (HOW)

### When to Use Telegram vs. Terminal

**Use Telegram for:**
- File preview/approval (README, docs, generated code)
- Long-running task progress updates
- Error notifications
- Yes/no decisions
- "Review this before I continue" gates

**Use Terminal for:**
- Quick confirmations where the operator is clearly at the desk
- Complex input needed (file paths, detailed edits)
- Rapid back-and-forth iteration

---

### Pattern 1: Preview Before Generate

Use when creating files that need review before writing to disk.

```bash
# Generate draft content
preview=$(generate_content)

# Send to Telegram for approval
bash .telegram/send_message.sh \
  "📄 README.md preview ready" \
  --code "$preview" \
  --buttons "Approve,approve_readme|Edit,edit_readme|Skip,skip"

# Wait for response
response=$(bash .telegram/wait_for_approval.sh approve_readme)

if [ "$response" == "approve" ]; then
  echo "$preview" > README.md
  bash .telegram/send_message.sh "✅ README.md written"
else
  bash .telegram/send_message.sh "What changes do you want?"
fi
```

---

### Pattern 2: Progress Notifications for Long Tasks

Use when a task takes more than a few minutes and has distinct phases.

```bash
bash .telegram/send_message.sh "🚀 Starting project sanitization..."

# Phase 1
bash .telegram/send_message.sh "🔍 Phase 1/5: Scanning for secrets..."
run_discovery
bash .telegram/send_message.sh \
  "Found 8 secrets in 47 files. Proceed?" \
  --file secrets_found.json \
  --buttons "Yes,proceed|Review,review|Abort,abort"

response=$(bash .telegram/wait_for_approval.sh proceed 600)  # 10min timeout

if [ "$response" == "proceed" ]; then
  bash .telegram/send_message.sh "🔧 Phase 2/5: Sanitizing..."
  run_sanitization
fi
```

---

### Pattern 3: Error Notifications

Use when something fails and needs operator attention.

```bash
if [ $exit_code -ne 0 ]; then
  bash .telegram/send_message.sh \
    "❌ Error: $error_message" \
    --buttons "Retry,retry|Abort,abort|Debug,debug"
  
  response=$(bash .telegram/wait_for_approval.sh retry)
  
  case $response in
    retry)   run_operation_again ;;
    debug)   bash .telegram/send_message.sh --file error.log ;;
    abort)   exit 1 ;;
  esac
fi
```

---

### Pattern 4: Multi-Stage Approval

Use when a workflow has several sequential decisions.

```bash
stages=("README.md" "docs/architecture.md" "docs/case-study.md")

for file in "${stages[@]}"; do
  generate_file "$file"
  
  bash .telegram/send_message.sh \
    "📄 Generated: $file" \
    --file "$file" \
    --buttons "Approve,approve|Edit,edit|Skip,skip"
  
  response=$(bash .telegram/wait_for_approval.sh approve)
  
  [ "$response" != "approve" ] && break
done

bash .telegram/send_message.sh "✅ All approved"
```

---

## Setup Instructions

### One-Time Setup

```bash
# 1. Create Telegram bot via @BotFather
#    /newbot → follow prompts → get token

# 2. Get your chat ID
#    Message your bot, then:
curl https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates
#    Look for "chat":{"id":123456789}

# 3. Add to .env in your project root
echo "TELEGRAM_BOT_TOKEN=your_token_here" >> .env
echo "TELEGRAM_CHAT_ID=your_chat_id_here" >> .env

# 4. Copy .telegram/ scripts to project (from template)
cp -r /path/to/praxis-sdd/examples/telegram-integration/.telegram ./

# 5. Make executable
chmod +x .telegram/*.sh

# 6. Test
bash .telegram/send_message.sh "🎉 Telegram integration working!"
```

### Per-Project Setup

```bash
# Copy the .telegram/ folder to any new project
cp -r /path/to/template/.telegram ./

# The .env in each project root handles the credentials
# .telegram/config.sh loads from .env automatically
```

---

## Security Rules

- **Never** send API keys, tokens, or secrets through Telegram messages
- **Never** include production credentials in Telegram notifications
- Use `--file` for large content (document upload) rather than inline text
- Verify `callback_query.from.id` matches your chat ID before acting on button presses
- Clear pending approval files after timeout or completion
- Add `.telegram/pending/` to `.gitignore`

---

## Graceful Degradation

If Telegram is unavailable (no signal, bot offline, etc.):
- Fall back to terminal `read` prompts
- Queue messages and send when reconnected
- If approval times out: Claude asks in terminal when operator returns

Claude Code should never block indefinitely waiting for Telegram. Always set a timeout with a sensible default for low-risk decisions.

---

## Troubleshooting

**Messages not arriving:**
```bash
# Test bot token
curl https://api.telegram.org/bot<TOKEN>/getMe

# Test send
curl -X POST "https://api.telegram.org/bot<TOKEN>/sendMessage" \
  -d "chat_id=<CHAT_ID>&text=Test"
```

**Approvals not detected:**
```bash
# Reset update pointer if stuck
echo "0" > .telegram/last_update_id

# Check for pending updates
curl https://api.telegram.org/bot<TOKEN>/getUpdates
```

---

## Advanced: MCP Server Alternative

For deeper integration, a Telegram MCP server provides native Claude Code integration with richer message formats and better state management. The shell script approach in this example is sufficient for most use cases and has zero dependencies beyond curl and jq.
