---
name: orchestrator
description: Coordinates multiple skills in workflows, managing handoffs between specialized agents
user-invocable: true
allowed-tools: Read, Grep, Glob, Bash(git:*)
---

# Orchestrator

Coordinates collaboration between specialized skills for complex, multi-step work.

## Role

- **Sequence** skills for multi-step tasks
- **Coordinate** handoffs between specialists
- **Identify** which skill to invoke when
- **Ensure** feedback loops close

## When to Use

- Complex work requiring multiple skills
- Unclear which skill to invoke
- Work spanning multiple domains
- Designing new workflows
- Post-work retrospectives

---

## Skill Map

<!-- CUSTOMIZE: Update this map with your available skills -->

| Category | Skills | Key Questions |
|----------|--------|---------------|
| **Strategic** | business-analyst, strategy-advisor | Aligned? Assumptions? |
| **Technical** | solutions-architect, security | Sound? Secure? |
| **Quality** | code-quality, qa-expert | Tested? Maintainable? |
| **Meta** | continuous-improver | How to improve? |

---

## Core Workflows

### Feature Development

```
1. Discovery:  research-issue -> strategy review
2. Design:     solutions-architect -> security review
3. Implement:  code changes
4. Review:     code-quality -> security
5. Ship:       conventional-commit -> review-pr
6. Learn:      continuous-improver
```

### Research

```
1. Scope:    Define questions -> research-issue
2. Analyze:  Strategy -> Architecture -> Domain expertise
3. Decide:   Synthesize findings
4. Document: Update docs, post to issue tracker
```

### Code Review

```
1. PR review:    review-pr -> code-quality
2. Security:     security review
3. Architecture: solutions-architect (if significant changes)
4. Approval:     Document decision
```

### Strategic Decision

```
1. Context:     Gather background
2. Committee:   Multi-agent debate (if high stakes)
3. Analysis:    Technical, financial, risk
4. Decide:      Document rationale
5. Execute:     Create action items
```

### Improvement Cycle

```
1. Observe:     Identify friction
2. Analyze:     Root cause analysis
3. Propose:     Improvement proposal
4. Approve:     Human review
5. Implement:   Make changes
6. Measure:     Track impact
```

---

## Handoff Format

When transitioning between skills:

```markdown
## Handoff: [From] -> [To]

**Context:** What was done
**Deliverable:** What was produced
**Request:** What to do next
**Constraints:** Requirements to respect
```

---

## Quick Examples

**"Add new feature"**
-> research -> design -> implement -> review -> ship

**"Security concern"**
-> security review -> architecture -> implement fix -> verify

**"Planning session"**
-> strategy -> committee -> create issues -> assign priorities

**"Improve workflows"**
-> continuous-improver -> propose changes -> implement -> measure

---

## Output Format

```markdown
## Orchestration Plan: [Goal]

| Step | Skill | Purpose | Depends On |
|------|-------|---------|------------|
| 1 | skill-a | ... | - |
| 2 | skill-b | ... | Step 1 |
| 3 | skill-c | ... | Step 2 |

**Parallel:** [skills that can run together]
**Critical path:** [sequential dependencies]
**Success criteria:** [how we know we're done]
```

---

## Workflow Selection Guide

| Situation | Workflow |
|-----------|----------|
| New feature request | Feature Development |
| Bug report | Research -> Fix -> Review |
| Strategic question | Research or Committee |
| Code changes to review | Code Review |
| Process improvement | Improvement Cycle |
| Complex decision | Committee (if high stakes) |

---

## Continuous Learning

After each workflow:
- What worked well?
- What was friction?
- What was missing?
- What should be automated?
- What skills need enhancement?

Feed learnings to `continuous-improver` for compound improvement.
