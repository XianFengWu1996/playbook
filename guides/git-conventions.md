# Git & Commit Conventions

> Consistent git hygiene makes it easier to understand what changed, why, and when. These conventions apply to every project.

---

## Branching Strategy

```
main          ← production-ready code only. Never commit directly.
dev           ← integration branch. All features merge here first.
feature/xxx   ← individual feature or task branches
fix/xxx       ← bug fix branches
chore/xxx     ← non-feature work (deps, config, refactoring)
```

- Never push directly to `main`
- `main` is only updated via merge from `dev` when ready to deploy
- Create a new branch for every task in `TASKS.md`
- Branch names are lowercase, hyphen-separated, and descriptive

```bash
# ✅ Good branch names
feature/user-authentication
feature/dashboard-overview
fix/login-redirect-loop
chore/update-dependencies

# ❌ Bad branch names
feature/stuff
my-changes
fix
```

---

## Commit Message Format

Use **Conventional Commits** format. This makes the history scannable and enables automated changelogs.

```
<type>(<scope>): <short description>

[optional body]

[optional footer]
```

### Types
| Type | When to use |
|------|------------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `test` | Adding or updating tests |
| `refactor` | Code change that isn't a fix or feature |
| `chore` | Dependency updates, config changes, tooling |
| `docs` | Documentation only |
| `style` | Formatting, whitespace (no logic change) |
| `perf` | Performance improvement |

### Examples
```bash
# ✅ Good commits
feat(auth): add sign up form with email validation
fix(dashboard): correct pagination offset calculation
test(auth): add tests for login error states
chore: update shadcn/ui to latest version
refactor(user-service): extract email sending to separate function

# ❌ Bad commits
fix stuff
update
wip
changes
```

### Rules
- Subject line is 72 characters or less
- Use the imperative mood: "add feature" not "added feature"
- No period at the end of the subject line
- Reference task numbers where relevant: `feat(posts): add creation flow (TASK-12)`

---

## Commit Hygiene

- **One logical change per commit.** Don't bundle unrelated changes.
- **Commit working code.** Never commit something that breaks the build or tests.
- **No console.logs, no commented-out code, no debug artifacts** in commits.
- Run `tsc --noEmit` and tests before committing.
- Keep commits small and focused — easier to review, easier to revert.

---

## Pull Requests (when working with a team)

- PR title follows the same Conventional Commits format as commit messages.
- PR description includes: what changed, why, and how to test it.
- Link to the relevant task in `TASKS.md`.
- All tests must pass before merging.
- Squash merge feature branches into `dev` to keep history clean.

---

## .gitignore Essentials

Always include these in every project:

```
# Environment
.env
.env.local
.env.*.local

# Dependencies
node_modules/

# Next.js
.next/
out/

# Build
dist/
build/

# OS
.DS_Store
Thumbs.db

# Editor
.vscode/
.idea/
*.swp

# Logs
*.log
npm-debug.log*
```

---

## What Never Goes in Git

- `.env` files or any file containing secrets
- `node_modules/`
- Build output (`/.next`, `/dist`, `/out`)
- OS or editor files (`.DS_Store`, `.idea/`)
- Any file containing API keys, passwords, or tokens
