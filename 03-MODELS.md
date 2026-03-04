# 03 - Models

Choosing the right model for each task saves money and improves results.

---

## Available Models

### Anthropic (Claude)

| Model | Alias | Best For | Cost |
|-------|-------|----------|------|
| claude-opus-4-5 | `opus` | Architecture, legal, complex reasoning | $$$ |
| claude-sonnet-4-5 | `sonnet` | Code, writing, analysis | $$ |
| claude-haiku-4-5 | `haiku` | Quick tasks, simple queries | $ |

### Local (Ollama)

| Model | Alias | Best For | Cost |
|-------|-------|----------|------|
| llama3.2:3b | `local` | Heartbeats, file ops | Free |
| qwen2.5:7b | `qwen` | Better reasoning, still free | Free |
| mistral:7b | `mistral` | General purpose | Free |

### Other Providers

| Provider | Models | Cost |
|----------|--------|------|
| Google | gemini-1.5-flash, gemini-1.5-pro | Free tier |
| Groq | llama-3.1-70b, mixtral-8x7b | Free tier |
| OpenAI | gpt-4o, gpt-4o-mini | $$ |

---

## Setting Default Model

```bash
# Command line
openclaw config set model anthropic/claude-haiku-4-5

# Or in config.yaml
agents:
  defaults:
    model:
      primary: anthropic/claude-haiku-4-5
```

---

## Switching Models Mid-Session

```bash
# Use alias
/model haiku
/model sonnet
/model opus

# Use full name
/model anthropic/claude-opus-4-5

# Check current model
/status
```

---

## Model Aliases

Set up shortcuts in config:

```yaml
agents:
  defaults:
    models:
      anthropic/claude-opus-4-5:
        alias: opus
      anthropic/claude-sonnet-4-5:
        alias: sonnet
      anthropic/claude-haiku-4-5:
        alias: haiku
      ollama/llama3.2:3b:
        alias: local
      google/gemini-1.5-flash:
        alias: gemini
```

Now use:
```bash
/model opus
/model local
/model gemini
```

---

## When to Use Each Model

### The Golden Rule

| Task | Model | Why |
|------|-------|-----|
| **Writing code** | Sonnet | Best quality, fewest bugs |
| **Code review** | Sonnet | Catches subtle issues |
| **Quick questions** | Haiku | Fast, cheap, good enough |
| **Complex analysis** | Opus | Deep reasoning |
| **Heartbeats** | Ollama | Free, runs locally |
| **Summarization** | Gemini Flash | Free tier |

### Decision Tree

```
Is it code-related?
  YES → Use Sonnet (don't cheap out on code)
  NO ↓
Is it complex reasoning/architecture?
  YES → Use Opus
  NO ↓
Is it a routine check/heartbeat?
  YES → Use Ollama (free)
  NO ↓
Use Haiku (default, cheap, fast)
```

---

## Setting Up Ollama (Free Local Models)

### Install

```bash
# macOS
brew install ollama

# Start service
ollama serve
```

### Pull Models

```bash
ollama pull llama3.2:3b    # Lightweight, fast
ollama pull qwen2.5:7b     # Better reasoning
ollama pull mistral:7b     # General purpose
```

### Configure in OpenClaw

```yaml
models:
  ollama:
    enabled: true
    baseUrl: http://localhost:11434
```

### Verify

```bash
# Test Ollama directly
ollama run llama3.2:3b "Say hello"

# Use in OpenClaw
/model local
```

---

## Cost Comparison

| Model | Input (per 1M) | Output (per 1M) |
|-------|----------------|-----------------|
| Opus | $15.00 | $75.00 |
| Sonnet | $3.00 | $15.00 |
| Haiku | $0.25 | $1.25 |
| Ollama | $0.00 | $0.00 |

**Haiku is 60x cheaper than Opus.**

---

## Model Routing (Advanced)

Route different tasks to different models automatically:

```yaml
agents:
  defaults:
    routing:
      code: anthropic/claude-sonnet-4-5
      summarize: google/gemini-1.5-flash
      translate: google/gemini-1.5-flash
      heartbeat: ollama/llama3.2:3b
      default: anthropic/claude-haiku-4-5
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| "Model not found" | Check spelling, use full name |
| Ollama not responding | Run `ollama serve` |
| Wrong model being used | Check `/status`, verify config |
| Rate limited | Switch to different model/provider |

---

[← Configuration](./02-CONFIGURATION.md) | [Next: Sessions →](./04-SESSIONS.md)
