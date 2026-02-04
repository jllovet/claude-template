---
name: architecture-analysis
description: Multi-strategy architecture analysis with Pareto front, regret minimization, and Monte Carlo risk assessment
user-invocable: true
allowed-tools: Read, Grep, Glob, Bash(git:*, jq:*), WebSearch, WebFetch
argument-hint: "<topic or issue-id>"
---

# Architecture Analysis

Structured analysis for strategic decisions with Pareto evaluation, regret minimization, and Monte Carlo risk assessment.

## When to Invoke

- Evaluating multiple architectural strategies
- Infrastructure decisions with tradeoffs
- Build vs. buy decisions
- Technology selection
- Any decision with multiple viable approaches

## Arguments

A topic or issue ID. Examples:
- `"Evaluate database options: Postgres vs MongoDB vs DynamoDB"`
- `"Compare ECS vs Lambda vs EKS"`
- `"Assess caching strategy"`
- `PROJECT-123`

---

## Execution Steps

### Step 1: Gather Context

Read strategic and technical context:
- Project roadmap and constraints
- Existing architecture
- Budget ceilings
- Team capabilities

### Step 2: Define Decision Space

Articulate:
1. **The decision** - What architectural question?
2. **Constraints** - Budget, timeline, team size
3. **Evaluation dimensions** - Axes for comparison

#### Standard Dimensions

| Dimension | Description | Measurement |
|-----------|-------------|-------------|
| **Cost** | Monthly spend | $/month |
| **Complexity** | Operational burden | Terraform files, deployment steps |
| **Safety** | Risk of bugs reaching users | Validation layers |
| **Velocity** | Development speed | Steps to production |
| **Maintainability** | Long-term burden | Hours/week maintenance |
| **Blast radius** | Failure impact | What breaks if wrong |
| **Scalability** | Growth handling | Effort for 10x/100x |
| **Reversibility** | Course correction | Migration effort |

Select 4-6 most relevant for your decision.

### Step 3: Identify Strategies

Enumerate at least 3 strategies:

- **Current/planned approach** - What's in the roadmap
- **Simpler alternative** - Minimum viable version
- **More robust alternative** - What a larger team would do
- **Unconventional alternative** - Creative reframing

For each, document:
- Description
- Cost estimate with breakdown
- Pros and cons
- Operational burden (hours/week)

---

### Step 4: Pareto Front Analysis (MANDATORY)

A strategy is **Pareto-optimal** if no other is strictly better across ALL dimensions.

#### Process

1. **Build comparison matrix** - Rate each strategy on each dimension
2. **Identify dominated strategies** - Worse in every dimension than another
3. **Identify Pareto front** - Remaining non-dominated strategies
4. **Explain tradeoffs** - What you gain/lose between Pareto options
5. **Recommend** - Given your constraints, which point is optimal?

#### Template

| Strategy | Cost | Safety | Simplicity | Velocity | Pareto-Optimal? |
|----------|------|--------|------------|----------|-----------------|
| A | Good | Fair | Excellent | Good | Yes |
| B | Poor | Excellent | Fair | Fair | Yes |
| C | Fair | Fair | Fair | Fair | No (dominated by A) |

---

### Step 5: Regret Minimization (High-Risk Only)

**Only include when decision is hard to reverse** (database choice, cloud provider, core framework).

#### Process

1. **Define scenarios** - 3-4 plausible futures

| Scenario | Description | Likelihood |
|----------|-------------|------------|
| Optimistic | Best case | Low-Med |
| Baseline | Expected | High |
| Pessimistic | Worst case | Med |
| Black swan | Unexpected shift | Low |

2. **Evaluate each strategy per scenario** - Outcome on key dimension

3. **Build regret matrix:**
```
Regret(strategy, scenario) = Best_outcome(scenario) - Outcome(strategy, scenario)
```

4. **Compute max regret per strategy:**
```
MaxRegret(strategy) = max over scenarios of Regret
```

5. **Select minimax regret:**
```
Recommended = strategy with smallest MaxRegret
```

#### Template

| Strategy | Optimistic | Baseline | Pessimistic | Max Regret |
|----------|-----------|----------|-------------|------------|
| A | 0 | $2K | $5K | **$5K** |
| B | $1K | 0 | $3K | **$3K** <- minimax |

---

### Step 6: Monte Carlo Risk Assessment (Timeline/Cost Only)

**Only include when predicting timelines or costs** where uncertainty matters.

#### Process (CLT Approximation)

1. **Identify components** - Break into independent pieces

2. **Three-point estimate each (PERT):**

| Component | Optimistic | Likely | Pessimistic | Mean | StdDev |
|-----------|-----------|--------|-------------|------|--------|
| Component 1 | a | m | b | (a+4m+b)/6 | (b-a)/6 |

3. **Aggregate:**
```
Aggregate Mean = Sum of component means
Aggregate Variance = Sum of component variances
Aggregate StdDev = sqrt(Variance)
```

4. **Compute percentiles:**

| Percentile | Z-score | Value |
|------------|---------|-------|
| P50 | 0.00 | Mean |
| P80 | 0.84 | Mean + 0.84 * StdDev |
| P90 | 1.28 | Mean + 1.28 * StdDev |

5. **Report as probabilities:**
- "50% probability within [P50]"
- "80% probability within [P80]"

---

### Step 7: Write Analysis Document

```markdown
# [Topic] Analysis

**Date:** [ISO-8601]
**Status:** Draft for review

## 1. Executive Summary
[2-3 sentence recommendation]

## 2. Context
[Key constraints, current state]

## 3. Strategy Comparison
[Summary table]

## 4. Detailed Analysis
[Per-strategy breakdown]

## 5. Pareto Front Analysis
[Matrix, tradeoffs]

## 6. Regret Analysis (if applicable)
[Scenarios, regret matrix, minimax]

## 7. Monte Carlo Assessment (if applicable)
[PERT estimates, percentiles]

## 8. Recommendation
[Chosen strategy with rationale]

## 9. Action Items
[Proposed tasks]

## 10. Pricing Sources
[Cited URLs]
```

---

## Key Principles

1. **Pareto analysis is mandatory** - Every analysis must identify the Pareto front
2. **Regret for irreversible decisions** - Include when hard to reverse
3. **Monte Carlo for quantitative targets** - Include for timeline/cost questions
4. **Cite pricing sources** - Reference actual pricing pages
5. **Quantify operational burden** - Hours/week, not just "complex"
6. **Constraints are hard limits** - Eliminate violating strategies

---

## Output Location

Save analysis to `private/drafts/[topic]-analysis.md`
