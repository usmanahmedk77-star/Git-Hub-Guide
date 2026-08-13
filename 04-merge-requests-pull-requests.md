# 4. Merge Requests (MRs) / Pull Requests (PRs)

Same concept, different name: **GitHub/Bitbucket** call it a **Pull Request (PR)**; **GitLab** calls it a **Merge Request (MR)**. Both mean: *"I want to merge my branch into another branch — please review it first."*

## Why use them instead of merging locally?

- Code review before anything lands in `main`.
- A record of *why* a change was made (discussion, linked issues).
- CI checks (tests, linting) run automatically before merge.
- Protects `main` from untested/unreviewed code.

## Typical workflow

```bash
git switch -c feature/checkout-page
# ...work, commit...
git push -u origin feature/checkout-page
```

Then on GitHub:

1. Go to the repo → you'll see a **"Compare & pull request"** banner → click it (or **Pull requests → New pull request**).
2. Set: base branch (usually `main`) ← compare branch (your feature branch).
3. Write a clear **title** and **description**:
   - What changed and why
   - How to test it
   - Linked issue, e.g. `Closes #42`
4. Add **reviewers**, assign labels/milestones if used by your team.
5. Click **Create pull request**.

## During review

- Reviewers leave inline comments; you push more commits to the same branch to address them — the PR updates automatically.
- Resolve conversations as you address them.
- If `main` moved ahead, update your branch:

```bash
git switch feature/checkout-page
git pull origin main --rebase   # or: git merge main
git push
```

## Merging

Once approved and checks pass, merge via the GitHub UI. Three common strategies:

| Strategy | Effect |
|---|---|
| **Merge commit** | Keeps all individual commits + adds a merge commit. Full history preserved. |
| **Squash and merge** | Combines all commits into one clean commit on `main`. Tidy history. |
| **Rebase and merge** | Replays commits on top of `main` individually, no merge commit. Linear history. |

Most teams pick one convention and stick to it (squash-merge is very common for feature branches).

## After merging

```bash
git switch main
git pull
git branch -d feature/checkout-page          # delete local branch
git push origin --delete feature/checkout-page  # delete remote branch (often done via GitHub's "Delete branch" button)
```

## Good PR etiquette

- Keep PRs small and focused — easier to review, fewer conflicts.
- Write descriptive titles/descriptions, not just "fix stuff."
- Don't force-push over a branch others are actively reviewing without a heads-up.
- Respond to review comments; don't merge your own PR without approval on team projects.

## Common mistakes

- Giant PRs touching 40 files — reviewers can't give meaningful feedback.
- No description, so reviewers don't know *why* the change exists.
- Merging with failing CI checks.
- Leaving stale branches around after merge — delete them.
