# 11 - Advanced

Power user configurations and techniques.

---

## Multi-Model Routing

Route different tasks to different models automatically:

```yaml
# config.yaml
agents:
  defaults:
    model:
      primary: anthropic/claude-haiku-4-5
    
    routing:
      code: anthropic/claude-sonnet-4-5      # Best for code
      summarize: google/gemini-1.5-flash     # Free
      translate: google/gemini-1.5-flash     # Free
      research: google/gemini-1.5-flash      # Free
      heartbeat: ollama/llama3.2:3b          # Free, local
      default: anthropic/claude-haiku-4-5    # Cheap fallback
```

---

## API Key Failover

Automatic failover when rate limited:

### Using LiteLLM Proxy

```bash
pip install litellm
```

```yaml
# litellm_config.yaml
model_list:
  - model_name: claude-sonnet
    litellm_params:
      model: anthropic/claude-sonnet-4-5
      api_key: sk-ant-company-xxxxx
    
  - model_name: claude-sonnet
    litellm_params:
      model: anthropic/claude-sonnet-4-5
      api_key: sk-ant-personal-xxxxx

router_settings:
  retry_after: 60
  allowed_fails: 1
```

```bash
litellm --config litellm_config.yaml --port 4000
```

Point OpenClaw to proxy:
```yaml
models:
  anthropic:
    baseUrl: http://localhost:4000
```

---

## Custom System Prompts

Override system behavior in AGENTS.md:

```markdown
# AGENTS.md

## Core Rules
- Be direct, no filler
- Ask before destructive actions
- Batch operations when possible

## Model Selection
Default: Haiku
Switch to Sonnet for: code, writing, analysis
Switch to Opus for: architecture, legal, security

## Session Management
- Load only: SOUL.md, USER.md, IDENTITY.md, today's memory
- Use memory_search for everything else
- Clear session after major tasks

## Rate Limits
- 5 second minimum between API calls
- Max 5 web searches per batch
- If 429: wait 60s, retry automatically
```

---

## Workspace Organization

### Multi-Project Setup

```
~/clawd/
├── AGENTS.md              # Global rules
├── SOUL.md
├── USER.md
├── projects/
│   ├── project-a/
│   │   ├── AGENTS.md      # Project-specific rules
│   │   └── STATUS.md
│   └── project-b/
│       ├── AGENTS.md
│       └── STATUS.md
├── memory/
│   ├── 2026-03-04.md
│   └── people.md
└── skills/
    └── custom-skill/
```

### Project-Specific Agents

Reference project agents in main AGENTS.md:
```markdown
## Project Mode
When working on a specific project:
1. Read projects/<name>/AGENTS.md
2. Follow project-specific rules
3. Update projects/<name>/STATUS.md
```

---

## Security Hardening

### Restrict File Access

```markdown
# In AGENTS.md

## Security Rules
- Never read: ~/.ssh/*, ~/.aws/*, */.env
- Never write outside: ~/clawd/
- Ask before any network request
- No uploads without permission
```

### API Key Security

```bash
# Use environment variables, not config files
export ANTHROPIC_API_KEY=sk-ant-xxxxx

# Or use a secrets manager
openclaw config set anthropic.apiKey "$(vault read -field=key secret/anthropic)"
```

### Channel Restrictions

```yaml
telegram:
  allowedUsers:
    - 123456789  # Only specific users
  
discord:
  allowedGuilds:
    - 111111111
  allowedChannels:
    - 222222222  # Specific channels only
```

---

## Custom Tools

### Creating a Tool Wrapper

```markdown
# In AGENTS.md or a skill

## Custom Tool: Deploy to Production
When I say "deploy to prod":
1. Run tests: `npm test`
2. If pass: `git push origin main`
3. Trigger deploy: `./scripts/deploy.sh`
4. Verify: check https://myapp.com/health
5. Report status
```

### Chaining Tools

```markdown
## Workflow: Morning Briefing
1. web_search for tech news
2. Read calendar via gog
3. Check unread emails via gog
4. Summarize everything
5. Send via Telegram
```

---

## Performance Optimization

### Reduce Token Usage

