# 09 - Cron & Automation

Schedule tasks, set reminders, and automate workflows.

---

## Overview

OpenClaw supports:
- **Cron jobs** — Scheduled tasks that run automatically
- **Heartbeats** — Periodic check-ins
- **Reminders** — One-time future triggers

---

## Cron Jobs

### List Cron Jobs

```bash
/cron
```

Or in conversation:
```
"Show me my scheduled tasks"
```

### Create Cron Job

```bash
/cron add "0 9 * * *" "Send me a daily briefing"
```

Format: `/cron add "<schedule>" "<task>"`

### Cron Schedule Format

```
┌───────────── minute (0-59)
│ ┌───────────── hour (0-23)
│ │ ┌───────────── day of month (1-31)
│ │ │ ┌───────────── month (1-12)
│ │ │ │ ┌───────────── day of week (0-6, Sun-Sat)
│ │ │ │ │
* * * * *
```

### Common Schedules

| Schedule | Meaning |
|----------|---------|
| `0 9 * * *` | Every day at 9:00 AM |
| `0 9 * * 1-5` | Weekdays at 9:00 AM |
| `*/30 * * * *` | Every 30 minutes |
| `0 */2 * * *` | Every 2 hours |
| `0 9 * * 1` | Every Monday at 9:00 AM |
| `0 0 1 * *` | First day of month at midnight |

### Delete Cron Job

```bash
/cron delete <job-id>
```

### Cron Options

```bash
/cron add "0 9 * * *" "Daily briefing" --model haiku --channel telegram
```

| Option | Description |
|--------|-------------|
| `--model` | Model to use |
| `--channel` | Where to send output |
| `--timezone` | TZ for schedule |

---

## Heartbeats

Heartbeats are periodic check-ins that let your agent proactively help.

### How Heartbeats Work

1. Gateway sends heartbeat prompt at interval
2. Agent checks `HEARTBEAT.md`
3. If nothing to do → responds `HEARTBEAT_OK`
4. If action needed → takes action or alerts you

### Configure Heartbeat

```yaml
# config.yaml
heartbeat:
  every: 1h                      # How often
  model: ollama/llama3.2:3b      # Use free model
  prompt: "Check HEARTBEAT.md. If nothing needs attention, reply HEARTBEAT_OK."
```

### HEARTBEAT.md

Create a file with current tasks and reminders:

```markdown
# HEARTBEAT.md

## Current Tasks
- [ ] Follow up with client by 3pm
- [ ] Check if build completed

## Reminders
- Meeting at 2pm today
- Submit report by Friday

## Periodic Checks
- Every morning: Check email for urgent items
- Every 4 hours: Check build status
```

### Heartbeat Best Practices

1. **Use free models** — Ollama or Gemini Flash
2. **Keep HEARTBEAT.md small** — < 1KB
3. **Be specific** — Clear conditions for action
4. **Don't overdo it** — 30min-1hr is usually enough

---

## Reminders

One-time future notifications.

### Set Reminder

```
"Remind me in 20 minutes to check the build"
"Remind me tomorrow at 9am about the meeting"
"Remind me on March 15 to file taxes"
```

### Cancel Reminder

```
"Cancel my reminder about the build"
```

### List Reminders

```
"What reminders do I have?"
```

---

## Automation Examples

### Daily Briefing

```bash
/cron add "0 8 * * 1-5" "Give me a briefing: check calendar, email, and news"
```

### Hourly Inbox Check

```bash
/cron add "0 * * * *" "Check inbox for urgent emails and alert me"
```

### Weekly Report

```bash
/cron add "0 17 * * 5" "Summarize what we accomplished this week"
```

### Build Monitor

```bash
/cron add "*/15 * * * *" "Check if GitHub Actions build passed for main repo"
```

---

## Advanced: Cron with Sub-Agents

For heavy cron jobs, spawn sub-agents:

```markdown
# In HEARTBEAT.md

## Nightly Tasks (run at 2am)
If it's 2am, spawn sub-agents for:
1. Lead enrichment batch
2. Report generation
3. Data cleanup
```

---

## Timezone Handling

### Set Timezone

```yaml
# config.yaml
timezone: America/New_York
```

### Check Current Time

```
"What time is it?"
/status
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Cron not firing | Check timezone, verify schedule |
| Wrong time | Set timezone in config |
| Heartbeat burning tokens | Use ollama/local model |
| Duplicate runs | Only one gateway instance |
| Missed cron | Check if gateway was running |

---

## Best Practices

### 1. Use Local Models for Heartbeats
```yaml
heartbeat:
  model: ollama/llama3.2:3b  # Free!
```

### 2. Keep Heartbeat File Small
Don't load entire memory. Just current tasks.

### 3. Stagger Cron Jobs
Don't run everything at :00. Spread them out:
```
0 8 * * *    # 8:00
15 9 * * *   # 9:15
30 10 * * *  # 10:30
```

### 4. Deliver to Appropriate Channel
```bash
/cron add "0 9 * * *" "Daily briefing" --channel telegram
```

### 5. Monitor Cron Costs
Heavy cron jobs add up. Use `/status` to track.

---

[← Sub-Agents](./08-SUB-AGENTS.md) | [Next: Debugging →](./10-DEBUGGING.md)
