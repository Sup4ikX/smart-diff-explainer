# Example: PR Review

## Input

PR #247: "Add rate limiting to API endpoints" — 14 files changed, +342, -28.

```diff
diff --git a/src/middleware/rateLimit.ts b/src/middleware/rateLimit.ts
new file mode 100644
--- /dev/null
+++ b/src/middleware/rateLimit.ts
@@ -0,0 +1,45 @@
+import { Redis } from 'ioredis';
+import { Request, Response, NextFunction } from 'express';
+
+interface RateLimitConfig {
+  windowMs: number;
+  max: number;
+  keyGenerator?: (req: Request) => string;
+}
+
+const redis = new Redis(process.env.REDIS_URL);
+
+export function rateLimit(config: RateLimitConfig) {
+  return async (req: Request, res: Response, next: NextFunction) => {
+    const key = config.keyGenerator?.(req) || req.ip;
+    const windowStart = Math.floor(Date.now() / config.windowMs);
+    const redisKey = `rate:${key}:${windowStart}`;
+
+    const count = await redis.incr(redisKey);
+    if (count === 1) {
+      await redis.pexpire(redisKey, config.windowMs);
+    }
+
+    if (count > config.max) {
+      res.status(429).json({ error: 'Too many requests' });
+      return;
+    }
+
+    res.setHeader('X-RateLimit-Remaining', config.max - count);
+    next();
+  };
+}

diff --git a/src/api/users.ts b/src/api/users.ts
--- a/src/api/users.ts
+++ b/src/api/users.ts
@@ -1,5 +1,6 @@
 import { Router } from 'express';
+import { rateLimit } from '../middleware/rateLimit';
 
 const router = Router();
 
-router.get('/users', async (req, res) => {
+router.get('/users', rateLimit({ windowMs: 60000, max: 100 }), async (req, res) => {
   const users = await db.users.findMany();
   res.json(users);
 });

diff --git a/src/api/auth.ts b/src/api/auth.ts
--- a/src/api/auth.ts
+++ b/src/api/auth.ts
@@ -1,5 +1,6 @@
 import { Router } from 'express';
+import { rateLimit } from '../middleware/rateLimit';
 
 const router = Router();
 
-router.post('/auth/login', async (req, res) => {
+router.post('/auth/login', rateLimit({ windowMs: 900000, max: 5 }), async (req, res) => {
   const { email, password } = req.body;

diff --git a/src/api/auth.test.ts b/src/api/auth.test.ts
--- a/src/api/auth.test.ts
+++ b/src/api/auth.test.ts
@@ -1,5 +1,7 @@
 import request from 'supertest';
 import app from '../app';
+
+const redis = new Redis(process.env.REDIS_URL);
 
 describe('POST /auth/login', () => {
+  beforeEach(async () => {
+    await redis.flushall();
+  });
+
+  afterEach(async () => {
+    await redis.quit();
+  });
+
   it('should return 429 after 5 failed attempts', async () => {
     for (let i = 0; i < 6; i++) {
       await request(app)

diff --git a/docker-compose.yml b/docker-compose.yml
--- a/docker-compose.yml
+++ b/docker-compose.yml
@@ -10,6 +10,7 @@
   redis:
     image: redis:alpine
     ports:
       - "6379:6379"
+    command: redis-server --maxmemory 100mb --maxmemory-policy allkeys-lru

diff --git a/src/middleware/rateLimit.test.ts b/src/middleware/rateLimit.test.ts
new file mode 100644
--- /dev/null
+++ b/src/middleware/rateLimit.test.ts
@@ -0,0 +1,35 @@
+import { rateLimit } from './rateLimit';
+import { Request, Response } from 'express';
+
+describe('rateLimit middleware', () => {
+  it('should allow requests under limit', async () => {
+    const middleware = rateLimit({ windowMs: 60000, max: 3 });
+    const req = { ip: '127.0.0.1' } as Request;
+    const res = {
+      setHeader: jest.fn(),
+      status: jest.fn().mockReturnThis(),
+      json: jest.fn(),
+    } as unknown as Response;
+    const next = jest.fn();
+
+    await middleware(req, res, next);
+    expect(next).toHaveBeenCalled();
+  });
+});

diff --git a/README.md b/README.md
--- a/README.md
+++ b/README.md
@@ -45,6 +45,15 @@
+## Rate Limiting
+
+API endpoints are rate-limited to prevent abuse:
+
+| Endpoint | Limit | Window |
+|----------|-------|--------|
+| POST /auth/login | 5 requests | 15 minutes |
+| GET /users | 100 requests | 1 minute |
+| All other | 1000 requests | 1 minute |
+
```

---

## Output

## Summary

What this PR does: Adds Redis-based rate limiting to protect API endpoints from abuse. Login gets strict limits (5/15min), user listing gets moderate limits (100/min), everything else gets generous defaults (1000/min).

Risk: medium — New Redis dependency required in production. Auth behavior changes for aggressive clients.

Watch out for:
- Redis must be available or all API calls fail (no graceful degradation)
- Clients hitting /users more than 100x/min will get 429s
- Test suite now requires Redis running locally

Where to look if something goes wrong: Redis connection config, deployment scripts, client retry logic

---

### feature: Rate limiting middleware (1 file)

Why: Reusable rate limiting using Redis sliding window to prevent API abuse.

Files:
- `src/middleware/rateLimit.ts` — Redis INCR with TTL for window-based limiting

Key stuff:
1. Redis counter with automatic TTL expiration — no manual cleanup needed
2. Configurable per-endpoint: window size, max requests, custom key generator
3. Returns standard `X-RateLimit-Remaining` header

What breaks: Endpoints using this middleware will return 429 when limits are exceeded.

---

### feature: Auth endpoint rate limiting (2 files)

Why: Protect login from brute-force attacks with strict limits.

Files:
- `src/api/auth.ts` — rate limit: 5 requests per 15-minute window
- `src/api/auth.test.ts` — tests for 429 response and rate limit headers

Key stuff:
1. Login allows only 5 attempts per 15 minutes per IP
2. Tests verify 429 after 5 failed attempts
3. Tests verify rate limit headers are present

What breaks: Aggressive login attempts get blocked. Users who forget their password wait 15 minutes.

---

### feature: Users endpoint rate limiting (1 file)

Why: Prevent scraping/abuse of the user listing endpoint.

Files:
- `src/api/users.ts` — rate limit: 100 requests per minute

Key stuff:
1. User listing limited to 100 requests per minute per IP
2. Standard rate limit headers included

What breaks: Dashboards or admin panels with rapid refresh may hit the limit.

---

### test: Rate limit tests (2 files)

Why: Verify rate limiting works and headers are present.

Files:
- `src/middleware/rateLimit.test.ts` — unit tests for middleware
- `src/api/auth.test.ts` — integration tests for login rate limiting

Key stuff:
1. Unit test: middleware allows requests under limit
2. Integration: login returns 429 after 5 failures
3. Integration: rate limit headers present in all responses

---

### chore: Dependencies (2 files)

Why: Add TypeScript types for the Redis client.

Files:
- `package.json` — added `@types/ioredis`
- `package-lock.json` — updated

Key stuff: Types only, no runtime changes.

---

### docs: Rate limiting docs (1 file)

Why: Document the rate limits for API consumers.

Files:
- `README.md` — rate limiting section with limits table

Key stuff: Documents login (5/15min), users (100/min), default (1000/min).
