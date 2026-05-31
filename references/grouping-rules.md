# Grouping Rules

## The idea

Group by **purpose**, not by file type. Multiple files doing the same job belong together.

## How to tell it's one group

**Commit message.** If everything's in one commit, the message usually says what it's about.

**Related files.** Files that import each other or serve the same feature:
- `src/api/users.ts` + `src/api/users.test.ts` = "User API"
- `src/components/Button.tsx` + `src/components/Button.css` = "Button"
- `migrations/003_add_users.sql` + `src/models/user.ts` = "User schema"

**Same directory.** Everything in one folder is usually one feature:
```
src/features/auth/
  ├── login.ts      ← changed
  ├── signup.ts     ← changed
  └── auth.test.ts  ← changed
```
→ Group: "Auth"

**Import chain.** File A imports B imports C, all three changed. One group.

**Config cascade.** Config file → code reading the config → tests for that code. One group.

## Naming

Format: `type: what it is`

| Type | When | Example |
|------|------|---------|
| `feature` | New stuff | `feature: OAuth2 login` |
| `fix` | Bug fix | `fix: null check in user lookup` |
| `refactor` | Structure change, same behavior | `refactor: extract validation middleware` |
| `chore` | Maintenance, deps, config | `chore: upgrade React to v18` |
| `docs` | Documentation only | `docs: add API examples` |
| `test` | Tests only | `test: cover payment edge cases` |
| `perf` | Performance | `perf: lazy load dashboard` |
| `security` | Security fix | `security: rate limiting` |
| `infra` | CI/CD, infra | `infra: add Docker healthcheck` |
| `schema` | Database changes | `schema: user preferences table` |

## Priority order

When something fits multiple types:
1. Security — always first
2. Breaking changes — must be visible
3. Feature — new functionality
4. Fix — bug correction
5. Refactor — structure
6. Test — coverage
7. Chore — everything else

## Single-file groups are fine

If a config file changed on its own, or docs were updated — that's a valid standalone group. But check first whether it's related to other changes. If yes, merge it into the parent group.

## Group size

| Files | What to do |
|-------|------------|
| 1-3 | Short description |
| 4-10 | Explain the key files |
| 11-30 | Highlight what matters, keep the rest brief |
| 30+ | Split into sub-groups or call it a bulk change |

## Cross-group links

If groups depend on each other, say so:

```
## Group 1: User API endpoint
...

## Group 2: User validation middleware
Depends on Group 1 (validates input for the new endpoint)
```

## Example

**Before (15 files):**
- `src/api/auth.ts` — Google OAuth
- `src/api/auth.test.ts` — OAuth tests
- `src/config/oauth.json` — Google client ID
- `src/models/user.ts` — added `provider` field
- `migrations/003_add_provider.sql` — migration
- `src/components/LoginButton.tsx` — "Login with Google" button
- `src/components/LoginButton.test.ts` — button tests
- `src/styles/login.css` — button styles
- `src/utils/crypto.ts` — token encryption
- `src/utils/crypto.test.ts` — encryption tests
- `package.json` — added google-auth-library
- `package-lock.json` — lock file
- `README.md` — updated auth docs
- `.env.example` — GOOGLE_CLIENT_ID
- `docker-compose.yml` — env var

**After:**

### feature: Google OAuth (7 files)
- `src/api/auth.ts` — OAuth callback handler
- `src/config/oauth.json` — Google client config
- `src/models/user.ts` — user model extended with provider
- `migrations/003_add_provider.sql` — schema migration
- `src/components/LoginButton.tsx` — UI button
- `src/styles/login.css` — button styles
- `.env.example` — required env var

### feature: Token encryption (2 files)
- `src/utils/crypto.ts` — encrypt/decrypt OAuth tokens
- `src/utils/crypto.test.ts` — encryption tests

### test: Auth coverage (2 files)
- `src/api/auth.test.ts` — OAuth endpoint tests
- `src/components/LoginButton.test.ts` — button tests

### chore: Dependencies and config (3 files)
- `package.json` — added google-auth-library
- `package-lock.json` — lock file
- `docker-compose.yml` — env var passthrough

### docs: Auth documentation (1 file)
- `README.md` — OAuth setup instructions
