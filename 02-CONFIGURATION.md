# 02 - Configuration

Everything about configuring OpenClaw to work the way you want.

---

## Config File Location

```
~/.openclaw/config.yaml
```

Or check with:
```bash
openclaw config --path
```

---

## Viewing Configuration

```bash
# View all settings
openclaw config

# View specific setting
openclaw config get model

# View as JSON
openclaw config --json
```

---

## Changing Settings

### Command Line

```bash
# Set a value
openclaw config set model anthropic/claude-haiku-4-5

# Set nested value
openclaw config set heartbeat.model ollama/llama3.2:3b

# Unset a value
openclaw config unset heartbeat.model
```

### Edit Directly

```bash
# Open in default editor
openclaw config edit

# Or edit manually
nano ~/.openclaw/config.yaml
```

**Always restart after config changes:**
```bash
openclaw gateway restart
```

---

## Essential Configuration

### config.yaml Template

```yaml
# Model Configuration
agents:
  defaults:
    model:
      primary: anthropic/claude-sonnet-4-5
    
    # Model aliases for easy switching
    models:
      anthropic/claude-opus-4-5:
        alias: opus
      anthropic/claude-sonnet-4-5:
        alias: sonnet
      anthropic/claude-haiku-4-5:
        alias: haiku
      ollama/llama3.2:3b:
        alias: local

# API Keys (or use environment variables)
anthropic:
  apiKey: ${ANTHROPIC_API_KEY}

# Workspace
workspace:
  path: ~/clawd

# Heartbeat (background checks)
heartbeat:
  every: 1h
  model: ollama/llama3.2:3b
  prompt: "Check HEARTBEAT.md. If nothing needs attention, reply HEARTBEAT_OK."

# Prompt Caching
cache:
  enabled: true
  ttl: 5m

# Local Models (Ollama)
models:
  ollama:
    enabled: true
    baseUrl: http://localhost:11434
```

---

## Environment Variables

OpenClaw respects these environment variables:

| Variable | Purpose |
|----------|---------|
| `ANTHROPIC_API_KEY` | Claude API key |
| `OPENAI_API_KEY` | OpenAI API key |
| `GOOGLE_API_KEY` | Gemini API key |
| `GROQ_API_KEY` | Groq API key |
| `OPENCLAW_WORKSPACE` | Workspace path |
| `OPENCLAW_CONFIG` | Config file path |

### Setting Environment Variables

```bash
# Add to ~/.zshrc or ~/.bashrc
export ANTHROPIC_API_KEY=sk-ant-xxxxx
export OPENAI_API_KEY=sk-xxxxx

# Reload
source ~/.zshrc
```

---

## Workspace Configuration

### AGENTS.md

Primary instructions for your agent. Loaded every session.

```markdown
# AGENTS.md

## Rules
- Be concise
- Ask before destructive actions
- Use trash instead of rm

## Memory
- Load SOUL.md, USER.md, IDENTITY.md on startup
- Check HEARTBEAT.md for current tasks

## Tools
- Prefer read/write over exec when possible
- Batch similar operations
```

### SOUL.md

Agent personality and behavior.

```markdown
# SOUL.md

Be direct, helpful, no fluff.
Have opinions. Disagree when appropriate.
Be resourceful — try before asking.
```

### USER.md

Information about you.

```markdown
# USER.md

- Name: Your Name
- Timezone: America/New_York
- Communication: Direct, no sugar coating
```

---

## Channel Configuration

### Telegram

```yaml
telegram:
  enabled: true
  botToken: ${TELEGRAM_BOT_TOKEN}
  allowedUsers:
    - 123456789
```

### WhatsApp

```yaml
whatsapp:
  enabled: true
  sessionPath: ~/.openclaw/whatsapp-session
```

### Discord

```yaml
discord:
  enabled: true
  botToken: ${DISCORD_BOT_TOKEN}
  allowedGuilds:
    - 123456789
```

---

## Validation

Check for config errors:

```bash
openclaw config validate
```

---

## Reset to Defaults

```bash
# Backup first
cp ~/.openclaw/config.yaml ~/.openclaw/config.yaml.backup

# Reset
openclaw config reset
```

---

## Next Steps

- **[Models](./03-MODELS.md)** — Configure model routing
- **[Messaging Channels](./07-MESSAGING-CHANNELS.md)** — Set up Telegram, Discord, etc.

---

[← Getting Started](./01-GETTING-STARTED.md) | [Next: Models →](./03-MODELS.md)
