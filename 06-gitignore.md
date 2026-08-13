# 6. `.gitignore`

A `.gitignore` file tells Git which files/folders to **never track** — build output, dependencies, secrets, OS clutter, etc.

## Why it matters

- Keeps the repo clean and small (no `node_modules/`, no compiled binaries).
- Prevents committing secrets (`.env` files, API keys, credentials).
- Avoids noisy diffs from OS/editor files (`.DS_Store`, `.vscode/`).

## Basic syntax

Create a file named `.gitignore` in the repo root:

```gitignore
# Comments start with #

# Ignore a specific file
secrets.txt

# Ignore a whole folder
node_modules/

# Ignore by extension
*.log
*.tmp

# Ignore everything in a folder except one file
build/*
!build/.gitkeep

# Ignore only at root level (leading slash)
/config.local.json

# Wildcards
temp-*.json
```

| Pattern | Meaning |
|---|---|
| `file.txt` | Ignores `file.txt` anywhere in the repo |
| `/file.txt` | Ignores `file.txt` only at repo root |
| `folder/` | Ignores the whole folder |
| `*.log` | Ignores all files ending in `.log` |
| `!important.log` | Un-ignores a file that matched an earlier rule |
| `**/logs` | Ignores any `logs` folder at any depth |

## Important: it only affects *untracked* files

If a file is **already tracked**, adding it to `.gitignore` won't remove it from Git. You must untrack it explicitly:

```bash
git rm --cached secrets.txt      # untrack but keep the local file
git commit -m "chore: stop tracking secrets.txt"
```

## Getting a good starting template

GitHub maintains ready-made templates per language/framework:
- When creating a new repo on GitHub, you can pick a `.gitignore` template (Node, Python, Java, etc.).
- Or browse: `github.com/github/gitignore`
- Or use [gitignore.io](https://www.toptal.com/developers/gitignore) — generates one for your exact stack.

A generic starter is included at `examples/.gitignore` in this bundle.

## Common mistakes

- Committing `.env` / credentials before adding them to `.gitignore` (once pushed to a public repo, treat the secret as compromised — rotate it).
- Ignoring a file, then wondering why it's still tracked (forgot `git rm --cached`).
- No `.gitignore` at all → repo fills up with `node_modules/`, `__pycache__/`, `.DS_Store`, IDE settings, etc.
