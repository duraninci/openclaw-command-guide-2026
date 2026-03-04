# 07 - Messaging Channels

Connect OpenClaw to Telegram, WhatsApp, Discord, Slack, and more.

---

## Overview

OpenClaw can chat through multiple channels:

| Channel | Best For |
|---------|----------|
| Telegram | Personal use, quick access |
| WhatsApp | Personal/business messaging |
| Discord | Team collaboration, communities |
| Slack | Workplace integration |
| Signal | Privacy-focused messaging |
| Webchat | Browser-based interface |

---

## Telegram Setup

### 1. Create Bot

1. Open Telegram, find `@BotFather`
2. Send `/newbot`
3. Follow prompts, get your bot token

### 2. Configure

```yaml
# config.yaml
telegram:
  enabled: true
  botToken: "123456789:ABCdefGHIjklMNOpqrsTUVwxyz"
  allowedUsers:
    - 123456789  # Your Telegram user ID
```

### 3. Get Your User ID

Message `@userinfobot` on Telegram.

### 4. Start Gateway

```bash
openclaw gateway restart
```

### 5. Test

Message your bot on Telegram.

---

## WhatsApp Setup

### Option 1: WhatsApp Web Bridge

```yaml
# config.yaml
whatsapp:
  enabled: true
  sessionPath: ~/.openclaw/whatsapp-session
```

First run:
1. Start gateway: `openclaw gateway start`
2. Check logs: `openclaw gateway logs`
3. Scan QR code with WhatsApp mobile

### Option 2: WhatsApp Business API

For business accounts with Meta API access:

```yaml
whatsapp:
  enabled: true
  provider: business-api
  phoneNumberId: "123456789"
  accessToken: "${WHATSAPP_ACCESS_TOKEN}"
```

---

## Discord Setup

### 1. Create Application

1. Go to [Discord Developer Portal](https://discord.com/developers)
2. Create New Application
3. Go to Bot → Create Bot
4. Copy token

### 2. Enable Intents

In Developer Portal → Bot → Privileged Gateway Intents:
- ✅ Message Content Intent
- ✅ Server Members Intent

### 3. Configure

```yaml
# config.yaml
discord:
  enabled: true
  botToken: "${DISCORD_BOT_TOKEN}"
  allowedGuilds:
    - 123456789  # Your server ID
  allowedChannels:
    - 987654321  # Specific channel (optional)
```

### 4. Invite Bot

Generate invite URL in Developer Portal → OAuth2 → URL Generator:
- Scopes: `bot`, `applications.commands`
- Permissions: Send Messages, Read Message History, etc.

### 5. Start

```bash
openclaw gateway restart
```

---

## Slack Setup

### 1. Create App

1. Go to [Slack API](https://api.slack.com/apps)
2. Create New App → From Scratch
3. Name it, select workspace

### 2. Configure Permissions

OAuth & Permissions → Bot Token Scopes:
- `chat:write`
- `channels:history`
- `channels:read`
- `im:history`
- `im:read`
- `im:write`

### 3. Enable Socket Mode

Socket Mode → Enable Socket Mode
Copy the App-Level Token.

### 4. Enable Events

Event Subscriptions → Enable Events
Subscribe to bot events:
- `message.channels`
- `message.im`
- `app_mention`

### 5. Configure OpenClaw

```yaml
# config.yaml
slack:
  enabled: true
  appToken: "xapp-..."  # App-level token
  botToken: "xoxb-..."  # Bot token
```

### 6. Install to Workspace

Install App → Install to Workspace

---

## Signal Setup

```yaml
# config.yaml
signal:
  enabled: true
  phoneNumber: "+1234567890"
```

First run will require linking as a device.

---

## Multi-Channel Configuration

Run all channels simultaneously:

```yaml
# config.yaml
telegram:
  enabled: true
  botToken: "..."

discord:
  enabled: true
  botToken: "..."

slack:
  enabled: true
  appToken: "..."
  botToken: "..."

whatsapp:
  enabled: true
  sessionPath: "..."
```

---

## Channel-Specific Behavior

### Allowed Users/Channels

Restrict who can interact:

```yaml
telegram:
  allowedUsers:
    - 123456789

discord:
  allowedGuilds:
    - 111111111
  allowedChannels:
    - 222222222
```

### Per-Channel Model

Use different models per channel:

```yaml
channels:
  telegram:
    model: anthropic/claude-sonnet-4-5
  discord:
    model: anthropic/claude-haiku-4-5
```

---

## Troubleshooting

### Telegram

| Problem | Fix |
|---------|-----|
| Bot not responding | Check token, verify allowedUsers |
| "Forbidden: bot blocked" | Unblock bot in Telegram |
| Webhook errors | Check SSL, use polling mode |

### WhatsApp

| Problem | Fix |
|---------|-----|
| QR code won't appear | Check logs, restart gateway |
| "Session closed" | Re-scan QR code |
| Messages delayed | Restart WhatsApp bridge |

### Discord

| Problem | Fix |
|---------|-----|
| Bot offline | Verify token, check intents |
| Can't read messages | Enable Message Content Intent |
| No permissions | Re-invite with correct permissions |

### Slack

| Problem | Fix |
|---------|-----|
| Not responding | Check both tokens (app + bot) |
| Missing messages | Verify event subscriptions |
| Socket disconnects | Check app token, restart |

---

## Security Best Practices

1. **Restrict users** — Don't allow everyone
2. **Use environment variables** — Don't commit tokens
3. **Audit regularly** — Check who has access
4. **Separate bots** — Personal vs. work

---

[← Tools & Skills](./06-TOOLS-AND-SKILLS.md) | [Next: Sub-Agents →](./08-SUB-AGENTS.md)
