# Claude Skills Template

A reusable template for Claude Code skills that you can adapt to any project.

## Quick Start

1. Copy this folder to your project's `.claude/` directory
2. Customize `CLAUDE.md` with project-specific rules and context
3. Update skill files to reference your project's:
   - Issue tracker prefix (e.g., `TWA-123` → `PROJECT-123`)
   - Directory structure
   - Technology stack
   - Team conventions

## Folder Structure

```
.claude/
├── CLAUDE.md              # Project-specific instructions (customize this)
├── skills/
│   ├── _shared/           # Shared resources referenced by skills
│   │   └── pre-commit-checks.md
│   ├── git/               # Git workflow skills
│   │   ├── feature-branch/SKILL.md
│   │   └── conventional-commit/SKILL.md
│   ├── linear/            # Linear integration skills
│   │   ├── linear-integration/SKILL.md
│   │   ├── research-issue/SKILL.md
│   │   ├── loe-labeler/SKILL.md
│   │   └── progress-report/SKILL.md
│   ├── meta/              # Meta/introspection skills
│   │   ├── continuous-improver/SKILL.md
│   │   ├── committee/SKILL.md
│   │   └── orchestrator/SKILL.md
│   ├── architecture/      # Architecture analysis skills
│   │   ├── architecture-analysis/SKILL.md
│   │   └── solutions-architect/SKILL.md
│   └── review/            # Code review skills
│       ├── codebase-review/SKILL.md
│       ├── review-pr/SKILL.md
│       └── code-quality/SKILL.md
```

## Customization Guide

### Required Changes

| File | What to Change |
|------|----------------|
| `CLAUDE.md` | Project name, git conventions, tech stack, team members |
| `linear-integration` | Team prefix, default assignee ID |
| `feature-branch` | Issue prefix (e.g., `PROJECT-` instead of `TWA-`) |
| `pre-commit-checks` | Linting commands for your stack |
| `orchestrator` | Skill map matching your available skills |
| `committee` | Agent roster matching your domain |

### Optional Changes

| Skill | Customize When |
|-------|---------------|
| `architecture-analysis` | You have specific cost ceilings or constraints |
| `progress-report` | You want different metrics or time periods |
| `codebase-review` | You have different review focus areas |

## Skill Categories

### Git Workflow (`git/`)
- **feature-branch**: Create feature branches with naming conventions
- **conventional-commit**: Format commits with conventional prefixes

### Linear Integration (`linear/`)
- **linear-integration**: Reference for Linear CLI usage
- **research-issue**: Deep research protocol for issues
- **loe-labeler**: Estimate and apply level-of-effort labels
- **progress-report**: Generate progress reports from Linear + Git

### Meta/Introspection (`meta/`)
- **continuous-improver**: Self-improvement loop for skills and workflows
- **committee**: Multi-agent strategic debate
- **orchestrator**: Coordinate workflows across skills

### Architecture (`architecture/`)
- **architecture-analysis**: Pareto front, regret minimization, Monte Carlo
- **solutions-architect**: Architecture evaluation framework

### Review (`review/`)
- **codebase-review**: Multi-agent parallel code review
- **review-pr**: Pull request review checklist
- **code-quality**: Cross-language code quality assessment

## Creating New Skills

### Skill File Structure

Each skill is a single `SKILL.md` file with YAML frontmatter:

```yaml
---
name: skill-name
description: Brief description of what the skill does
user-invocable: true|false        # Can user call /skill-name?
disable-model-invocation: false   # Prevent Claude from auto-invoking?
argument-hint: "<argument format>" # Help text shown to user
allowed-tools: Tool1, Tool2       # Restrict tool access
---

# Skill Name

[Markdown documentation]
```

### Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Skill identifier (used in invocation) |
| `description` | Yes | Shown in skill list |
| `user-invocable` | No | Whether user can invoke with `/name` (default: false) |
| `disable-model-invocation` | No | Prevent auto-invocation (default: false) |
| `argument-hint` | No | Usage hint for arguments |
| `allowed-tools` | No | Restrict which tools the skill can use |

### Best Practices

1. **Single responsibility**: Each skill does one thing well
2. **Clear triggers**: Document when to invoke the skill
3. **Output format**: Define expected output structure
4. **Tool restrictions**: Only allow tools the skill needs
5. **Cross-references**: Link to related skills

## Environment Setup

### Required Environment Variables

For Linear integration, first install the CLI:
```bash
# Install Linear CLI
go install github.com/jllovet/linear-cli@latest
```

Then set required environment variables:
```bash
export LINEAR_API_TOKEN="your-token"
export LINEAR_DEFAULT_TEAM="TEAM"  # Optional
```

### Recommended Tools

- [Linear CLI](https://github.com/jllovet/linear-cli) - CLI for Linear issue tracking
- `gh` - GitHub CLI
- `jq` - JSON processing
- Language-specific linters (golangci-lint, eslint, etc.)

## License

MIT - Use and adapt freely for your projects.
