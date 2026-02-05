# Project Knowledge Base

> Persistent institutional memory for AI-assisted development sessions.

---

## Purpose

The knowledge base (KB) serves as a **structured store of verified facts, decisions, and relationships** that persist across Claude Code sessions. Instead of rediscovering the same information each session, agents query the KB first and build upon what's already known.

### Benefits

- **Reduced redundancy**: No re-researching settled questions
- **Consistency**: All agents work from the same verified facts
- **Traceability**: Every fact links back to its source
- **Confidence scoring**: Know how reliable each piece of information is

---

## Entity Types

Each entity in the KB has a `type` that describes what kind of knowledge it represents:

| Type | Description | Example |
|------|-------------|---------|
| `architecture` | System design decisions and patterns | "Microservice Architecture", "Event-Driven Design" |
| `convention` | Coding standards, naming rules, workflow agreements | "REST API Naming Convention" |
| `decision` | Architectural Decision Records (ADRs) | "Use PostgreSQL over MongoDB" |
| `dependency` | External libraries, services, tools | "Redis 7.x for caching" |
| `pattern` | Recurring implementation patterns | "Repository Pattern for data access" |
| `constraint` | Hard limits, requirements, non-negotiables | "Must support 10k concurrent users" |
| `concept` | Domain concepts relevant to the project | "JWT Authentication Flow" |
| `process` | Workflow or operational procedures | "Feature Branch Workflow" |

---

## Verification Statuses

Every entity has a verification status indicating how confident we are in its accuracy:

| Status | Meaning | When to Use |
|--------|---------|-------------|
| `verified` | Confirmed through code, docs, or testing | Facts checked against source code or official docs |
| `observed` | Seen in practice but not formally verified | Noticed during code review or debugging |
| `inferred` | Logical conclusion from other facts | Deduced from patterns or related entities |
| `disputed` | Conflicting information exists | When sources disagree or facts may be outdated |
| `deprecated` | Was true but no longer applies | After migrations, refactors, or policy changes |

### Confidence Scoring

Each entity also carries a `confidence` score from 0.0 to 1.0:

| Range | Interpretation |
|-------|---------------|
| 0.9–1.0 | Near-certain — verified against source code or authoritative docs |
| 0.7–0.89 | High confidence — multiple corroborating sources |
| 0.5–0.69 | Moderate — single source or partially verified |
| 0.3–0.49 | Low — inferred or based on outdated information |
| 0.0–0.29 | Speculative — educated guess, needs verification |

**Decision-making thresholds:**
- **confidence >= 0.7**: Safe to use for implementation decisions without further research
- **confidence 0.5–0.69**: Use with caution; verify if the decision is irreversible
- **confidence < 0.5**: Must verify before using for any implementation decision

---

## Relationship Types

Entities can be connected to each other through typed relationships:

| Relationship | Meaning | Example |
|-------------|---------|---------|
| `depends_on` | Entity requires another to function | "Auth Service" depends_on "JWT Library" |
| `implements` | Entity is a concrete realization of another | "UserRepository" implements "Repository Pattern" |
| `contradicts` | Entities contain conflicting information | Two competing architectural approaches |
| `supersedes` | Entity replaces an older one | New API version supersedes old |
| `related_to` | General association | Related concepts or components |
| `part_of` | Entity is a component of a larger entity | "Login Endpoint" part_of "Auth Service" |
| `constrained_by` | Entity is limited by a constraint | "Cache TTL" constrained_by "Memory Limit" |

---

## File Structure

```
knowledge/
├── README.md          # This file — KB documentation
├── schema.json        # JSON Schema for validating entities.json
├── entities.json      # The knowledge base data
└── .gitignore         # Excludes backups, temp files
```

### `entities.json` Structure

```json
{
  "version": "1.0.0",
  "updated_at": "2026-01-01T00:00:00Z",
  "entities": [
    {
      "id": "arch-001",
      "name": "Microservice Architecture",
      "type": "architecture",
      "description": "System uses a microservice architecture with service-to-service communication via gRPC.",
      "verification_status": "verified",
      "confidence": 0.95,
      "sources": [
        {
          "type": "file",
          "reference": "docs/ARCHITECTURE.md",
          "accessed_at": "2026-01-01T00:00:00Z"
        }
      ],
      "relationships": [
        {
          "target_id": "dep-001",
          "type": "depends_on",
          "description": "gRPC used for inter-service communication"
        }
      ],
      "linear_issues": ["PROJECT-123"],
      "tags": ["backend", "infrastructure"],
      "created_at": "2026-01-01T00:00:00Z",
      "updated_at": "2026-01-01T00:00:00Z"
    }
  ]
}
```

