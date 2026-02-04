---
name: conventional-commit
description: Create a conventional commit with proper formatting
user-invocable: true
disable-model-invocation: true
argument-hint: "[optional commit message]"
allowed-tools: Bash(git:*)
---

# Conventional Commit Helper

Create a commit with proper formatting following the Conventional Commits specification.

## Prefixes

| Prefix | Use For |
|--------|---------|
| `feat:` | New functionality or feature |
| `fix:` | Bug fix |
| `docs:` | Documentation only changes |
| `chore:` | Maintenance (deps, config, cleanup) |
| `refactor:` | Code restructuring without behavior change |
| `test:` | Adding or updating tests |
| `style:` | Formatting, whitespace (no code change) |
| `perf:` | Performance improvements |
| `ci:` | CI/CD configuration changes |
| `build:` | Build system or dependencies |

## Format

```
<prefix>(<scope>): <description>

<body - optional>

Fixes: PROJECT-XXX
```

## Scopes (Optional)

Define scopes that match your project structure:

<!-- CUSTOMIZE: Replace with your project's scopes -->
- `api` - Backend API
- `ui` - Frontend/UI
- `db` - Database
- `infra` - Infrastructure
- `cli` - CLI tools

## Steps

1. **Review staged changes:**
   ```bash
   git diff --staged
   ```

2. **Check you're NOT on main:**
   ```bash
   git branch --show-current
   ```

3. **Run pre-commit checks** (see `_shared/pre-commit-checks.md`)

4. **Write message with proper prefix**

5. **If fixing an issue, reference it:**
   ```
   Fixes: PROJECT-123
   ```

6. **Commit using HEREDOC for multi-line messages**

## Examples

### Simple commit
```bash
git commit -m "feat: add user authentication"
```

### With scope
```bash
git commit -m "fix(api): handle null pointer in user lookup"
```

### Multi-line with HEREDOC
```bash
git commit -m "$(cat <<'EOF'
feat(api): add user registration endpoint

Implement POST /api/users endpoint with:
- Email validation
- Password hashing
- Duplicate email check

Fixes: PROJECT-123
EOF
)"
```

## Co-Author

When Claude helps write code, end commits with:
```
Co-Authored-By: Claude <noreply@anthropic.com>
```

## Specification Reference

See [conventionalcommits.org](https://www.conventionalcommits.org/) for the full specification.
