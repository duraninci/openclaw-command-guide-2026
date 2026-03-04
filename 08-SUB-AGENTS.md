# 08 - Sub-Agents

Spawn parallel workers to handle complex tasks.

---

## What Are Sub-Agents?

Sub-agents are separate AI sessions that:
- Run independently from your main conversation
- Can work in parallel (up to 8 by default)
- Handle long-running tasks
- Report back when done

**Use case:** You're chatting and need research done. Spawn a sub-agent to research while you continue working.

---

## Spawning Sub-Agents

### Via Conversation

```
"Spawn a sub-agent to research competitor pricing"
"Delegate the code review to a sub-agent"
"Have a sub-agent analyze this document"
```

### Via Tool

```
sessions_spawn(
  task="Research competitor pricing for ecommerce platforms",
  mode="run",
  model="anthropic/claude-haiku-4-5"
)
```

---

## Spawn Options

| Option | Values | Description |
|--------|--------|-------------|
| `mode` | `run`, `session` | One-shot vs persistent |
| `model` | Model name | Which model to use |
| `timeout` | Seconds | Max runtime |
| `cleanup` | `delete`, `keep` | Keep transcript after? |

### Mode: Run vs Session

**Run mode** (`mode="run"`):
- Completes task and exits
- Best for one-shot work
- Default for most tasks

**Session mode** (`mode="session"`):
- Stays alive for follow-ups
- Best for iterative work
- Requires manual cleanup

---

## Managing Sub-Agents

### List Active Sub-Agents

```
"Show me active sub-agents"
```

Or:
```
subagents(action="list")
```

Output:
```
Active sub-agents (2/8):
1. agent-abc123 - "Research competitor pricing" - RUNNING (5m)
2. agent-def456 - "Analyze sales data" - RUNNING (2m)
```

### Check on a Sub-Agent

```
"What's the status of the research sub-agent?"
```

### Steer a Sub-Agent

Send additional instructions:

```
subagents(action="steer", target="agent-abc123", message="Focus on Shopify pricing specifically")
```

### Kill a Sub-Agent

```
"Kill the research sub-agent"
```

Or:
```
subagents(action="kill", target="agent-abc123")
```

---

## Sub-Agent Patterns

### Pattern 1: Research While Working

```
You: "Spawn a sub-agent to research QSBS tax rules"
Agent: "Sub-agent spawned. Continuing with your current task..."

[Later]
Sub-agent: "Research complete. Found 5 key QSBS requirements..."
```

### Pattern 2: Parallel Processing

```
You: "I have 5 contracts to review. Spawn sub-agents for each"
Agent: "Spawning 5 sub-agents for parallel review..."

[All complete in parallel, faster than sequential]
```

### Pattern 3: Long-Running Task

```
You: "Have a sub-agent enrich this lead list. It might take an hour."
Agent: "Sub-agent spawned with 2-hour timeout..."

[You disconnect, sub-agent continues]
[Reports back when done via message channel]
```

---

## Capacity Management

Default: 8 concurrent sub-agents

Check capacity:
```
subagents(action="list")
```

Output:
```
Capacity: 3/8 active, 5 available
```

If at capacity, either:
- Wait for one to complete
- Kill a stale sub-agent
- Increase limit in config

---

## Best Practices

### 1. Use for Parallelizable Work
Good: "Research these 5 companies"
Bad: "Build this feature step by step" (sequential, use main agent)

### 2. Set Appropriate Timeouts
```
sessions_spawn(task="...", timeout=3600)  # 1 hour for big tasks
```

### 3. Keep = Debug
If sub-agent fails, use `cleanup="keep"` to see transcript:
```
sessions_spawn(task="...", cleanup="keep")
```

### 4. Checkpoint Long Tasks
For tasks > 30 minutes, instruct sub-agent to:
- Commit progress to git
- Write status to files
- Send checkpoint messages

### 5. Model Selection
Use cheaper models for sub-agent work when possible:
```
sessions_spawn(task="...", model="anthropic/claude-haiku-4-5")
```

---

## Sub-Agent Communication

### Sub-Agent → Main Session

Sub-agents can send updates:
```
sessions_send(sessionKey="main", message="Completed 50% of analysis")
```

### Main Session → Sub-Agent

Steer with additional instructions:
```
subagents(action="steer", target="agent-123", message="Prioritize pricing data")
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| "Capacity full" | Kill stale agents, wait for completion |
| Sub-agent stuck | Kill and respawn |
| No output | Check logs, use cleanup="keep" |
| Wrong model | Explicitly set model in spawn |
| Timeout | Increase timeout, or break into smaller tasks |

---

## Advanced: Orchestration

For complex multi-agent workflows, see [RookOS](https://github.com/duraninci/rookos) — a command center for managing sub-agent swarms.

---

[← Messaging Channels](./07-MESSAGING-CHANNELS.md) | [Next: Cron & Automation →](./09-CRON-AND-AUTOMATION.md)
