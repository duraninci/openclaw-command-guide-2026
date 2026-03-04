# OpenClaw Cheatsheet

One-page quick reference. Print it or bookmark it.

---

## Installation & Setup

```bash
brew install openclaw          # Install
openclaw init                   # First-time setup
openclaw                        # Start chatting
openclaw gateway start          # Background daemon
openclaw status                 # Health check
```

---

## Gateway Commands

```bash
openclaw gateway start          # Start daemon
openclaw gateway stop           # Stop daemon
openclaw gateway restart        # Restart
openclaw gateway status         # Check status
openclaw gateway logs           # View logs
openclaw gateway logs -f        # Follow logs
openclaw gateway logs --tail 100
```

---

## Config Commands

```bash
openclaw config                 # View all
openclaw config get <key>       # Get value
openclaw config set <key> <val> # Set value
openclaw config edit            # Edit in editor
openclaw config validate        # Check syntax
openclaw config reset           # Reset to defaults
```

---

## In-Session Commands

| Command | Action |
|---------|--------|
| `/help` | Show commands |
| `/status` | Token usage, cost, model |
| `/model <name>` | Switch model |
| `/clear` | Clear history |
| `/exit` | End session |
| `/cron` | List scheduled jobs |
| `/cron add "* * * * *" "task"` | Create cron |
| `/cron delete <id>` | Delete cron |

---

## Model Aliases

| Alias | Model |
|-------|-------|
| `opus` | claude-opus-4-5 |
| `sonnet` | claude-sonnet-4-5 |
| `haiku` | claude-haiku-4-5 |
| `local` | ollama/llama3.2:3b |

```bash
/model haiku
/model sonnet
/model local
```

---

## Memory Commands

```
# In conversation
"Search memory for [topic]"
"Remember that [fact]"
"What do you know about [topic]?"
```

---

## Sub-Agent Commands

```
# Spawn
"Spawn a sub-agent to [task]"

# List
"Show active sub-agents"

# Steer
"Tell the research agent to [instruction]"

# Kill
"Kill the research agent"
```

---

## Cron Schedules

| Schedule | Meaning |
|----------|---------|
| `* * * * *` | Every minute |
| `0 * * * *` | Every hour |
| `0 9 * * *` | Daily 9am |
| `0 9 * * 1-5` | Weekdays 9am |
| `0 9 * * 1` | Monday 9am |
| `*/30 * * * *` | Every 30 min |
| `0 0 1 * *` | Monthly |

---

## File Locations

| File | Purpose |
|------|---------|
| `~/.openclaw/config.yaml` | Configuration |
| `~/clawd/` | Workspace |
| `~/clawd/AGENTS.md` | Agent instructions |
| `~/clawd/SOUL.md` | Personality |
| `~/clawd/USER.md` | About you |
| `~/clawd/HEARTBEAT.md` | Current tasks |
| `~/clawd/MEMORY.md` | Long-term memory |
| `~/clawd/memory/` | Daily notes |
| `~/clawd/skills/` | Custom skills |

---

## Troubleshooting

```bash
# Check everything
openclaw status

# View errors
openclaw gateway logs --tail 200

# Force restart
openclaw gateway stop
pkill -f openclaw
openclaw gateway start

# Test API key
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2024-01-01" \
  -d '{"model":"claude-haiku-4-5","max_tokens":10,"messages":[{"role":"user","content":"Hi"}]}'
```

---

## Common Fixes

| Problem | Fix |
|---------|-----|
| 429 rate limit | Wait 60s or switch API key |
| Gateway won't start | `pkill -f openclaw` then start |
| Bot not responding | Check token, restart gateway |
| Wrong model | `/model haiku` or check config |
| Context too long | `/clear` |
| Ollama not working | `ollama serve` |

---

## Environment Variables

```bash
export ANTHROPIC_API_KEY=sk-ant-xxxxx
export OPENAI_API_KEY=sk-xxxxx
export GOOGLE_API_KEY=xxxxx
export TELEGRAM_BOT_TOKEN=xxxxx
export DISCORD_BOT_TOKEN=xxxxx
```

---

## Quick Config

```yaml
# ~/.openclaw/config.yaml
agents:
  defaults:
    model:
      primary: anthropic/claude-haiku-4-5

heartbeat:
  every: 1h
  model: ollama/llama3.2:3b

models:
  ollama:
    enabled: true
    baseUrl: http://localhost:11434

cache:
  enabled: true
  ttl: 5m
```

---

## Cost Guide

| Model | Input/1M | Output/1M |
|-------|----------|-----------|
| Opus | $15.00 | $75.00 |
| Sonnet | $3.00 | $15.00 |
| Haiku | $0.25 | $1.25 |
| Ollama | $0.00 | $0.00 |

**Rule:** Use Haiku unless you need more.

---

## Links

- Docs: [docs.openclaw.ai](https://docs.openclaw.ai)
- GitHub: [github.com/openclaw](https://github.com/openclaw/openclaw)
- Discord: [discord.com/invite/clawd](https://discord.com/invite/clawd)
- Skills: [clawhub.com](https://clawhub.com)

---

**[Full Guide →](./README.md)**
