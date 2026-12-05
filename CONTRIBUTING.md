# Contributing

## Golden rule

Never push directly to `main`. Every change goes through a Pull Request (PR).

## Branch naming

**Format:** `type/initials-short-description`

### Branch types

| Type | Purpose |
|---|---|
| `feature/` | New features or functionality |
| `fix/` | Bug fixes |
| `refactor/` | Code cleanup without changing behavior |
| `style/` | UI styling and layout improvements |
| `test/` | Adding or updating tests |
| `docs/` | Documentation updates |
| `chore/` | Maintenance and configuration |
| `perf/` | Performance improvements |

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
- Separate words with hyphens.
- Include your initials.
- Keep names short and descriptive.
- Create one branch per task.

### Initials

- Siobhan: `sm`
- Cire: `ce`

## Workflow

### 1. Create a branch

Always start with the latest `main`.

```bash
git checkout main
git pull origin main
git checkout -b feature/xx-task
```

### 2. Make and commit changes

```bash
git add .
git commit -m "feat: add sticker toolbar"
```

Commit small and often.

### 3. Push your branch

For the first push:

```bash
git push -u origin feature/xx-task
```

For future updates:

```bash
git push
```

### 4. Open a Pull Request

- Create a PR from your branch into `main`.
- Add a clear description.
- Request a review.
- Wait for CodeRabbit and at least one human approval.

### 5. Address review comments

If CodeRabbit or a reviewer requests changes:

1. Make the fixes in your existing branch.
2. Test your changes.
3. Commit and push again.

```bash
git add .
git commit -m "fix: address review suggestions"
git push
```

Your existing PR updates automatically. No new PR is needed.

If your push is rejected because the remote branch has new commits:

```bash
git pull --rebase origin feature/xx-task
git push
```

Resolve any conflicts before pushing.

### 6. Merge your PR

Once all requested changes are addressed, approvals are complete, and checks pass:

- Squash and merge into `main`.
- Delete the remote branch (GitHub may do this automatically).

### 7. Clean up your local branch

After merging:

```bash
git checkout main
git pull origin main
```

Check whether your local feature branch still has changes not included in `main`:

```bash
git diff main feature/xx-task
```

- If there is no output, delete your local branch.
- If differences appear, review them and preserve any unfinished work.

```bash
git branch -D feature/xx-task
```

**Note:** After a squash merge, Git may not recognize the original feature branch commits as merged. Always check for remaining work before deleting the branch.

If the remote branch has already been deleted, don't recreate it unless you still have unmerged work that needs to be pushed.

## Commit messages

**Format:** `type: short description`

| Type | Purpose |
|---|---|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `refactor:` | Code restructuring |
| `style:` | Styling or formatting |
| `test:` | Adding or updating tests |
| `docs:` | Documentation |
| `chore:` | Setup or maintenance |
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

- Review within 24 hours whenever possible.
- Be kind and specific with feedback.
- Don't approve your own PR.
- Address requested changes before merging.
- Make sure all required checks pass.