---

## Usage

### Adding an Entity

When you discover a new fact, decision, or pattern during a session:

1. **Check for duplicates**: Search `entities.json` for existing entities with similar names or descriptions
2. **Determine type**: Choose the most appropriate entity type from the table above
3. **Assess confidence**: Rate based on source quality and verification level
4. **Add sources**: Always include at least one source (file path, issue ID, URL, or session observation)
5. **Link relationships**: Connect to existing entities where relevant
6. **Use ISO-8601 timestamps**: All dates must use ISO-8601 format

### Querying the Knowledge Base

Before starting research or implementation:

1. **Read `entities.json`** to check for existing knowledge on the topic
2. **Filter by type** if looking for specific categories (e.g., all `decision` entities)
3. **Check confidence scores** — only rely on entities with confidence >= 0.7 for implementation decisions
4. **Review relationships** to understand how entities connect
5. **Check verification status** — `disputed` or `deprecated` entities need special handling

### Validating the Knowledge Base

Use the JSON Schema to validate `entities.json`:

```python
import json

with open("knowledge/schema.json") as f:
    schema = json.load(f)
with open("knowledge/entities.json") as f:
    data = json.load(f)

from jsonschema import validate
validate(instance=data, schema=schema)
print("Valid!")
```

Or via command line:

```bash
# Using Python's jsonschema
python -c "
import json
from jsonschema import validate
with open('knowledge/schema.json') as s, open('knowledge/entities.json') as e:
    validate(instance=json.load(e), schema=json.load(s))
    print('Valid!')
"
```

---

## Guidelines

### When to Add Entities

- **Architecture decisions** that affect multiple components
- **Conventions** agreed upon by the team (or established in code review)
- **Dependencies** and their version constraints
- **Patterns** that should be consistently applied
- **Constraints** that limit implementation choices
- **Domain concepts** that are non-obvious or frequently misunderstood

### When NOT to Add Entities

- Trivial or obvious facts (e.g., "JavaScript uses semicolons")
- Temporary debugging information
- Personal preferences that aren't team conventions
- Information that changes too frequently to maintain

### Handling Contradictions

When you discover conflicting information:

1. **Do NOT silently overwrite** the existing entity
2. **Add a new entity** with the updated information and `verification_status: "observed"` or `"inferred"`
3. **Add a `contradicts` relationship** between the old and new entities
4. **Mark the old entity** as `verification_status: "disputed"`
5. **Document the conflict** in both entity descriptions
6. **Resolve during review** — use the `/update-kb` skill to reconcile contradictions with proper research

### Entity ID Conventions

Use a prefix based on entity type:

| Type | Prefix | Example |
|------|--------|---------|
| `architecture` | `arch-` | `arch-001` |
| `convention` | `conv-` | `conv-001` |
| `decision` | `dec-` | `dec-001` |
| `dependency` | `dep-` | `dep-001` |
| `pattern` | `pat-` | `pat-001` |
| `constraint` | `cst-` | `cst-001` |
| `concept` | `con-` | `con-001` |
| `process` | `proc-` | `proc-001` |

Increment the number for each new entity of that type. Check existing IDs before assigning a new one.

---

## Integration with Claude Code

### Session Start

At the beginning of each session, agents should:

1. Read `knowledge/entities.json`
2. Note any `disputed` entities that may need resolution
3. Consider relevant entities when planning work

### Session End

Before ending a session:

1. Add any new discoveries as entities
2. Update confidence scores if new evidence was found
3. Mark deprecated entities if migrations or refactors invalidated them
4. Run validation against the schema

### Skill Integration

The `/update-kb` skill provides a structured protocol for knowledge base updates:

- **GATHER**: Collect new information from code, docs, issues
- **PLAN**: Determine what entities to add, update, or deprecate
- **UPDATE**: Make changes to `entities.json`
- **VALIDATE**: Run schema validation
- **COMMIT**: Commit changes with a conventional commit message
