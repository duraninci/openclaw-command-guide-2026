# 10 - Debugging & Troubleshooting

Everything that can go wrong and how to fix it.

---

## Quick Diagnostics

Run these first:

```bash
# Full system health
openclaw status

# Gateway status
openclaw gateway status

# Recent logs
openclaw gateway logs

# Last 100 log lines
openclaw gateway logs --tail 100

# Is process running?
ps aux | grep openclaw

# Port conflicts
lsof -i :8080
```

---

## Gateway Issues

### Gateway Won't Start

| Symptom | Cause | Fix |
|---------|-------|-----|
| "Address already in use" | Port conflict | `lsof -i :PORT`, kill process |
| "Config error" | Invalid YAML | `openclaw config validate` |
| Crashes immediately | Missing dependencies | Check logs, reinstall |
| "Permission denied" | File permissions | `chmod` config/data dirs |

```bash
# Kill orphan process
pkill -f openclaw
lsof -i :8080 | awk 'NR>1 {print $2}' | xargs kill -9

# Start fresh
openclaw gateway start
```

### Gateway Crashes/Restarts

```bash
# Check logs
openclaw gateway logs --tail 200

# Common causes:
# - Out of memory: Increase system RAM or reduce context
# - Unhandled error: Check for stack trace in logs
# - Config change: Validate config
```

### Gateway Unresponsive

```bash
# Hard restart
openclaw gateway stop
pkill -f openclaw
openclaw gateway start

# Check system resources
top -l 1 | grep -E "^CPU|^Phys"
```

### Gateway Can't Connect to API

```bash
# Test connectivity
curl -I https://api.anthropic.com

# Check DNS
nslookup api.anthropic.com

# VPN/firewall issue?
# Try disabling VPN temporarily
```

---

## Rate Limits & API Errors

### Error Codes

| Error | Meaning | Action |
|-------|---------|--------|
| `429` | Rate limited | Wait 60s, auto-retry |
| `529` | Anthropic overloaded | Wait 2-5 min |
| `500` | Provider error | Retry with backoff |
| `503` | Service unavailable | Check status page |
| `401` | Bad API key | Verify key |
| `403` | Forbidden | Check permissions, billing |

### 429 Rate Limit Recovery

**Automatic (recommended):**

```yaml
# config.yaml
rate_limits:
  retry_after: 60
  max_retries: 5
  exponential_backoff: true
```

