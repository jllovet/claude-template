---
name: code-quality
description: Cross-language code quality assessment, refactoring guidance, and tech debt management
user-invocable: true
allowed-tools: Read, Grep, Glob, Bash(git:*)
argument-hint: "[file or directory path]"
---

# Code Quality

Cross-language code quality assessment with refactoring guidance.

## When to Invoke

- Code review for quality concerns
- Refactoring planning
- Tech debt assessment
- Before significant modifications
- Learning unfamiliar code

---

## Quality Dimensions

| Dimension | Description | Weight |
|-----------|-------------|--------|
| **Correctness** | Does it work as intended? | 25% |
| **Readability** | Can others understand it? | 20% |
| **Maintainability** | Can it be safely modified? | 20% |
| **Testability** | Can it be tested in isolation? | 15% |
| **Performance** | Is it efficient enough? | 10% |
| **Security** | Are there vulnerabilities? | 10% |

---

## Code Smells

### Function-Level

| Smell | Indicator | Threshold |
|-------|-----------|-----------|
| Long function | Too many lines | > 50 lines |
| Too many parameters | Hard to call | > 5 params |
| Deep nesting | Hard to follow | > 4 levels |
| Flag arguments | Doing multiple things | boolean param |
| Dead code | Never executed | unused branches |

### Class/Module-Level

| Smell | Indicator |
|-------|-----------|
| God class | Does everything |
| Feature envy | Uses other class more than own |
| Data clumps | Same params everywhere |
| Shotgun surgery | Change requires many files |
| Divergent change | Many reasons to change |

### Codebase-Level

| Smell | Indicator |
|-------|-----------|
| Duplicate code | Copy-paste patterns |
| Circular dependencies | A depends on B depends on A |
| Inconsistent naming | Mixed conventions |
| Missing abstraction | Same logic repeated |

---

## Refactoring Patterns

### Extract Method
**When:** Long function, repeated code
```
Before: 50-line function
After:  Main function calls 3 helper functions
```

### Extract Class
**When:** Class has multiple responsibilities
```
Before: UserManager handles auth, profiles, notifications
After:  AuthService, ProfileService, NotificationService
```

### Replace Conditional with Polymorphism
**When:** Complex switch/if chains on type
```
Before: if type == "a" ... else if type == "b" ...
After:  TypeA.handle(), TypeB.handle()
```

### Introduce Parameter Object
**When:** Multiple functions take same params
```
Before: func(userId, userName, userEmail, ...)
After:  func(user User)
```

---

## Assessment Process

### 1. Read the Code

```bash
# Get file list
ls -la [path]

# Read key files
# Use Read tool
```

### 2. Check Metrics

- Function lengths
- Nesting depth
- Parameter counts
- Test coverage (if available)

### 3. Identify Issues

Rate each dimension 1-5:
- 5: Excellent
- 4: Good
- 3: Acceptable
- 2: Needs improvement
- 1: Critical issues

### 4. Prioritize Improvements

```
Priority = Impact x Frequency / Effort

High priority: High impact, often used, easy to fix
Low priority: Low impact, rarely used, hard to fix
```

---

## Output Format

```markdown
## Code Quality Assessment: [Path]

### Summary
| Dimension | Score | Notes |
|-----------|-------|-------|
| Correctness | 4/5 | ... |
| Readability | 3/5 | ... |
| Maintainability | 3/5 | ... |
| Testability | 4/5 | ... |
| Performance | 4/5 | ... |
| Security | 5/5 | ... |
| **Overall** | **3.8/5** | |

### Code Smells Identified

| Smell | Location | Severity |
|-------|----------|----------|
| Long function | `file:line` | Medium |
| Deep nesting | `file:line` | Low |

### Recommended Refactorings

1. **[Refactoring]** - Priority: High
   - Location: `file:line`
   - Current: [state]
   - Proposed: [change]
   - Effort: [Low/Med/High]

### Tech Debt Register

| Item | Severity | Effort | Priority |
|------|----------|--------|----------|
| [Issue] | High | Medium | P1 |

### Action Plan

1. [Immediate: Critical fixes]
2. [Short-term: High-priority refactoring]
3. [Long-term: Tech debt reduction]
```

---

## Language-Specific Checks

<!-- CUSTOMIZE: Add checks for your languages -->

### Go
- Error handling (no ignored errors)
- Exported names documented
- Context propagation
- Defer for cleanup

### TypeScript
- Strict mode enabled
- Types (not `any`)
- Null checks
- Async/await patterns

### Python
- Type hints
- Exception handling
- Import organization
- Docstrings

---

## Tech Debt Categories

| Category | Examples |
|----------|----------|
| **Design debt** | Poor abstractions, wrong patterns |
| **Code debt** | Smells, duplication, complexity |
| **Test debt** | Missing tests, flaky tests |
| **Doc debt** | Outdated docs, missing comments |
| **Dependency debt** | Outdated packages, vulnerabilities |
| **Infrastructure debt** | Manual processes, missing automation |
