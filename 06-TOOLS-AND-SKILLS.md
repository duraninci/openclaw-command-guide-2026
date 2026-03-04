# 06 - Tools & Skills

Built-in tools and custom skill extensions.

---

## Built-in Tools

OpenClaw comes with these tools:

### File Operations
| Tool | What It Does |
|------|--------------|
| `read` | Read file contents |
| `write` | Create/overwrite files |
| `edit` | Make precise edits to files |

### Execution
| Tool | What It Does |
|------|--------------|
| `exec` | Run shell commands |
| `process` | Manage background processes |

### Web
| Tool | What It Does |
|------|--------------|
| `web_search` | Search the web (Brave API) |
| `web_fetch` | Fetch URL content as markdown |
| `browser` | Control web browser |

### Memory
| Tool | What It Does |
|------|--------------|
| `memory_search` | Search memory files semantically |
| `memory_get` | Read specific lines from memory |

### Sessions
| Tool | What It Does |
|------|--------------|
| `sessions_spawn` | Spawn sub-agent |
| `sessions_list` | List active sessions |
| `sessions_send` | Send message to session |
| `subagents` | Manage sub-agents |

### Messaging
| Tool | What It Does |
|------|--------------|
| `message` | Send messages via channels |
| `tts` | Text to speech |

### Other
| Tool | What It Does |
|------|--------------|
| `image` | Analyze images |
| `nodes` | Control paired devices |
| `canvas` | Present visual content |

---

## Using Tools

Tools are called automatically based on your request:

```
You: "Read the contents of config.yaml"
→ OpenClaw uses `read` tool

You: "Search for information about API rate limits"
→ OpenClaw uses `web_search` tool

You: "Run npm install"
→ OpenClaw uses `exec` tool
```

---

## Skills

Skills are specialized instructions for specific tasks.

### What's a Skill?

A skill is a `SKILL.md` file that teaches OpenClaw how to handle certain requests:
- Contract review
- GitHub operations
- Weather lookups
- PDF manipulation
- And more...

### Skill Location

```
~/clawd/skills/
├── github/
│   └── SKILL.md
├── weather/
│   └── SKILL.md
└── pdf/
    └── SKILL.md
```

### How Skills Work

1. You make a request
2. OpenClaw checks skill descriptions
3. If a skill matches, it loads that `SKILL.md`
4. Follows the skill's instructions

### Example: Weather Skill

```markdown
# SKILL.md

## Description
Get current weather and forecasts via wttr.in

## Usage
When user asks about weather:
1. Use web_fetch to get wttr.in/{location}?format=3
2. Parse and present nicely
```

---

## Installing Skills

### From GitHub

```bash
# Clone to skills folder
git clone https://github.com/user/skill-name ~/clawd/skills/skill-name
```

### Manually

1. Create folder: `~/clawd/skills/my-skill/`
2. Create `SKILL.md` with instructions
3. Restart or reload session

### From ClawHub

Browse community skills at [clawhub.com](https://clawhub.com)

---

## Creating Custom Skills

### Basic Structure

```
my-skill/
├── SKILL.md          # Required: Instructions
├── examples/         # Optional: Example files
└── templates/        # Optional: Templates
```

### SKILL.md Template

```markdown
# My Skill

## Description
One-line description for matching.

## When to Use
- Trigger condition 1
- Trigger condition 2

## Instructions
Step-by-step guide for the agent:
1. First, do this
2. Then, do that
3. Finally, return this format

## Examples
### Example 1
Input: "..."
Output: "..."
```

---

## Skill Best Practices

### 1. Clear Trigger Description
The description determines when the skill loads. Be specific:
```markdown
## Description
Generate Excel reports from CSV data with charts and formatting.
```

### 2. Step-by-Step Instructions
Don't be vague. Tell the agent exactly what to do:
```markdown
## Instructions
1. Read the input CSV with pandas
2. Create pivot table for summary
3. Generate chart using matplotlib
4. Save as .xlsx with openpyxl
```

### 3. Include Examples
Show expected input/output:
```markdown
## Examples
Input: "Create report from sales.csv"
Output: sales_report.xlsx with summary sheet and chart
```

---

## Checking Available Skills

In conversation:
```
"What skills do you have available?"
```

Or check the folder:
```bash
ls ~/clawd/skills/
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Skill not triggering | Check description matches request |
| Wrong skill loading | Make descriptions more specific |
| Skill errors | Check SKILL.md syntax |
| Can't find skill | Verify path in skills/ folder |

---

[← Memory](./05-MEMORY.md) | [Next: Messaging Channels →](./07-MESSAGING-CHANNELS.md)