**Manual:**
1. Wait 60 seconds
2. Reduce request frequency
3. Switch to different API key (see [Token Optimization Guide](https://github.com/duraninci/openclaw-token-optimization))

### Multi-Key Failover

```yaml
# Use LiteLLM proxy for automatic failover
models:
  anthropic:
    baseUrl: http://localhost:4000  # LiteLLM proxy
```

See: [API Key Failover Setup](https://github.com/duraninci/openclaw-token-optimization#-api-key-failover--automatic-rate-limit-recovery)

### Check Provider Status

- Anthropic: https://status.anthropic.com
- OpenAI: https://status.openai.com
- Google AI: https://status.cloud.google.com

---

## Telegram Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| Bot not responding | Invalid token | Regenerate with @BotFather |
| "Forbidden: bot blocked" | User blocked bot | User must unblock |
| Messages not arriving | Webhook misconfigured | Check URL/SSL or use polling |
| Rate limited | Too many messages | Implement queue, slow down |
| Media won't send | File too large | Compress, check limits (50MB) |
| Group: no response | Bot not admin | Add admin rights |
| Webhook conflicts | Multiple instances | Run single gateway only |

### Reset Telegram Bot

```bash
# Get fresh token
# 1. Message @BotFather
# 2. /revoke
# 3. Get new token
# 4. Update config
openclaw config set telegram.botToken "NEW_TOKEN"
openclaw gateway restart
```

### Debug Telegram

```bash
# Check webhook status
curl "https://api.telegram.org/bot<TOKEN>/getWebhookInfo"

# Delete webhook (use polling instead)
curl "https://api.telegram.org/bot<TOKEN>/deleteWebhook"
```

---

## WhatsApp Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| QR code won't appear | Session corrupt | Delete session, restart |
| "Session closed" | Phone logged out | Re-scan QR |
| QR code won't scan | Stale session | Delete `~/.openclaw/whatsapp-session/` |
| Messages delayed | Bridge overloaded | Restart bridge |
| Media download fails | Permissions | Check temp folder write access |
| Contact not found | Wrong format | Use international format `+1234567890` |
| Rate limits | Too fast | Implement delays between messages |

### Reset WhatsApp Session

```bash
# Delete session
rm -rf ~/.openclaw/whatsapp-session/

# Restart gateway
openclaw gateway restart

# Watch logs for QR code
openclaw gateway logs -f
```

### WhatsApp Business API

| Problem | Fix |
|---------|-----|
| Token expired | Refresh in Meta Business Suite |
| Phone not verified | Complete Meta verification |
| Message failed | Check template approval |

---

## Discord Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| Bot shows offline | Invalid token | Regenerate in Developer Portal |
| Can't read messages | Missing intent | Enable Message Content Intent |
| "Missing permissions" | Role issue | Re-invite with correct perms |
| Slash commands missing | Not synced | Wait 1 hour or re-sync |
| Rate limited | Too many requests | Implement backoff |
| Gateway disconnects | Network issues | Check connection, restart |
| Embeds not working | Invalid format | Validate embed JSON |

### Enable Required Intents

1. Go to Discord Developer Portal
2. Your App → Bot
3. Enable:
   - ✅ Presence Intent
   - ✅ Server Members Intent
   - ✅ Message Content Intent
4. Save and restart gateway

### Re-invite Bot

Generate new invite URL:
1. Developer Portal → OAuth2 → URL Generator
2. Scopes: `bot`, `applications.commands`
3. Permissions: All needed permissions
4. Use generated URL to re-invite

---

## Slack Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| Bot not responding | Socket disconnected | Restart, check app token |
| Missing messages | Events not subscribed | Enable in app settings |
| Can't post to channel | Not invited | `/invite @botname` |
| Token expired | OAuth incomplete | Re-install app |
| "invalid_auth" | Wrong token | Use Bot Token, not App Token |
| Socket keeps dropping | Network/token issue | Regenerate app-level token |

### Slack Token Types

| Token | Starts With | Use For |
|-------|-------------|---------|
| Bot Token | `xoxb-` | API calls, posting |
| App Token | `xapp-` | Socket mode connection |
| User Token | `xoxp-` | Acting as user (rare) |

### Re-install Slack App

1. Slack API → Your App → Install App
2. Reinstall to Workspace
3. Copy new Bot Token
4. Update config and restart

---

## Signal Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| Registration failed | Number in use | Unregister from other device |
| Can't receive | Linked device limit | Remove old devices |
| Encryption errors | Keys out of sync | Re-link device |
| "Captcha required" | Too many attempts | Wait and retry |

---

## Model & Provider Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| Wrong model | Override somewhere | Check `/status`, verify config |
| "Model not found" | Typo or deprecated | Verify model name |
| Response truncated | Max tokens hit | Increase `max_tokens` |
| Context too long | Exceeds limit | Clear session, reduce files |
| Slow responses | Large context | Reduce loaded files |
| Ollama not responding | Service stopped | `ollama serve` |
| Ollama model missing | Not pulled | `ollama pull <model>` |

### Reset Model

```bash
# Check current model
/status

# Switch model
/model haiku

# Verify in config
openclaw config get model
```

### Fix Ollama

```bash
# Is Ollama running?
curl http://localhost:11434/api/tags

# Start Ollama
ollama serve

# Pull missing model
ollama pull llama3.2:3b

# List models
ollama list
```

---

## Memory & Context Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| Not remembering | Memory not loaded | Check AGENTS.md rules |
| Wrong context | Stale memory | Update files |
| memory_search fails | Index not built | Rebuild index |
| Context too large | Files too big | Archive old content |
| Repetition/loops | Session corrupted | `/clear` |

### Rebuild Memory Index

```bash
# If using memsearch
~/clawd/scripts/memsearch.sh index ~/clawd/memory/
```

### Reduce Context Size

1. Check file sizes: `du -h ~/clawd/*.md`
2. Archive old content to `memory/archive/`
3. Keep core files under limits:
   - SOUL.md: < 2KB
   - USER.md: < 1KB
   - HEARTBEAT.md: < 1KB

---

## Sub-Agent Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| "Capacity full" | 8/8 in use | Kill stale agents |
| Stuck running | Timed out silently | Kill and respawn |
| No output | Crashed | Use `cleanup="keep"` to debug |
| Wrong model | Inheritance | Explicitly set model |
| Can't communicate | Session key wrong | Verify parameters |

### List and Kill Sub-Agents

```bash
# List all
subagents(action="list")

# Kill specific
subagents(action="kill", target="agent-abc123")

# Kill all stale
subagents(action="list")  # Note IDs
subagents(action="kill", target="agent-xxx")  # Repeat
```

---

## Cron & Heartbeat Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| Cron not firing | Wrong timezone | Check TZ config |
| Wrong time | System clock drift | Sync NTP |
| Duplicate runs | Multiple gateways | Single instance only |
| Heartbeat costs too much | Expensive model | Use `ollama/llama3.2:3b` |
| HEARTBEAT.md ignored | Wrong path | Check workspace path |

### Fix Timezone

```yaml
# config.yaml
timezone: America/New_York
```

```bash
# Check system time
date

# Sync time (macOS)
sudo sntp -sS time.apple.com
```

---

## Performance Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| Slow responses | Large context | Reduce files, `/clear` |
| High CPU | Runaway process | Restart gateway |
| High memory | Memory leak | Restart periodically |
| Disk full | Logs/cache | Rotate logs, clear cache |

### Check Resource Usage

```bash
# CPU/Memory
top -l 1 | grep openclaw

# Disk
df -h
du -sh ~/.openclaw/

# Clear old logs
rm ~/.openclaw/logs/*.log.old
```

---

## Authentication Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| API key not working | Expired/revoked | Regenerate key |
| Wrong account | Env override | Check `echo $ANTHROPIC_API_KEY` |
| "Invalid API key" | Typo | Re-copy carefully |
| OAuth expired | Token refresh failed | Re-authenticate |

### Verify API Key

```bash
# Check what's set
echo $ANTHROPIC_API_KEY | head -c 20

# Test directly
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2024-01-01" \
  -H "content-type: application/json" \
  -d '{"model":"claude-haiku-4-5","max_tokens":10,"messages":[{"role":"user","content":"Hi"}]}'
```

---

## Network & Connectivity

| Problem | Cause | Fix |
|---------|-------|-----|
| Timeouts | Slow connection | Increase timeout config |
| SSL errors | Cert issues | Update ca-certificates |
| VPN blocking | Corporate firewall | Whitelist API domains |
| Proxy issues | Misconfigured | Set `HTTP_PROXY` correctly |
| DNS failures | Resolution | Try `8.8.8.8` |

### Test Connectivity

```bash
# Test API endpoint
curl -I https://api.anthropic.com

# DNS
nslookup api.anthropic.com

# With proxy
curl -x $HTTP_PROXY https://api.anthropic.com
```

### Configure Proxy

```bash
export HTTP_PROXY=http://proxy:8080
export HTTPS_PROXY=http://proxy:8080
export NO_PROXY=localhost,127.0.0.1
```

---

## File System & Permissions

| Problem | Cause | Fix |
|---------|-------|-----|
| Can't write files | Permission denied | `chmod 755` directory |
| Config not saving | Read-only | Check parent dir perms |
| SQLite locked | Multiple processes | Kill duplicates |
| Temp files piling | No cleanup | Add cleanup cron |

### Fix Permissions

```bash
# Fix workspace
chmod -R 755 ~/clawd/
chown -R $USER ~/clawd/

# Fix config
chmod -R 755 ~/.openclaw/
```

---

## Recovery Procedures

### Full Reset

```bash
# Backup
cp -r ~/.openclaw ~/.openclaw.backup
cp -r ~/clawd ~/clawd.backup

# Reset OpenClaw
openclaw gateway stop
rm -rf ~/.openclaw
openclaw init

# Restore config
cp ~/.openclaw.backup/config.yaml ~/.openclaw/
```

### Corrupted State

```bash
# Stop gateway
openclaw gateway stop

# Clear state
rm ~/.openclaw/*.db
rm ~/.openclaw/state.json

# Restart
openclaw gateway start
```

### After Crash

```bash
# Check what happened
openclaw gateway logs --tail 500

# Kill orphan processes
pkill -f openclaw

# Start fresh
openclaw gateway start
```

### Emergency Stop

```bash
# Graceful
openclaw gateway stop

# Force
pkill -9 -f openclaw

# Verify
ps aux | grep openclaw
```

---

## Error Code Reference

| Code | Meaning | Action |
|------|---------|--------|
| 400 | Bad request | Check request format |
| 401 | Unauthorized | Verify API key |
| 403 | Forbidden | Check permissions/billing |
| 404 | Not found | Check endpoint/model name |
| 408 | Timeout | Retry, check network |
| 429 | Rate limited | Wait, retry, or switch keys |
| 500 | Server error | Retry with backoff |
| 502 | Bad gateway | Provider issue, retry |
| 503 | Unavailable | Check status page, wait |
| 529 | Overloaded | Anthropic busy, wait 2-5 min |

---

## Getting Help

1. **Logs first**: `openclaw gateway logs`
2. **Status page**: Check provider status
3. **Docs**: [docs.openclaw.ai](https://docs.openclaw.ai)
4. **Discord**: [OpenClaw Discord](https://discord.com/invite/clawd)
5. **GitHub Issues**: Report bugs

---

[← Cron & Automation](./09-CRON-AND-AUTOMATION.md) | [Next: Advanced →](./11-ADVANCED.md)
