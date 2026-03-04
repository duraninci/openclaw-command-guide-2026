# 01 - Getting Started

Everything you need to go from zero to your first conversation.

---

## Installation

### macOS (Homebrew)

```bash
brew install openclaw
```

### Linux

```bash
curl -fsSL https://get.openclaw.ai | bash
```

### Verify Installation

```bash
openclaw --version
```

---

## First-Time Setup

### Initialize OpenClaw

```bash
openclaw init
```

This creates:
- `~/.openclaw/` — Config directory
- `~/.openclaw/config.yaml` — Your settings
- Default workspace at `~/clawd/`

### Set Your API Key

```bash
# Option 1: Environment variable
export ANTHROPIC_API_KEY=sk-ant-xxxxx

# Option 2: Config file
openclaw config set anthropic.apiKey sk-ant-xxxxx
```

### Verify Setup

```bash
openclaw status
```

You should see:
```
✓ Gateway: running
✓ Model: anthropic/claude-sonnet-4-5
✓ API: connected
```

---

## Your First Conversation

### Interactive Mode

```bash
openclaw
```

You're now chatting with Claude. Type anything:

```
You: What can you help me with?
Claude: I can help you with coding, writing, research, automation...
```

### Exit

```
/exit
```

Or press `Ctrl+C`.

---

## Running in Background (Gateway Mode)

For messaging channels and automation, run the gateway:

```bash
# Start gateway
openclaw gateway start

# Check status
openclaw gateway status

# View logs
openclaw gateway logs

# Stop gateway
openclaw gateway stop

# Restart
openclaw gateway restart
```

---

## Basic Commands

| Command | What It Does |
|---------|--------------|
| `openclaw` | Start interactive session |
| `openclaw "question"` | One-shot query |
| `openclaw status` | System health check |
| `openclaw gateway start` | Start background daemon |
| `openclaw config` | View configuration |
| `openclaw help` | Show all commands |

---

## Slash Commands (In-Session)

While chatting, use these:

| Command | What It Does |
|---------|--------------|
| `/help` | List all commands |
| `/status` | Token usage, cost, time |
| `/model <name>` | Switch model |
| `/clear` | Clear conversation |
| `/exit` | End session |

---

## Workspace Structure

OpenClaw uses a workspace folder (default: `~/clawd/`):

```
~/clawd/
├── AGENTS.md          # Instructions for your agent
├── SOUL.md            # Agent personality
├── USER.md            # Info about you
├── IDENTITY.md        # Agent identity
├── TOOLS.md           # Tool configurations
├── HEARTBEAT.md       # Current tasks/reminders
├── MEMORY.md          # Long-term memory
├── memory/            # Daily memory files
│   └── 2026-03-04.md
└── skills/            # Custom skills
```

---

## Next Steps

1. **[Configuration](./02-CONFIGURATION.md)** — Customize your setup
2. **[Models](./03-MODELS.md)** — Choose the right model for each task
3. **[Memory](./05-MEMORY.md)** — Set up persistent memory

---

[← Back to Index](./README.md) | [Next: Configuration →](./02-CONFIGURATION.md)
