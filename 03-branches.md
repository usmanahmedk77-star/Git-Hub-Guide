# 3. Branches

A **branch** is an independent line of development — a way to work on a feature or fix without touching `main` until it's ready.

## Why branch?

- Keep `main` always deployable/stable.
- Work on multiple features in parallel.
- Isolate risky changes; easy to throw away if they don't work out.

## Core commands

```bash
git branch                     # list local branches
git branch -a                  # list local + remote branches
git branch feature/login        # create a new branch (doesn't switch to it)
git switch feature/login        # switch to it (modern command)
# or the older equivalent:
git checkout feature/login

# create + switch in one step
git switch -c feature/login
git checkout -b feature/login   # older equivalent
```

## Working on a branch

```bash
git switch -c feature/user-auth
# ...make changes...
git add .
git commit -m "Add password hashing to signup"
git push -u origin feature/user-auth   # publish the branch to GitHub
```

## Merging a branch locally

```bash
git switch main
git pull                        # make sure main is current
git merge feature/user-auth
```

If both branches changed the same lines, Git will report a **merge conflict** — you edit the conflicted file(s), remove the `<<<<<<<`/`=======`/`>>>>>>>` markers, keep the correct code, then:

```bash
git add <resolved-file>
git commit
```

## Deleting a branch after it's merged

```bash
git branch -d feature/user-auth          # local (safe: refuses if unmerged)
git push origin --delete feature/user-auth  # remote
```

## Naming conventions (common pattern)

| Prefix | Use for |
|---|---|
| `feature/...` | New functionality |
| `fix/...` or `bugfix/...` | Bug fixes |
| `hotfix/...` | Urgent production fix |
| `chore/...` | Tooling, config, non-code changes |
| `docs/...` | Documentation only |

Example: `feature/shopping-cart`, `fix/login-redirect-loop`.

## Common mistakes

- Committing directly to `main` instead of branching off first.
- Letting a branch live too long — it drifts far from `main` and conflicts pile up. Merge/rebase from `main` regularly.
- Forgetting which branch you're on — always check with `git status` or `git branch` before committing.
