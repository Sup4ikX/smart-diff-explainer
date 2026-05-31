# Example: Quick Summary

## Input

PR with 47 files changed, 2,100 insertions, 450 deletions.

## Output

```
## Quick Summary

2 features, 1 bug fix, some refactoring, 4 tests added

What changed:
- feature: OAuth2 login via Google — new auth flow (7 files)
- feature: Dashboard analytics widget — activity charts (12 files)
- fix: null pointer in user search when profile is incomplete (2 files)
- refactor: moved validation logic into shared middleware (5 files)
- test: covered payment edge cases (6 files)
- docs: updated API examples for v2 (3 files)
- infra: added Redis to docker-compose for caching (4 files)

Risk: medium
- Auth flow changed — test Google login
- New Redis dependency — make sure it's in staging
- Validation refactor — check all form submissions

Must test:
- /auth/google callback flow
- Dashboard with no activity data
- Forms with invalid input
```

---

# Example: Commit message

## Input

6 files implementing password reset.

## Output

```
feat(auth): password reset with email verification

- POST /auth/forgot-password — token generation
- POST /auth/reset-password — token validation
- Email template for reset link delivery
- Tokens expire after 1 hour, single-use
- Rate limit: 3 resets per hour per email

Closes #89
```
