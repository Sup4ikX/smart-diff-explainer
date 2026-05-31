# Diff Parsing Patterns

## Hunk headers

```
@@ -startLine,count +startLine,count @@ context
```

- `-startLine,count` — where it was in the old file
- `+startLine,count` — where it is in the new file
- `-` lines — removed
- `+` lines — added
- ` ` lines — unchanged context

## What kind of change is this

| You see | It's probably | Ask yourself |
|---------|--------------|--------------|
| Only `+` inside a function | Addition | What does the new code do? |
| Only `-` inside a function | Removal | Why was it removed? What replaced it? |
| Changed function signature | Refactor | What changed and who calls this? |
| Brand new file | Feature or fix | What's this file's role? |
| Deleted file | Removal | Why? What took its place? |
| Renamed file | Reorg | Why rename? Was logic changed too? |
| Config value changed | Behavior change | What was it before? What's different now? |
| New dep in package.json | Feature | What does this package do? |
| Test file changes | Coverage | What's being tested that wasn't before? |

## Import changes

```diff
- import { oldFunction } from './utils'
+ import { newFunction, helper } from './utils'
```
Swapped one function for another, added a helper. Refactoring.

```diff
- import { heavy } from 'big-package'
+ import { light } from 'small-package'
```
Different library. Check why the switch happened.

```diff
+ import { useState } from 'react'
```
New state management. Figure out what it controls.

## API changes

```diff
- app.get('/api/users', handler)
+ app.get('/api/users', authenticate, handler)
```
Auth middleware added to endpoint.

```diff
- async function getUser(id: string)
+ async function getUser(id: string, options?: GetUserOptions)
```
Signature expanded. Check all callers — they might need updating.

## Database schema

```diff
+ CREATE TABLE users (
+   id SERIAL PRIMARY KEY,
+   name VARCHAR(255) NOT NULL
+ );
```
New table. Explain what data it stores.

```diff
--- a/migrations/002_add_users.sql
+++ b/migrations/003_add_email_constraint.sql
@@ -5,7 +5,7 @@
   id SERIAL PRIMARY KEY,
   name VARCHAR(255) NOT NULL,
-  email VARCHAR(255)
+  email VARCHAR(255) NOT NULL UNIQUE
 );
```
Constraint added. Existing nulls will break. Unique constraint — do we need that?

```diff
--- a/migrations/003_add_email_constraint.sql
+++ b/migrations/004_add_preferences.sql
@@ -8,3 +8,4 @@
   email VARCHAR(255) NOT NULL UNIQUE
+  preferences JSONB DEFAULT '{}'
 );
```
New column. Needs migration for existing rows? What's the default?

## Config changes

```diff
- DEBUG=false
+ DEBUG=true
```
Debug on. Intentional? Security issue in prod?

```diff
- PORT=3000
+ PORT=8080
```
Port changed. Check deployment configs.

```diff
+ RATE_LIMIT=100
```
New limit. Per minute? Per hour? What was the default?

## Error handling

```diff
- return result
+ try {
+   return result
+ } catch (error) {
+   logger.error('Failed:', error)
+   throw new AppError('Operation failed', { cause: error })
+ }
```
Try/catch with logging added. Good practice.

```diff
- throw new Error('Not found')
+ throw new NotFoundError('User not found')
```
More specific error type. Check who catches these — their logic might need updating.

## Tests

```diff
+ describe('UserAPI', () => {
+   it('should return 404 for missing user', async () => {
+     ...
+   })
+ })
```
New test covering an edge case.

```diff
- it('should work', () => {
-   expect(result).toBe(true)
- })
+ it('should work with empty input', () => {
+   expect(result).toBe(false)
+ })
```
Test was wrong before — now it checks the right behavior.

## Lock files

`package-lock.json`, `yarn.lock`, `poetry.lock`:

```diff
-"react": "^17.0.2"
+"react": "^18.0.0"
```
Major version bump. Breaking changes likely.

```diff
+"new-dep": "^1.0.0"
```
New dependency. Check what it does in package.json.

```diff
-"old-dep": "^2.0.0"
```
Removed. Was it replaced? Grep the codebase for remaining imports.
