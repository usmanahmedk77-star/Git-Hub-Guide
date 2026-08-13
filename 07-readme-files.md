# 7. README Files

`README.md` is the front door of a repository — GitHub renders it automatically on the repo's main page. It's usually the first (and sometimes only) thing people read.

## What a good README includes

1. **Project title** and a one-line description.
2. **Badges** (optional) — build status, version, license.
3. **Table of contents** (for longer READMEs).
4. **Description** — what the project does and why it exists.
5. **Installation** — exact steps to get it running.
6. **Usage** — code examples, screenshots, or GIFs.
7. **Configuration** — environment variables, config files.
8. **Contributing** — how others can help (link to `CONTRIBUTING.md` if separate).
9. **License**.
10. **Contact / credits** (optional).

## Minimal example

```markdown
# Project Name

One-line description of what this does.

## Installation

\`\`\`bash
git clone https://github.com/user/project.git
cd project
npm install
\`\`\`

## Usage

\`\`\`bash
npm start
\`\`\`

## License

MIT
```

## Markdown basics used in READMEs

```markdown
# H1 heading
## H2 heading

**bold**   *italic*   `inline code`

- bullet
- list

1. numbered
2. list

[link text](https://example.com)
![alt text](image.png)

> blockquote

\`\`\`bash
code block with syntax highlighting
\`\`\`

| Table | Header |
|---|---|
| cell | cell |
```

## Tips for a great README

- Put the **installation/quickstart** section near the top — people want to run it in under a minute.
- Use real, copy-pasteable commands, not paraphrased instructions.
- Show, don't just tell — a screenshot or short GIF for anything visual.
- Keep it updated as the project changes; a stale README is worse than none.
- For libraries, include a minimal working code example.

## Common mistakes

- README with only a title and nothing else.
- Installation steps that don't actually work (never tested from a clean clone).
- No license section — leaves legal status of the code ambiguous.
- Wall-of-text with no headings, code blocks, or structure.

A fill-in-the-blank template is included at `examples/README-template.md`.
