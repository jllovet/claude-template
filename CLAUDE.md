# [Project Name] - Claude Context

> Customize this file with your project's specific rules, conventions, and context.

---

## Critical Rules

These rules are **non-negotiable** and must be followed at all times:

| Rule | Details |
|------|---------|
| **Sync before branching** | ALWAYS fetch and pull from `origin/main` before creating a feature branch |
| **Feature branches required** | ALL code changes must be on a feature branch. NEVER commit directly to `main` |
| **Branch naming** | `feature/<issue-id>-<short-description>` (e.g., `feature/PROJECT-123-add-auth`) |
| **Read before edit** | ALWAYS read existing code before modifying it |
| **Conventional commits** | Use `feat:`, `fix:`, `chore:`, `refactor:`, `docs:` prefixes |
| **ISO-8601 dates** | ALWAYS use ISO-8601 format for dates and timestamps |

**Before ANY code change, verify:**
```bash
git fetch origin main && git branch --show-current  # Must NOT be "main"
```

---

## Project Overview

<!-- Customize this section with your project's context -->

**Project:** [Your project name]
**Description:** [Brief description]
**Tech Stack:** [List your technologies]
**Team Size:** [Solo developer / Small team / etc.]

---

## Key Documentation

<!-- Update paths to match your project structure -->

| Document | Location |
|----------|----------|
| Architecture | `docs/ARCHITECTURE.md` |
| Roadmap | `docs/ROADMAP.md` |
| API Docs | `docs/api/` |
| Knowledge Base | `knowledge/` |

---

## Knowledge Base

The project maintains a persistent knowledge base in `knowledge/` that serves as institutional memory across Claude Code sessions.

### How to Use

- **Before research**: Query `knowledge/entities.json` for existing knowledge on the topic
- **Confidence thresholds**: Entities with confidence >= 0.7 are safe to use for implementation decisions; lower confidence entities should be verified first
- **After discoveries**: Add new entities using the `/update-kb` skill
- **Contradictions**: Never silently overwrite — use `contradicts` relationships and `disputed` status

See `knowledge/README.md` for full documentation on entity types, verification statuses, and guidelines.

---

## Issue Tracker Integration

<!-- Customize for your issue tracker (Linear, Jira, GitHub Issues) -->

### Linear CLI Setup

```bash
# Install Linear CLI (requires Go)
go install github.com/jllovet/linear-cli@latest

# Environment variables
export LINEAR_API_TOKEN="your-token"
export LINEAR_DEFAULT_TEAM="TEAM"

# Load environment
direnv allow && eval "$(direnv export bash)"
```

See: https://github.com/jllovet/linear-cli

### Common Commands

```bash
# List issues
linear issues list --team TEAM

# Get issue details
linear issues get --id PROJECT-123

# Create issue
linear issues create --title "Task name" --team TEAM --assignee-id YOUR-USER-ID

# Update state
linear issues assign state --issue PROJECT-123 --to "In Progress"

# Add comment
linear issues comment --id PROJECT-123 --body "Progress update..."
```

### Default Assignee

Always assign issues to: `YOUR-USER-ID` (your-name)

---

## Autonomous Permissions

Claude may perform these operations **without asking for confirmation**:

### Environment Setup
| Action | Examples |
|--------|----------|
| **direnv** | `direnv allow`, `eval "$(direnv export bash)"` |

### Git Operations (Safe)
| Action | Examples |
|--------|----------|
| **Fetch** | `git fetch origin main` |
| **Pull** | `git pull origin main` |
| **Branch** | `git checkout -b feature/...` |
| **Status** | `git status`, `git log`, `git diff` |
| **Commit** | `git add`, `git commit` (on feature branches only) |
| **Push** | `git push -u origin <feature-branch>` (feature branches only) |

### Issue Tracker (All Commands)
| Action | Examples |
|--------|----------|
| **Read** | List, get, search issues |
| **Create** | Create new issues |
| **Update** | Update states, assignments |
| **Comment** | Post progress updates |

**Requires confirmation:**
- Creating follow-up issues
- Modifying labels (especially permission labels)
- Deleting issues
- Any destructive or irreversible actions

---

## Labels

<!-- Customize labels for your project -->

### Type Labels
| Label | Use For |
|-------|---------|
| `type-feature` | New functionality |
| `type-bug` | Bug fixes |
| `type-chore` | Maintenance work |
| `type-docs` | Documentation |
| `type-refactor` | Code restructuring |

### Area Labels
| Label | Use For |
|-------|---------|
| `area-backend` | Backend services |
| `area-frontend` | Frontend applications |
| `area-infrastructure` | DevOps, CI/CD |

