# Contributing

## Golden rule
Never push directly to `main`. Every change goes through a Pull Request (PR).

## Branch naming

**Format:** `type/initials-short-description`

### Branch types

| Type | Purpose |
|---|---|
| `feature/` | New features or functionality (frontend or backend) |
| `fix/` | Bug fixes or corrections to existing functionality |
| `refactor/` | Code restructuring or cleanup without changing behavior |
| `style/` | UI styling, layout, spacing, or visual improvements |
| `test/` | Adding or updating automated tests |
| `docs/` | Documentation updates |
| `chore/` | Maintenance, dependencies, configuration, or tooling |
| `perf/` | Performance improvements or optimizations |

### Examples
- `feature/sm-sticker-toolbar`
- `feature/ce-book-return-api`
- `fix/sm-upload-validation`
- `refactor/ce-auth-service`
- `style/sm-responsive-sidebar`
- `test/ce-borrowing-service`
- `docs/sm-api-guide`
- `chore/ce-update-readme`
- `perf/sm-query-optimization`

### Naming rules
- Use lowercase letters.
- Use hyphens to separate words.
- Include developer initials.
- Keep branch names short but descriptive.
- Create one branch per task.

### Initials
- Siobhan: `sm`
- Cire: `ce`

## Workflow
1. `git checkout main`
2. `git pull origin main`
3. `git checkout -b feature/xx-task`
4. `git add .`
5. Commit small and often.
6. `git push origin feature/xx-task`
7. Open a PR, request a review, wait for CodeRabbit + 1 approval.
8. Squash and merge the PR.
9. Run `git fetch origin feature/xx-task` and then `git log --oneline FETCH_HEAD..feature/xx-task` to check for commits that have not been pushed to the remote branch.
10. If either command fails or the log lists commits, keep both branches. Push any unpushed commits and merge them through another PR, then repeat the check before deleting either branch.
11. If the log is empty, confirm all pushed changes were included in a merged PR, then delete the remote branch.
12. `git checkout main`
13. `git pull origin main`
14. `git branch -D feature/xx-task`

## Commit messages

**Format:** `type: short description`

| Type | Purpose |
|---|---|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `refactor:` | Code restructuring |
| `style:` | Styling or formatting changes |
| `test:` | Adding or updating tests |
| `docs:` | Documentation |
| `chore:` | Setup, configuration, or maintenance |
| `perf:` | Performance improvements |

### Examples
- `feat: add sticker toolbar`
- `fix: validate uploaded file size`
- `refactor: extract auth composable`
- `style: improve sidebar spacing`
- `test: add borrowing service tests`
- `docs: update contributing guide`
- `chore: update dependencies`
- `perf: optimize book query`

## Reviews
- Review within 24h.
- Be kind, be specific, and explain your feedback.
- Don't approve your own PR.
