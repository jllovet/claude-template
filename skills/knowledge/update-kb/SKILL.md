---
name: update-kb
description: Update the project knowledge base with new entities, corrections, or deprecations
invocable: true
arguments:
  - name: scope
    description: "Scope of update: 'full' for comprehensive review, 'targeted' for specific entities"
    required: false
    default: "targeted"
---

# Update Knowledge Base

## Purpose

Systematically update the project knowledge base (`knowledge/entities.json`) with new facts, decisions, corrections, or deprecations discovered during the current session or through directed research.

## Protocol

Follow these phases strictly and in order:

### Phase 1: GATHER

Collect information to determine what knowledge base updates are needed.

1. **Read the current KB**:
   ```bash
   cat knowledge/entities.json
   ```

2. **Check for new information sources** (as applicable):
   - Recent commits: `git log --oneline -20`
   - Changed files: `git diff --name-only HEAD~5`
   - Current docs: Read `docs/ARCHITECTURE.md`, `docs/ROADMAP.md`
   - Open issues: `linear issues list --team TEAM`
   - Session discoveries: Review what was learned in the current session

3. **Identify candidates** for KB updates:
   - New architectural decisions
   - Discovered conventions or patterns
   - Dependency changes (additions, removals, version bumps)
   - Deprecated approaches that are no longer valid
   - Contradictions between KB entities and current code

### Phase 2: PLAN

Before making changes, plan the update:

1. **List proposed changes** in a structured format:

   | Action | Entity ID | Entity Name | Reason |
   |--------|-----------|-------------|--------|
   | ADD | `arch-002` | New Service Layer | Discovered during implementation |
   | UPDATE | `dec-001` | Database Choice | Confidence increased after benchmarks |
   | DEPRECATE | `pat-003` | Old Auth Pattern | Replaced by new JWT flow |

2. **Check for conflicts**:
   - Will any update contradict existing entities?
   - Are there relationship changes needed?
   - Do confidence scores need adjustment on related entities?

3. **Validate IDs**:
   - Ensure new entity IDs follow the prefix convention
   - Ensure IDs don't collide with existing entities
   - Ensure relationship `target_id` references point to existing entities

### Phase 3: UPDATE

Apply changes to `knowledge/entities.json`:

1. **For new entities**: Add to the `entities` array with:
   - Unique ID following prefix convention
   - At least one source
   - Appropriate confidence score
   - Relationships to existing entities where relevant
   - ISO-8601 timestamps for `created_at` and `updated_at`

2. **For updates**: Modify the existing entity:
   - Update `updated_at` timestamp
   - Adjust confidence if new evidence found
   - Add new sources
   - Update verification_status if warranted

3. **For deprecations**: Do NOT delete — instead:
   - Set `verification_status` to `"deprecated"`
   - Add a note to `description` explaining why
   - If superseded, add a `supersedes`/`superseded_by` relationship

4. **For contradictions**:
   - Mark old entity as `"disputed"`
   - Add new entity with current information
   - Create `contradicts` relationship between them
   - Document the conflict in both descriptions

5. **Update the root `updated_at`** timestamp to the current time

### Phase 4: VALIDATE

Verify the knowledge base is valid and consistent:

1. **Schema validation**:
   ```bash
   python -c "
   import json
   from jsonschema import validate
   with open('knowledge/schema.json') as s, open('knowledge/entities.json') as e:
       validate(instance=json.load(e), schema=json.load(s))
       print('Schema validation passed!')
   "
   ```

2. **Referential integrity check**:
   - All `target_id` values in relationships must reference existing entity IDs
   - All `linear_issues` entries should follow the `^[A-Z]+-[0-9]+$` pattern

3. **Consistency checks**:
   - No duplicate entity IDs
   - `updated_at` >= `created_at` for all entities
   - `deprecated` entities should have explanatory notes
   - `disputed` entities should have `contradicts` relationships

4. **Content review**:
   - Descriptions are meaningful (not placeholders)
   - Confidence scores are justified by verification_status
   - Sources are specific and traceable

### Phase 5: COMMIT

Commit the knowledge base update:

1. **Stage the file**:
   ```bash
   git add knowledge/entities.json
   ```

2. **Commit with conventional format**:
   ```bash
   git commit -m "docs: update knowledge base

   - [Summary of what was added/changed/deprecated]
   - [Number] entities added, [Number] updated, [Number] deprecated"
   ```

3. **Verify commit**:
   ```bash
   git log --oneline -1
   git diff HEAD~1 knowledge/entities.json
   ```

## Scope Options

### Full Review (`scope: full`)

Comprehensive review of the entire knowledge base:
- Read all project documentation (`docs/`)
- Compare every entity against current code
- Verify all confidence scores
- Check all relationships for accuracy
- Update stale timestamps

### Targeted Update (`scope: targeted`)

Focused update based on recent changes:
- Only process entities related to current work
- Add new entities from session discoveries
- Update confidence on recently verified facts

## Guidelines

- **Never delete entities** — deprecate them instead
- **Always provide sources** — no unsourced facts
- **Be conservative with confidence** — it's better to under-rate than over-rate
- **Maintain relationships** — isolated entities are less useful
- **Use ISO-8601 timestamps** — always, no exceptions
- **One commit per update session** — keep the history clean
- **Run validation before committing** — never commit invalid JSON

## Integration Points

This skill works well with:
- `/committee` — Use committee discussions to generate high-confidence entities
- `/code-quality` — Code review findings can become `convention` or `pattern` entities
- `/continuous-improver` — Process improvements become `process` entities
- `/architecture-analysis` — Architectural decisions become `decision` entities
