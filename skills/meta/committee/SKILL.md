---
name: committee
description: Multi-agent discussion workflow where 3-5 Claude instances debate strategy and produce actionable plans
user-invocable: true
argument-hint: "<goal or topic>"
allowed-tools: Read, Write, Edit, Grep, Glob, Bash(git:*, mkdir:*, date:*), Task, WebSearch
---

# Committee: Multi-Agent Strategic Discussion

A workflow where 3-5 concurrent Claude instances with distinct expertise debate a goal, argue strategies, and produce actionable plans.

## When to Invoke

- Translating goals into milestones and tasks
- Evaluating whether a goal is worth pursuing
- Strategic planning requiring multiple perspectives
- Decisions where a single viewpoint is insufficient
- Quarterly planning, new initiative scoping

## Arguments

A goal, question, or strategic topic. Examples:
- `"Plan the Q2 roadmap"`
- `"Should we add feature X?"`
- `"Design the pricing model"`
- `"Evaluate build vs. buy for Y"`

---

## Protocol Overview

```
1. CHARTER      -> Define goal + constraints
2. ROUND 1      -> 3-5 agents write independent analyses (parallel)
3. SYNTHESIS 1  -> Orchestrator identifies agreements, disagreements
4. ROUND 2      -> Agents respond to synthesis (parallel) [skip if fast mode]
5. FINAL        -> Produce report + action plan
6. OUTPUT       -> Report, dissent log, proposed actions
```

### Session Modes

| Mode | Rounds | Agents | When to Use |
|------|--------|--------|-------------|
| **Fast** | 1 | 3-4 | Reversible decisions, time-sensitive |
| **Full** | 2 | 4-5 | Irreversible decisions, high stakes |
| **Minimal** | 1 | 3 | Emergency, quick gut-check |

Default: **fast mode**. Escalate to full when round 1 produces high disagreement.

---

## Step 1: Create Session

```bash
SESSION_ID=$(date +%Y-%m-%dT%H%M%S)
SESSION_DIR="private/committee/$SESSION_ID"
mkdir -p "$SESSION_DIR/rounds/round-1" "$SESSION_DIR/rounds/round-2" "$SESSION_DIR/outputs"
```

## Step 2: Write Charter

Create `$SESSION_DIR/charter.md`:

```markdown
# Committee Charter

**Goal:** [The goal or question]
**Date:** [ISO-8601]
**Constraints:**
- [Budget/resource constraints]
- [Timeline constraints]
- [Team size constraints]

**Scope:** [What's in/out of scope]

**Decision type:**
- [ ] Reversible (low risk)
- [ ] Irreversible (high risk - include regret analysis)

**Expected outputs:**
- [ ] Strategic recommendation
- [ ] Action items / issues
- [ ] Resource requirements
```

---

## Step 3: Select Committee

Choose 3-5 agents based on the goal.

### Default Committee

| Role | Agent ID | Expertise | Mandate |
|------|----------|-----------|---------|
| **Strategist** | strategist | Strategy, alignment | Is this the right goal? Alternatives? |
| **Architect** | architect | Technical design | How to build it? Tradeoffs? |
| **Financial** | financial | Costs, ROI | Can we afford it? Break-even? |
| **Growth** | growth | Users, metrics | Will users want this? How to measure? |

<!-- CUSTOMIZE: Adjust roles to match your domain -->

### Extended Committee (add for specific topics)

| Role | Agent ID | Add When |
|------|----------|----------|
| Operator | operator | Operational complexity |
| Legal | legal | Compliance, risk |
| Designer | designer | UX, brand impact |
| Domain Expert | domain | Domain-specific decisions |

---

## Step 4: Round 1 - Independent Analysis (Parallel)

Launch each agent as a background Task with:

```
You are the {ROLE} on a strategic committee.

## Your Expertise
{Role-specific context}

## Charter
{Contents of charter.md}

## Your Assignment

Produce an independent analysis. You have NOT seen what others think.

### Position
State your position (support / support-with-conditions / oppose / need-more-info)

### Analysis
- Key considerations from your expertise
- 2-3 distinct options with pros, cons, confidence (0-1)

### Recommendations
1. Top recommendation with justification
2. What would change your mind
3. Specific concerns

### Proposed Actions
If proceeding, what concrete actions? List as potential tasks.

### Red Flags
What could go wrong? What assumptions might be false?

IMPORTANT: Be direct. Disagreement is valuable. Take a clear position.
```

Save outputs to `$SESSION_DIR/rounds/round-1/{agent-id}.md`

---

## Step 5: Synthesis 1

Read all round-1 outputs and produce synthesis:

1. **Map positions**: Which agents support/oppose?
2. **Identify agreements**: What do all agree on?
3. **Identify disagreements**: Where do they differ?
4. **Rank by entropy**: Higher spread = more important to resolve
5. **Pose questions**: 3-5 questions for round 2

### Synthesis Template

```markdown
# Round 1 Synthesis

## Position Map
| Agent | Position | Confidence | Key Concern |
|-------|----------|------------|-------------|

## Agreements
- [Point all agree on]

## Disagreements (ranked by entropy)
1. **[Topic]** - Agent A says X, Agent B says Y
   - Entropy: [high/med/low]
   - Stakes: [what depends on resolving]

## Questions for Round 2
1. [Question targeting highest-entropy disagreement]
```

---

## Step 6: Round 2 - Deliberation (Parallel)

Launch agents again with:
- The charter
- Their own round-1 analysis
- ALL other agents' round-1 analyses
- The synthesis with questions

```
ANTI-CONFORMITY: Do NOT change position due to majority pressure.
Only revise if another agent identified a concrete flaw in your reasoning.

DEBATE REASONING: Identify the specific step where you diverge.
"Agent X concludes Y, but step 3 assumes Z, which fails because..."
```

---

## Step 7: Final Report

```markdown
# Committee Report: [Goal]

**Date:** [ISO-8601]
**Committee:** [agent roles]
**Consensus level:** [strong/moderate/weak/split]

## Executive Summary
[2-3 sentences]

## Recommendation
[Primary recommendation with justification]

### Supporting Arguments
1. [Argument with which agent(s) advanced it]

### Conditions
- [Conditions for recommendation to hold]

## Dissenting Opinions
[Preserved - not suppressed]

| Agent | Dissent | Strength |
|-------|---------|----------|

## Proposed Actions

| # | Title | Priority | LOE | Owner |
|---|-------|----------|-----|-------|
| 1 | [action] | [high/med/low] | [xs-xl] | [role] |

## Risk Assessment
| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|

## Session Metrics
- Agents: [count]
- Rounds: [count]
- Agreements: [count]
- Disagreements resolved: [count]
```

---

## Multi-Agent Debate Principles

| Principle | Implementation |
|-----------|---------------|
| **Diversity > quantity** | Different skills per agent. 4 is optimal. |
| **Anti-conformity** | Don't change due to majority pressure |
| **Debate reasoning** | Quote and critique specific steps |
| **Limit rounds** | 2 rounds max. Diminishing returns after. |
| **Preserve dissent** | Minority opinions recorded, not suppressed |

---

## References

Based on research:
- Du et al. (2023) - Multi-agent debate
- Free-MAD (2025) - Anti-conformity
- A-HMAD (2025) - Heterogeneous agents

Key findings:
1. 3-5 diverse agents is optimal
2. 1-2 rounds sufficient
3. Consensus-seeking harms accuracy
4. Diversity matters more than agent count
