---
name: linear-integration
description: Reference guide for using the Linear CLI integration
allowed-tools: Bash(linear:*), Bash(direnv:*)
---

# Linear CLI Integration

Reference for using Linear CLI for issue tracking.

## Setup

```bash
# Install Linear CLI (requires Go)
# See: https://github.com/jllovet/linear-cli
go install github.com/jllovet/linear-cli@latest

# Environment variables (add to .envrc)
export LINEAR_API_TOKEN="your-api-token"
export LINEAR_DEFAULT_TEAM="TEAM"  # Optional

# Load environment
direnv allow && eval "$(direnv export bash)"
```

## Quick Reference

### View Commands
```bash
linear tree                              # Show all commands
```

### Issues

```bash
# List
linear issues list --team TEAM
linear issues list --state "In Progress"
linear issues list --assignee "user@example.com"

# Get details
linear issues get --id PROJECT-123

# Create (always assign to default user)
linear issues create --title "Task name" --team TEAM \
  --assignee-id YOUR-USER-ID

# Update state
linear issues assign state --issue PROJECT-123 --to "In Progress"
linear issues assign state --issue PROJECT-123 --to "Done"

# Assign to project/cycle
linear issues assign project --issue PROJECT-123 --to "Project Name"
linear issues assign cycle --issue PROJECT-123 --to 1

# Add/remove labels
linear issues assign label --issue PROJECT-123 --to "type-feature"
linear issues unassign label --issue PROJECT-123 --from "type-feature"

# Comments
linear issues comment --id PROJECT-123 --body "Progress update..."
linear issues comments --id PROJECT-123

# Sub-issues
linear issues children --id PROJECT-123

# Statistics
linear issues stats --team TEAM --since 7d
```

### Projects & Cycles
```bash
linear projects list
linear cycles list --team TEAM
```

## Default Assignee

<!-- CUSTOMIZE: Add your user ID -->
Always use: `YOUR-USER-ID` (your-name)

## Important Notes

- **Use explicit flags** (not positional arguments)
- **Load environment first:** `direnv allow && eval "$(direnv export bash)"`

## Labels Convention

<!-- CUSTOMIZE: Add your label conventions -->

### Type Labels
- `type-feature` - New functionality
- `type-bug` - Bug fixes
- `type-chore` - Maintenance
- `type-docs` - Documentation
- `type-refactor` - Code restructuring

### Area Labels
- `area-backend` - Backend services
- `area-frontend` - Frontend apps
- `area-infrastructure` - DevOps/CI

### LOE Labels
- `loe-xs` - Extra small (< 1 hour)
- `loe-small` - Small (1-4 hours)
- `loe-med` - Medium (1-2 days)
- `loe-large` - Large (3-5 days)
- `loe-xl` - Extra large (1+ week)
