# 05 - Memory

Persistent memory that survives sessions.

---

## How Memory Works

OpenClaw uses files for memory, not databases:
- `MEMORY.md` — Long-term curated memory
- `memory/` folder — Daily notes, reference files

Memory is searched semantically, not loaded entirely.

---

## Memory Structure

```
~/clawd/
├── MEMORY.md              # Long-term memory (curated)
└── memory/
    ├── 2026-03-04.md      # Today's notes
    ├── 2026-03-03.md      # Yesterday
    ├── people.md          # Reference: key people
    ├── projects.md        # Reference: active projects
    └── business.md        # Reference: business context
```

---

## Memory Search

Don't load entire files. Search for what you need:

```
# In conversation
"Search memory for what we discussed about the API integration"
```

OpenClaw uses `memory_search` to find relevant snippets:
```
memory_search query="API integration discussion"
```

Then pulls specific lines with `memory_get`:
```
memory_get path="memory/2026-03-04.md" from=45 lines=20
```

---

## Writing to Memory

### Automatic
OpenClaw can write to memory when instructed:
```
"Remember that the client prefers weekly updates"
```

### Manual (In AGENTS.md)
Configure what gets saved:
```markdown
## Memory Rules
- Save decisions to memory/YYYY-MM-DD.md
- Update MEMORY.md with significant learnings
- Don't store secrets unless asked
```

---

## MEMORY.md vs Daily Files

| File | Purpose | When to Use |
|------|---------|-------------|
| `MEMORY.md` | Curated long-term | Important decisions, learnings, preferences |
| `memory/YYYY-MM-DD.md` | Daily raw notes | What happened today, working notes |

**Flow:**
1. Daily notes go to `memory/YYYY-MM-DD.md`
2. Periodically review and promote to `MEMORY.md`
3. Archive old daily files

---

## Memory File Templates

### MEMORY.md

```markdown
# MEMORY.md — Long-Term Memory

## About My Human
- Name: [Name]
- Prefers: Direct communication, no fluff
- Timezone: America/New_York

## Key Decisions
- 2026-03-01: Chose Shopify Plus over BigCommerce for scalability
- 2026-02-15: Standardized on Haiku for routine tasks

## Lessons Learned
- Always checkpoint sub-agent work
- Clear sessions after major tasks to reduce cost

## Active Projects
- Project A: Building ecommerce migration tool
- Project B: Lead enrichment automation
```

### Daily File (memory/2026-03-04.md)

```markdown
# March 4, 2026

## Morning
- Reviewed API documentation
- Fixed rate limit issue in enrichment script

## Afternoon
- Meeting with client about timeline
- Decision: Push launch to March 15

## Notes
- Client contact: john@example.com
- Budget approved for additional API costs
```

---

## Reference Files

For static information that doesn't change daily:

### memory/people.md
```markdown
# Key People

## Team
- Sarah: Marketing lead, prefers Slack
- Mike: Dev lead, technical decisions

## Clients
- Acme Corp: John (CEO), Sarah (Marketing)
```

### memory/projects.md
```markdown
# Active Projects

## Project Alpha
- Status: In development
- Deadline: March 30
- Owner: Mike
```

---

## Searching Memory

### Via Conversation
```
"What did we decide about pricing?"
"Find notes about the client meeting last week"
```

### Via Tool (Technical)
```
memory_search query="pricing decision"
```

Returns:
```json
{
  "results": [
    {
      "path": "memory/2026-03-01.md",
      "startLine": 45,
      "snippet": "Decision: Set pricing at $500/month minimum...",
      "score": 0.89
    }
  ]
}
```

---

## Best Practices

### 1. Keep MEMORY.md Curated
Don't dump everything. Only significant, long-term information.

### 2. Use Daily Files for Raw Notes
Capture everything daily, curate later.

### 3. Search, Don't Load
Use `memory_search` instead of loading entire files.

### 4. Regular Review
Weekly: Review daily files, update MEMORY.md.

### 5. Archive Old Files
Move old daily files to `memory/archive/` after 30 days.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Not finding memories | Check file paths, rebuild index |
| Memory too large | Archive old content |
| Not remembering | Ensure write rules in AGENTS.md |
| Search returning wrong results | Be more specific in queries |

---

[← Sessions](./04-SESSIONS.md) | [Next: Tools & Skills →](./06-TOOLS-AND-SKILLS.md)
