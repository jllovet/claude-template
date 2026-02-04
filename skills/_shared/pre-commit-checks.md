# Pre-Commit Checks

Run these checks **before** `git add` / `git commit`. Fix any issues before committing.

## Quick Reference

| Changed files in... | Run before committing |
|---------------------|----------------------|
| Go modules | `go fmt ./... && golangci-lint run ./...` |
| JavaScript/TypeScript | `npm run lint && npm run format` |
| Python | `black . && isort . && flake8` |
| Terraform | `terraform fmt -recursive && terraform validate` |
| JSON/YAML config | Validate syntax |

## Language-Specific Checks

### Go Code

Run in **each** Go module that has changes:

```bash
go fmt ./...
golangci-lint run ./...
```

If `golangci-lint` reports errors in files you modified, fix them. If it reports pre-existing errors in files you did **not** modify, note them but do not block your commit.

### JavaScript / TypeScript

Run in **each** package/app that has changes:

```bash
npm run lint
npm run format
# Or if using yarn:
yarn lint
yarn format
```

### Python

```bash
black .
isort .
flake8
# Or using ruff:
ruff check --fix .
ruff format .
```

### Rust

```bash
cargo fmt
cargo clippy
```

### Terraform

Run in infrastructure directory:

```bash
terraform fmt -recursive
terraform validate
```

## General Rules

1. **Fix issues in files you modified** - Don't commit code that fails linting
2. **Note pre-existing issues** - If linting fails on files you didn't touch, note them but don't block
3. **Run tests** - `make test`, `npm test`, `pytest`, etc.
4. **Check for secrets** - Never commit API keys, passwords, or credentials

## Customization

Add your project-specific checks below:

<!--
Example:
### Custom Check: Database Migrations
```bash
# Validate migration files
./scripts/validate-migrations.sh
```
-->
