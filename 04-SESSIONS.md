# 04 - Sessions

Managing conversations, context, and history.

---

## What is a Session?

A session is a conversation with OpenClaw. It includes:
- Message history
- Loaded context (files, memory)
- Current model
- Token usage

---

## Session Commands

| Command | What It Does |
|---------|--------------|
| `/status` | Show session info, tokens, cost |
| `/session` | Session details |
| `/session clear` | Clear conversation history |
| `/clear` | Same as above |
| `/exit` | End session |

---

## Checking Session Status

```bash
/status
```

Output:
```
Session: abc123
Model: anthropic/claude-sonnet-4-5
Tokens: 12,450 in / 3,200 out
Cost: $0.08
Time: 12m 34s
```

---

## Clearing Session History

When context gets too large or you're starting a new task:

```bash
/clear
```

Or:
```bash
/session clear
```

This:
- Clears message history
- Reloads workspace files fresh
- Resets token count
- Keeps you in the same session

---

## Session Context

### What Gets Loaded

On session start, OpenClaw loads:
1. System prompt
2. `AGENTS.md` — Your rules
3. `SOUL.md` — Agent personality
4. `USER.md` — About you
5. `IDENTITY.md` — Agent identity
6. `HEARTBEAT.md` — Current tasks (if configured)

### Controlling Context Size

Large context = more tokens = more cost.

**Keep files lean:**
| File | Target Size |
|------|-------------|
| SOUL.md | < 2KB |
| USER.md | < 1KB |
| IDENTITY.md | < 500B |
| HEARTBEAT.md | < 1KB |
| AGENTS.md | < 3KB |

**Archive old content** to `memory/` folder instead of keeping everything in main files.

---

## Session Persistence

### Interactive Mode
- Session ends when you `/exit`
- History is not saved by default

### Gateway Mode (Messaging)
- Sessions persist per channel/user
- History maintained across messages
- Cleared periodically or on command

---

## Multiple Sessions

Each channel/user gets their own session:
- Telegram user A → Session 1
- Telegram user B → Session 2
- Discord channel → Session 3
- CLI → Session 4

Sessions don't share history.

---

## Session Management Commands

### List Active Sessions

```bash
# Via tool
sessions_list
```

### View Session History

```bash
# Via tool
sessions_history sessionKey="abc123" limit=20
```

### Send to Another Session

```bash
# Via tool
sessions_send sessionKey="abc123" message="Hello"
```

---

## Best Practices

### 1. Clear Regularly
Don't let context grow indefinitely. Clear after:
- Completing major tasks
- Switching topics
- Hitting token limits

### 2. Keep System Files Small
Every KB costs tokens. Be concise.

### 3. Use Memory, Not History
For things you need long-term, write to memory files. Don't rely on session history.

### 4. Monitor Token Usage
Check `/status` periodically. If costs are high, investigate context size.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| "Context too long" | `/clear` and reduce file sizes |
| Session feels slow | Large context, try clearing |
| Not remembering things | Use memory files, not session |
| Repeating itself | Clear session, might be looping |

---

[← Models](./03-MODELS.md) | [Next: Memory →](./05-MEMORY.md)
