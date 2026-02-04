---
name: codebase-review
description: Multi-agent parallel codebase review for bugs, security issues, and quality gaps
user-invocable: true
allowed-tools: Read, Write, Edit, Grep, Glob, Bash(git:*, mkdir:*, date:*), Task, WebSearch
argument-hint: "[scope: full|backend|frontend|infrastructure|security]"
---

# Codebase Review: Multi-Agent Parallel Review

Parallel review where 3-4 specialized agents independently sweep the codebase for bugs, security issues, and quality gaps.

## When to Invoke

- Before a release or milestone
- After a feature sprint
- Periodic health checks (monthly/quarterly)
- Tech debt audits
- After significant refactoring

## Arguments

| Scope | Focus |
|-------|-------|
| `full` (default) | Entire codebase |
| `backend` | Backend services |
| `frontend` | Frontend applications |
| `infrastructure` | DevOps, CI/CD |
| `security` | Auth, secrets, injection vectors |

---

## Protocol Overview

```
1. SETUP       -> Session directory, charter, git state
2. SWEEP       -> 3-4 agents explore in parallel
3. SYNTHESIZE  -> Deduplicate, tier, build DAG
4. OUTPUT      -> Report with findings and action items
```

---

## Step 1: Setup

### Create Session

```bash
SESSION_ID=$(date +%Y-%m-%dT%H%M%S)
SESSION_DIR="private/codebase-review/$SESSION_ID"
mkdir -p "$SESSION_DIR/agents" "$SESSION_DIR/outputs"
```

### Capture Git State

```bash
git log --oneline -20 > "$SESSION_DIR/git-log.txt"
git status > "$SESSION_DIR/git-status.txt"
```

### Write Charter

```markdown
# Codebase Review Charter

**Date:** [ISO-8601]
**Scope:** [full|backend|frontend|infrastructure|security]
**Branch:** [current branch]
**Trigger:** [Why this review]

## Focus Areas
- [Specific concerns]
- [Recent changes]

## Out of Scope
- [Excluded areas]
```

---

## Step 2: Agent Selection

| Scope | Agents |
|-------|--------|
| full | architect, security, operator, frontend |
| backend | architect, security, operator |
| frontend | frontend, architect, security |
| infrastructure | operator, security, architect |
| security | security, architect, operator |

### Agent Roles

| Agent | Focus |
|-------|-------|
| **architect** | API correctness, data model, error handling, code smells |
| **security** | Auth, secrets, injection, dependencies |
| **operator** | Health checks, deployment, CI/CD, observability |
| **frontend** | Components, design system, tests, accessibility |

---

## Step 3: Agent Sweep (Parallel)

Launch each agent with:

```
You are the {ROLE} reviewer.

## Your Review Dimensions
{Role-specific focus}

## Charter
{charter.md contents}

## Your Assignment

Review from your perspective. For EVERY finding:

#### [F-{ROLE}-{NUMBER}] {Title}

- **Severity:** Critical | Major | Minor
- **Location:** `file/path:line` (REQUIRED)
- **Evidence:** [What you observed]
- **Impact:** [What could go wrong]
- **Fix:** [Recommendation]

## Rules
1. Every finding MUST have file:line reference
2. Only report concrete issues, not hypotheticals
3. Quality over quantity

## Output

# {ROLE} Review

**Files examined:** [count]
**Directories explored:** [list]

## Findings
[Your findings]

## Clean Areas
[Areas with no issues]

## Summary
- Critical: [count]
- Major: [count]
- Minor: [count]
```

---

## Step 4: Synthesis

### Process

1. **Collect** all findings
2. **Deduplicate** - Same file + same problem = merge
3. **Tier by severity**
4. **Build fix-ordering DAG**
5. **Compute metrics**

### Severity Definitions

| Severity | Definition | Examples |
|----------|-----------|----------|
| **Critical** | Data loss, security vulnerability, crash | SQL injection, auth bypass |
| **Major** | Incorrect behavior, performance, arch violation | Wrong status codes, N+1 queries |
| **Minor** | Code smell, missing test, style | Long functions, missing tests |

---

## Step 5: Final Report

```markdown
# Codebase Review Report

**Date:** [ISO-8601]
**Scope:** [scope]
**Agents:** [list]
**Commit:** [short hash]

## Executive Summary
[2-4 sentences: health, critical findings, actions]

## Critical Findings
[Must fix before release]

### [F-001] {Title}
- **Severity:** Critical
- **Location:** `file:line`
- **Reported by:** [agents]
- **Evidence:** [quote/description]
- **Impact:** [consequences]
- **Fix:** [recommendation]

## Major Findings
[Should fix soon]

## Minor Findings
[Fix when convenient]

## Fix-Ordering DAG

```mermaid
graph TD
    F-001["F-001: Title"]:::critical
    F-002["F-002: Title"]:::major
    F-001 --> F-002
    classDef critical fill:#dc2626
    classDef major fill:#f59e0b
    classDef minor fill:#3b82f6
```

## Metrics

| Metric | Value |
|--------|-------|
| Total findings | X |
| Critical | X |
| Major | X |
| Minor | X |

### By Agent
| Agent | Critical | Major | Minor |
|-------|----------|-------|-------|

### By Area
| Area | Critical | Major | Minor |
|------|----------|-------|-------|

## Clean Areas
[Areas with no findings]

## Proposed Actions

| # | Title | Severity | LOE |
|---|-------|----------|-----|

*Present to human for approval before creating issues*
```

---

## Review Checklists

### Architect

- [ ] API routes match docs
- [ ] Error handling complete
- [ ] No code smells (>50 line functions)
- [ ] Dependencies current

### Security

- [ ] Auth on protected endpoints
- [ ] No hardcoded secrets
- [ ] Input validated
- [ ] Dependencies scanned

### Operator

- [ ] Health checks exist
- [ ] Deployment config correct
- [ ] Logging structured
- [ ] Resource limits set

### Frontend

- [ ] Components reusable
- [ ] Tests exist
- [ ] Accessibility addressed
- [ ] Bundle size reasonable
