---
name: review-pr
description: Review a GitHub pull request
user-invocable: true
disable-model-invocation: true
argument-hint: "<PR number>"
allowed-tools: Bash(gh:*), Read, Grep, Glob
---

# Pull Request Review

Review a GitHub PR for code quality, correctness, and best practices.

## Steps

### 1. Get PR Details

```bash
gh pr view $ARGUMENTS
gh pr diff $ARGUMENTS
gh pr checks $ARGUMENTS
```

### 2. Review Checklist

**Commit Quality:**
- [ ] Conventional commit format (`feat:`, `fix:`, etc.)
- [ ] Commit message explains "why" not just "what"
- [ ] Issue referenced (if applicable)

**Code Quality:**
- [ ] Follows project patterns
- [ ] No obvious bugs or security issues
- [ ] Tests added/updated for changes
- [ ] No unnecessary changes (scope creep)

**CI Status:**
- [ ] All checks passing
- [ ] No new warnings introduced

**Documentation:**
- [ ] README updated if needed
- [ ] API docs updated if endpoints changed
- [ ] Comments for complex logic

### 3. Check Specific File Types

<!-- CUSTOMIZE: Add checks for your tech stack -->

**Go code:**
- Error handling complete
- Tests use table-driven patterns
- No exported unused functions

**TypeScript/JavaScript:**
- Types properly defined
- Hooks used correctly
- No console.log left in

**Infrastructure:**
- Terraform validates
- Secrets not exposed
- Resources properly tagged

### 4. Leave Review

```bash
# Approve
gh pr review $ARGUMENTS --approve --body "LGTM! [optional comments]"

# Request changes
gh pr review $ARGUMENTS --request-changes --body "Please address: ..."

# Comment only
gh pr comment $ARGUMENTS --body "Review comments..."
```

---

## Review Output Format

```markdown
## PR Review: #$ARGUMENTS

### Summary
[Brief description of what this PR does]

### Checklist
- [x] Conventional commits
- [x] Tests passing
- [ ] Issue: [describe problem]

### Issues (Must Fix)
1. **[Issue]** - `file:line`
   - Problem: [description]
   - Suggestion: [fix]

### Suggestions (Consider)
1. **[Suggestion]** - `file:line`
   - [Optional improvement]

### Questions
1. [Clarification needed]

### Decision
- [ ] Approve
- [ ] Request changes
- [ ] Need more context
```

---

## Common Review Patterns

### Security Checks
- No hardcoded secrets
- Input validation present
- SQL injection prevented
- Auth properly checked

### Performance Checks
- No N+1 queries
- Appropriate caching
- No unnecessary loops
- Efficient data structures

### Maintainability Checks
- Clear variable names
- Functions < 50 lines
- Single responsibility
- Adequate comments
