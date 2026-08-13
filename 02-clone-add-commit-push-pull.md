# 2. Clone, Add, Commit, Push, and Pull

The core daily loop of Git.

## `git clone` — get a copy of a remote repo

```bash
git clone https://github.com/<username>/<repo-name>.git
cd <repo-name>
```

Downloads the entire project + history, and sets up `origin` as the remote automatically.

## `git add` — stage changes

Git has three areas: **working directory** (your files) → **staging area** (what will go into the next commit) → **repository** (committed history).

```bash
git add file.txt          # stage one file
git add file1.txt file2.txt   # stage multiple files
git add .                 # stage everything changed in current folder and below
git add -p                # interactively choose which chunks to stage
```

Check what's staged vs not:

```bash
git status
git diff              # unstaged changes
git diff --staged     # staged changes
```

## `git commit` — save a snapshot

```bash
git commit -m "Add user login form"
```

- Commits only include what was **staged**, not everything you changed.
- `git commit -am "message"` stages + commits all *already-tracked* modified files in one step (won't pick up brand-new untracked files).

## `git push` — send commits to the remote

```bash
git push origin main      # explicit
git push                  # if upstream is already set (e.g. via -u earlier)
```

## `git pull` — get remote changes into your local branch

```bash
git pull origin main
git pull                  # if upstream is set
```

`git pull` = `git fetch` (download new commits) + `git merge` (integrate them into your branch), done in one command.

> Tip: `git fetch` alone lets you inspect incoming changes (`git log origin/main`) before merging — safer when you're unsure what changed upstream.

## The full everyday loop

```bash
git pull                          # 1. start with the latest code
# ...edit files...
git add .                         # 2. stage changes
git commit -m "Fix navbar spacing"# 3. commit
git push                          # 4. share with the team
```

## Common mistakes

- Forgetting to `git pull` before starting work → push gets rejected because your branch is behind.
- Committing without staging the right files (always run `git status` before committing).
- Vague messages like `git commit -m "stuff"` — see the commit message standards guide.
- Pushing directly to `main` on a shared repo instead of using a branch + pull request.
