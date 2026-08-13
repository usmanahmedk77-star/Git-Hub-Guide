# 5. Commit Message Standards

Good commit messages turn `git log` into a readable project history instead of a pile of "fix", "wip", "asdf".

## The classic structure (Tim Pope style)

```
Short summary in imperative mood (≤ 50 chars)

More detailed explanatory text, wrapped at ~72 chars. Explain
*what* changed and *why*, not how — the diff already shows how.

- Bullet points are fine
- Use a hyphen or asterisk

Closes #123
```

Key rules:
- **Imperative mood**: "Add feature" not "Added feature" or "Adds feature". Test: it should complete the sentence *"If applied, this commit will ___"*.
- **Capitalize** the first word, **no period** at the end of the summary line.
- **Blank line** between summary and body.
- Summary answers *what*; body answers *why* (context, reasoning, trade-offs).

## Conventional Commits (widely used standard)

```
<type>(<optional scope>): <description>

[optional body]

[optional footer(s)]
```

Common types:

| Type | Meaning |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Formatting, no code meaning change (whitespace, semicolons) |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `perf` | Performance improvement |
| `test` | Adding/fixing tests |
| `chore` | Build process, tooling, dependencies |

Examples:

```
feat(auth): add password reset via email
fix(cart): prevent duplicate items on double-click
docs(readme): add installation instructions
refactor(api): extract validation into middleware
chore(deps): bump lodash to 4.17.21
```

A `BREAKING CHANGE:` footer or `!` after the type/scope (`feat(api)!: ...`) signals a breaking change — useful for automated changelog/version tools like semantic-release.

## Good vs. bad examples

| Bad | Good |
|---|---|
| `fix` | `fix(login): handle expired session tokens correctly` |
| `updated stuff` | `refactor(utils): simplify date formatting helper` |
| `asdkjf` | `chore: remove unused eslint plugin` |
| `Fixed bug where users couldn't login sometimes and also updated the css a bit` | Split into two commits: `fix(auth): resolve intermittent login failure` and `style(header): adjust nav spacing` |

## Practical tips

- **One logical change per commit.** If you're using "and" to describe a commit, it's probably two commits.
- Reference issues: `Closes #42`, `Fixes #17`, `Refs #8`.
- Write messages for your future self / teammates six months from now, not for right now.
- `git commit` (no `-m`) opens your editor — better for multi-line messages than cramming everything into `-m "..."`.