### Level of Effort Labels
| Label | Estimate |
|-------|----------|
| `loe-xs` | < 1 hour |
| `loe-small` | 1-4 hours |
| `loe-med` | 1-2 days |
| `loe-large` | 3-5 days |
| `loe-xl` | 1+ week |

---

## Development Patterns

### Branching Strategy

**All development work must be done on feature branches.** Never commit directly to `main`.

```bash
# Before creating a branch, always sync:
git fetch origin main && git checkout main && git pull origin main

# Create branch
git checkout -b feature/PROJECT-123-description
```

### Commits

- Conventional commits format (`feat:`, `fix:`, `chore:`, etc.)
- Link issue numbers in commit messages when applicable

### Pre-Commit Checks

See `skills/_shared/pre-commit-checks.md` for language-specific checks.

### Pull Requests

- Link issue in PR description
- Include test plan
- Keep changes focused and reviewable

---

## Workflow Orchestration

<!-- Source: https://paddo.dev/blog/claude-code-team-tips/ -->

### 1. Plan Mode Default

- Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions)
- If something goes sideways, STOP and re-plan immediately - don't keep pushing
- Use plan mode for verification steps, not just building
- Write detailed specs upfront to reduce ambiguity

### 2. Subagent Strategy

- Use subagents liberally to keep main context window clean
- Offload research, exploration, and parallel analysis to subagents
- For complex problems, throw more compute at it via subagents
- One task per subagent for focused execution

### 3. Self-Improvement Loop

- After ANY correction from the user: update `tasks/lessons.md` with the pattern
- Write rules for yourself that prevent the same mistake
- Ruthlessly iterate on these lessons until mistake rate drops
- Review lessons at session start for relevant project

### 4. Verification Before Done

- Never mark a task complete without proving it works
- Diff behavior between main and your changes when relevant
- Ask yourself: "Would a staff engineer approve this?"
- Run tests, check logs, demonstrate correctness

### 5. Demand Elegance (Balanced)

- For non-trivial changes: pause and ask "is there a more elegant way?"
- If a fix feels hacky: "Knowing everything I know now, implement the elegant solution"
- Skip this for simple, obvious fixes - don't over-engineer
- Challenge your own work before presenting it

### 6. Autonomous Bug Fixing

- When given a bug report: just fix it. Don't ask for hand-holding
- Point at logs, errors, failing tests - then resolve them
- Zero context switching required from the user
- Go fix failing CI tests without being told how

---

## Task Management

1. **Plan First**: Write plan to `tasks/todo.md` with checkable items
2. **Verify Plan**: Check in before starting implementation
3. **Track Progress**: Mark items complete as you go
4. **Explain Changes**: High-level summary at each step
5. **Document Results**: Add review section to `tasks/todo.md`
6. **Capture Lessons**: Update `tasks/lessons.md` after corrections

---

## Core Principles

- **Simplicity First**: Make every change as simple as possible. Impact minimal code.
- **No Laziness**: Find root causes. No temporary fixes. Senior developer standards.
- **Minimal Impact**: Changes should only touch what's necessary. Avoid introducing bugs.

---

## Technology-Specific Guidelines

<!-- Add sections for your tech stack -->

### [Language/Framework 1]

- Key patterns to follow
- Important conventions
- Testing approach

### [Language/Framework 2]

- Key patterns to follow
- Important conventions
- Testing approach

---

## Guard Rails for Autonomous Work

| Guard | Implementation |
|-------|----------------|
| **Feature branch required** | All code changes on feature branches |
| **No direct push to main** | Branch protection |
| **Required reviews** | All PRs reviewed before merge |
| **Tests must pass** | CI gates on PRs |
| **Audit trail** | Actions logged as issue comments |
| **Scope limits** | Only modify files relevant to the issue |

---

## Session-End Practices

### Invoke Continuous Improver After Complex Sessions

After completing a complex session, invoke `/continuous-improver` to:
1. Analyze the session for improvement opportunities
2. Propose skill/instruction enhancements
3. Track compound improvement metrics

**Triggers for invocation:**
- Session involved 10+ tool calls
- Multiple skills were used
- Friction was encountered
- New patterns discovered
- Workflow gaps identified

---

## Quick Reference

### Workflow for Issues

1. **Sync with remote** - `git fetch origin main && git pull origin main`
2. **Create feature branch** - `git checkout -b feature/PROJECT-123-description`
3. **Read issue details** - Understand requirements
4. **Post research summary** - Document findings as comments
5. **Implement** - Write code, tests
6. **Create PR** - Link to issue
7. **Update issue state** - Move to Done when complete

### Conventional Commit Prefixes

| Prefix | Use For |
|--------|---------|
| `feat:` | New functionality |
| `fix:` | Bug fix |
| `docs:` | Documentation only |
| `chore:` | Maintenance |
| `refactor:` | Code restructuring |
| `test:` | Tests |
