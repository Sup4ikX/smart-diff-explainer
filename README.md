# Smart Diff Explainer

A skill for AI coding assistants — takes a git diff and turns it into a plain-English explanation of what changed and why.

## Why

When you `git pull` or review a PR, you get a wall of `+` and `-` lines. Figuring out what actually matters versus formatting noise is tedious. This skill does that for you — groups related changes, explains the reasoning, flags potential issues.

## Install

### Claude Code

```bash
cp -r smart-diff-explainer ~/.claude/skills/
```

### OpenAI Codex

```bash
cp -r smart-diff-explainer ~/.codex/skills/
```

### Other tools

Point your AI assistant to the `SKILL.md` file in this directory.

## Usage

```
Review this PR: git diff main...HEAD
```
```
Quick summary of what changed in the last 5 commits
```
```
Generate a commit message for these staged changes
```
```
Why was src/api/auth.ts changed in the last commit?
```

## What's inside

- `SKILL.md` — main instructions
- `references/diff-parsing.md` — patterns for parsing diffs
- `references/grouping-rules.md` — how to group changes
- `references/examples/` — sample outputs

## License

MIT
