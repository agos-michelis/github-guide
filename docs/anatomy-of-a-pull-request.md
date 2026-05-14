# Anatomy of a Pull Request

A pull request (PR) is a proposal to merge changes from one branch into another. This guide breaks down the parts you'll see on every PR page on GitHub.

## 1. Title

A single line that summarises the change. A good title follows a convention so reviewers can scan the queue quickly:

```
docs(guide): add "Anatomy of a Pull Request" tutorial section
```

- **Type** — `feat`, `fix`, `docs`, `refactor`, `chore`, etc.
- **Scope** — the area of the product affected (e.g. `guide`, `auth`, `billing`).
- **Description** — short, sentence case, no trailing period.

## 2. Description (the PR body)

The body explains the *why* and gives reviewers everything they need to evaluate the change. A minimal template:

```markdown
## Summary
- What changed in 1–3 bullets.

## Why
- The motivation, link to issue or design.

## Test plan
- [ ] How you verified the change works.
- [ ] Edge cases checked.
```

## 3. Source and target branches

Every PR points from a **source branch** (your work) to a **target branch** (usually `main`). The branch name itself communicates intent:

| Prefix          | Used for                       |
| --------------- | ------------------------------ |
| `feature/`      | New features                   |
| `bugfix/`       | Fixes to existing functionality |
| `docs/`         | Documentation only             |
| `experimental/` | Prototypes and spikes          |

## 4. Commits

The commit list is the history of the branch. Prefer small, focused commits with clear messages — reviewers can read them one at a time when the diff is large.

## 5. Files changed (the diff)

The diff shows added (green) and removed (red) lines per file. Reviewers leave inline comments here. Keep PRs small enough that the diff fits in a reviewer's head — under ~400 lines is a good target.

## 6. Reviewers and assignees

- **Reviewers** are people whose approval is requested.
- **Assignees** are people responsible for getting the PR merged.

## 7. Checks (CI)

Automated jobs that run on every push — tests, linters, type checks, builds. A PR is usually not mergeable until checks pass.

## 8. Conversation

The threaded discussion. Use it for high-level questions; use inline comments on the diff for line-specific feedback.

## 9. Merge button

Three common strategies:

- **Merge commit** — preserves every commit on the branch plus a merge commit.
- **Squash and merge** — collapses the branch into a single commit on `main`. Tidy history, but loses intermediate commits.
- **Rebase and merge** — replays the branch's commits on top of `main` with no merge commit.

Teams usually pick one and stick to it.

---

This PR itself is an example of each section above — open it on GitHub to see the parts in context.
