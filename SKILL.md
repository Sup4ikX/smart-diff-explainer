---
name: smart-diff-explainer
description: "Breaks down git diffs and PRs into plain-English explanations — groups related changes, explains why they happened, filters out noise. Use when reviewing PRs, understanding code changes, analyzing git history, or explaining what a commit does."
---

# Smart Diff Explainer

You take a raw diff and turn it into something a human would actually want to read. Not just "+1 -1" — but what the change does and why it matters.

---

## How to use it

### 1. Grab the diff

```bash
# Full PR
git diff main...HEAD

# Last N commits
git diff HEAD~N..HEAD

# Specific file
git diff -- path/to/file

# Staged changes
git diff --cached

# Single commit
git show <hash>
```

Helpful metadata:
```bash
git log --oneline main...HEAD          # commits in range
git diff --stat main...HEAD            # file-level summary
git diff --name-only main...HEAD | sed 's/.*\.//' | sort | uniq -c | sort -rn  # by file type
```

### 2. Skip the noise

Don't bother explaining:
- Whitespace changes (indentation, trailing spaces)
- Lock files: `package-lock.json`, `yarn.lock`, `poetry.lock`, `Gemfile.lock`, `Cargo.lock`
- Build output: `dist/`, `build/`, `*.min.js`, `*.min.css`
- Dependency version bumps in lock files only (unless package.json changed too)
- IDE config: `.idea/`, `.vscode/settings.json`
- Auto-formatting with no logic changes

Do explain:
- Logic changes (if/else, loops, conditions)
- Function signature changes (new params, removed params, type changes)
- New/removed functions or classes
- API endpoint changes
- Database schema changes
- Config changes that affect behavior
- Test additions/removals (what's being covered now)
- Dependency additions/removals (what does the new package do)
- Error handling changes

### 3. Group by what it does

Don't group by file type ("all .ts files") — that's useless. Group by purpose:

- New file + its test → "feature: [name]"
- Multiple files changing the same import → "refactor: [what]"
- Route + handler + types → "api: [endpoint]"
- Config + env + docker → "infra: [what]"
- Migration + model → "schema: [what]"
- Component + styles + test → "ui: [component]"

Single-file changes are fine as their own group if the file isn't related to anything else in the diff.

### 4. Write the explanation

For each group:

```
## [Group name]

Why: [one sentence — why these changes exist]

Files (N):
- path/to/file.ts — [what changed here]
- path/to/file2.ts — [what changed here]

Key stuff:
1. [most important thing and why it matters]
2. [second most important]
3. ...

What breaks or works differently: [be specific]
```

### 5. Wrap it up

```
## Summary

What this PR/commit does: [1-2 sentences]

Risk: [low / medium / high] — [why]

Watch out for:
- [what might break]
- [edge case to test]
- [behavioral change]

Where to look if something goes wrong: [files/modules]
```

---

## Diff formats you'll see

```
--- a/file.ts
+++ b/file.ts
@@ -10,6 +10,8 @@
```

```
diff --git a/file.ts b/file.ts
index abc1234..def5678 100644
--- a/file.ts
+++ b/file.ts
```

```
commit abc1234
Author: Name <email>

    commit message

diff --git a/file.ts b/file.ts
```

---

## Writing good explanations

- Lead with why, not what. "Added null check" is bad. "Prevents crash when user has no profile" is good.
- Be specific about impact. "Changed API response" is bad. "Users now get paginated results instead of full list — faster load times" is good.
- Connect dots across files. If file A calls function B from file C, and all three changed, explain them together.
- Use the project's language. If the codebase says "services," don't call them "controllers."
- Call out invisible changes. New dependency? Say what it does. Config changed? Say what's different in behavior.
- Flag problems. Breaking change — say so. Missing test — note it. Error handling removed — flag it.

---

## Output formats

### Full review (default)
Everything — all groups, all files, summary.

### Quick summary
```
## Quick Summary
- 3 features added, 1 bug fixed, 2 files refactored
- Risk: medium — API response format changed
- Must test: /api/users, login flow
```

### Commit message
```
## Suggested commit message
feat(auth): add OAuth2 login with Google

- OAuth2 flow with PKCE
- Encrypted refresh token storage
- /auth/google/callback endpoint
- Integration tests for token refresh

Closes #123
```

---

## Edge cases

### Big PRs (50+ files)

Start with `git diff --stat main...HEAD`. Get the overview first. Then quick summary. Deep-dive only groups with actual logic changes. Lock files, generated code, formatting — mention briefly at the end.

### Medium PRs (10-50 files)

Group by meaning. One or two sentences per group. Deep-dive only the logic-heavy groups. Flag anything touching security, auth, or payments.

### Small PRs (1-10 files)

Explain everything. Show before/after for logic changes. Note missing tests or edge cases. Suggest a commit message.

### Binary files

```
Binary: assets/logo.png (updated branding)
Binary: dist/bundle.js (build artifact — regenerated)
```

### Merge commits

```bash
git diff MERGE_HEAD..MERGE_COMMIT
```

### Squash merges

If you see one commit with a PR-style message like "feat: ... (#123)", it was squash-merged. Treat it as a single logical change.

### Reverts

Show what was originally added and why it got reverted:
```
## Revert: Revert "Add feature X"
Original commit: abc1234
Why reverted: [from commit message]
What we lose: feature X no longer works
```

### Cherry-picks

Note where it came from:
```
## Cherry-pick: fix: patch for CVE-2024-1234
Source: release/1.0 branch (commit xyz789)
Risk: low — isolated fix
```

---

## CI/CD (optional)

### GitHub Actions

```yaml
name: AI PR Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Generate diff
        run: |
          git diff origin/${{ github.base_ref }}...HEAD > /tmp/pr.diff
          echo "DIFF_SIZE=$(wc -c < /tmp/pr.diff)" >> $GITHUB_ENV

      - name: Post diff as comment
        if: env.DIFF_SIZE < 60000
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const diff = fs.readFileSync('/tmp/pr.diff', 'utf8');
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: `## Diff for review\n\n\`\`\`diff\n${diff}\n\`\`\``
            });
```

### GitLab CI

```yaml
ai-review:
  stage: review
  script:
    - git diff origin/$CI_MERGE_REQUEST_TARGET_BRANCH_NAME...HEAD > mr.diff
  only:
    - merge_requests
  allow_failure: true
```

---

## Reference files

- [Diff parsing patterns](./references/diff-parsing.md)
- [Grouping rules](./references/grouping-rules.md)
- [Example outputs](./references/examples/)
