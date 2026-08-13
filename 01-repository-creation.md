# 1. Repository Creation

A **repository** ("repo") is a folder that Git tracks — it stores your project's files plus the full history of every change.

## Option A: Start locally, then connect to GitHub

```bash
# 1. Create and enter a project folder
mkdir my-project
cd my-project

# 2. Turn it into a Git repository
git init

# 3. Check status
git status
```

This creates a hidden `.git/` folder — that's where all the history lives. Nothing is tracked yet; `git init` just switches tracking on.

### Connect it to a new GitHub repo

1. On GitHub: click **New repository** → name it → choose Public/Private → **do not** initialize with a README if you already have local files (avoids conflicts) → **Create repository**.
2. Link your local repo to it and push:

```bash
git remote add origin https://github.com/<username>/<repo-name>.git
git branch -M main
git push -u origin main
```

`-u` sets `origin/main` as the default upstream, so afterward you can just run `git push` / `git pull`.

## Option B: Start on GitHub, then clone locally

1. On GitHub: **New repository** → optionally check "Add a README" → **Create repository**.
2. Copy the URL (HTTPS or SSH) and clone it:

```bash
git clone https://github.com/<username>/<repo-name>.git
cd <repo-name>
```

This downloads the full history and already has `origin` configured — no `git remote add` needed.

## HTTPS vs SSH

| | HTTPS | SSH |
|---|---|---|
| URL | `https://github.com/user/repo.git` | `git@github.com:user/repo.git` |
| Auth | Personal Access Token (PAT) | SSH key pair |
| Setup | Easier to start | One-time key setup, then no password prompts |

For SSH, generate a key once and add the public key to GitHub → **Settings → SSH and GPG keys**:

```bash
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub   # paste this into GitHub
```

## Common mistakes

- Running `git init` inside a folder that already has a `.git` (a repo inside a repo) — check with `git status` first.
- Forgetting `-u` on the first push, then wondering why plain `git push` doesn't work afterward.
- Making the repo Private/Public without thinking about who needs access later — you can change this anytime in **Settings**.