```markdown
# In AGENTS.md

## Token Optimization
- Keep responses concise
- Don't repeat the question back
- Use lists over paragraphs
- Compress code explanations
```

### Context Management

```markdown
## Session Rules
Load on start: SOUL.md (2KB), USER.md (1KB), IDENTITY.md (500B)
Total: < 5KB

Do NOT auto-load:
- MEMORY.md (use memory_search)
- Full memory files
- Previous tool outputs
```

### Caching

```yaml
cache:
  enabled: true
  ttl: 5m              # Cache for 5 minutes
  max_size: 100MB      # Max cache size
```

---

## Multi-Agent Architecture

### Hub and Spoke

```
Main Agent (Hub)
├── Research Sub-Agent
├── Code Review Sub-Agent
├── Writing Sub-Agent
└── Data Processing Sub-Agent
```

```markdown
# In AGENTS.md

## Delegation Rules
- Research tasks > 5 min → spawn sub-agent
- Code review → spawn sub-agent
- Batch processing → spawn parallel sub-agents
- Stay available for user interaction
```

### Using RookOS

For complex orchestration, use [RookOS](https://github.com/duraninci/rookos):
- Visual dashboard
- Sub-agent tracking
- Task pipeline management
- Activity logging

---

## API Usage

### Direct API Calls

When you need to call OpenClaw programmatically:

```python
import requests

response = requests.post(
    "http://localhost:8080/v1/chat",
    json={
        "message": "What's the weather?",
        "model": "anthropic/claude-haiku-4-5"
    },
    headers={"Authorization": "Bearer YOUR_TOKEN"}
)

print(response.json())
```

### Webhooks

Receive notifications on events:

```yaml
webhooks:
  onMessage:
    url: https://myapp.com/webhook
    secret: ${WEBHOOK_SECRET}
  onError:
    url: https://myapp.com/errors
```

---

## Logging & Monitoring

### Enable Debug Logging

```yaml
logging:
  level: debug
  file: ~/.openclaw/debug.log
```

### Log Rotation

```bash
# Add to crontab
0 0 * * * mv ~/.openclaw/logs/openclaw.log ~/.openclaw/logs/openclaw.$(date +\%Y\%m\%d).log
```

### Cost Monitoring

Track spending:
```
/status
```

Set alerts:
```yaml
alerts:
  daily_cost_limit: 10.00
  monthly_cost_limit: 300.00
  notify_at: 75  # Alert at 75%
```

---

## Integration Patterns

### GitHub Actions

```yaml
# .github/workflows/openclaw.yml
name: OpenClaw Task
on:
  schedule:
    - cron: '0 9 * * *'
jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run OpenClaw
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          openclaw "Generate daily report" > report.md
```

### Slack Commands

```yaml
slack:
  commands:
    /ask:
      handler: chat
    /status:
      handler: status
    /remind:
      handler: reminder
```

---

## Backup & Recovery

### Automated Backups

```bash
# backup.sh
#!/bin/bash
DATE=$(date +%Y%m%d)
tar -czf ~/backups/clawd-$DATE.tar.gz ~/clawd/
tar -czf ~/backups/openclaw-$DATE.tar.gz ~/.openclaw/
```

```bash
# Add to crontab
0 2 * * * ~/scripts/backup.sh
```

### Restore

```bash
# Restore workspace
tar -xzf ~/backups/clawd-20260304.tar.gz -C ~/

# Restore config
tar -xzf ~/backups/openclaw-20260304.tar.gz -C ~/
```

---

## Environment-Specific Configs

### Development vs Production

```bash
# Development
export OPENCLAW_CONFIG=~/.openclaw/config.dev.yaml

# Production
export OPENCLAW_CONFIG=~/.openclaw/config.prod.yaml
```

### Config Inheritance

```yaml
# config.base.yaml
agents:
  defaults:
    model:
      primary: anthropic/claude-haiku-4-5

# config.prod.yaml
extends: ./config.base.yaml
logging:
  level: warn
```

---

[← Debugging](./10-DEBUGGING.md) | [Cheatsheet →](./CHEATSHEET.md)
