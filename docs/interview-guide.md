# RateLatch-core: Project and Interview Guide

This guide explains the project as it is implemented, why its main choices were made, where the design has trade-offs, and what to improve before calling it production-ready. It is intended as a study guide: be ready to describe both the intended architecture and the differences between the code and some of the older documentation.

## 1. The project in one minute

RateLatch is a multi-tenant HTTP rate-limiting gateway. A customer registers an account, configures an upstream API, and sends requests through RateLatch with an `X-Project-Key`. The gateway identifies the tenant, selects a rule, atomically checks the request against a sliding window in Redis, then either returns `429 Too Many Requests` or proxies the request to that tenant's API.

PostgreSQL stores durable tenant, rule, billing, and hourly usage data. Redis stores hot-path rate-limit counters and short-lived caches. Nginx is the public entry point and sends management traffic to the Management API and ordinary API traffic to the gateway. The dashboard is a separate Next.js application that uses the Management API.

**Short interview answer:** “The gateway is the enforcement point. PostgreSQL is the source of truth for configuration, Redis provides shared low-latency state and caches, and the proxy forwards a request only after the limit check succeeds.”

Start with the [main README](../README.md), [Compose stack](../docker-compose.yml), and [Nginx configuration](../nginx/nginx.conf).

## 2. Architecture and request flow

```text
Client
  |
  | HTTP :80
  v
Nginx
  |-- /manage/*, /admin/* --> Management API :4000 --> PostgreSQL / Redis
  |
  `-- everything else ----> Rate Limiter :3000 --> Redis / PostgreSQL
                                                    |
                                                    `--> Tenant upstream API
```

For a proxied API request:

1. Nginx forwards the request to the rate-limiter service and adds forwarding headers.
2. The gateway reads `X-Project-Key`. It looks up the tenant in Redis, then PostgreSQL on a cache miss.
3. Missing or unknown keys receive `401`; suspended tenants receive `403`.
4. The gateway loads the tenant's rules from Redis or PostgreSQL.
5. It chooses the first matching rule in priority order, or uses the configured default for the tenant's plan.
6. It builds an identity for the counter: client IP, `X-API-Key`, or `X-User-ID`.
7. It invokes the Redis Lua sliding-window check.
8. A blocked request is logged asynchronously and receives `429`. An allowed request is logged asynchronously and forwarded upstream.

The main flow is in [rateLimiter.js](../rate-limiter/src/rateLimiter.js), tenant lookup in [tenantResolver.js](../rate-limiter/src/tenantResolver.js), and rule matching in [ruleLoader.js](../rate-limiter/src/ruleLoader.js).

## 3. Sliding-window algorithm

The Lua script uses a Redis Sorted Set for each rate-limit identity. Each allowed request is stored with its timestamp as the score. For each request, the script:

1. Removes entries older than `now - windowMs`.
2. Counts the remaining entries.
3. If the count is below `maxReq`, adds the current request and allows it.
4. Otherwise, rejects it.
5. Sets a TTL so an inactive key can expire.

The implementation is in [slidingWindow.lua](../rate-limiter/src/lua/slidingWindow.lua), executed through [redisClient.js](../rate-limiter/src/redisClient.js).

**Why Redis Lua?** The remove-count-add decision must be atomic. If it were implemented as several independent Redis commands, concurrent requests could both read the same count and both pass the limit. A Lua script runs atomically on Redis, preventing that race for a single key.

**Why sliding window instead of fixed window?** A fixed window can permit a burst across a boundary: a client can use the quota immediately before a boundary and again immediately after. A sliding window evaluates the most recent duration, giving fairer rolling behavior.

**Trade-off:** A Sorted Set stores an entry for every allowed request, so memory and processing cost grow with request volume. For some traffic patterns, a token bucket or leaky bucket may use less state and provide a more useful burst policy. The choice should follow the product's exact semantics and measured load.

**Implementation detail to know:** Blocked requests are not inserted into the Sorted Set. The current `Retry-After` is the full window length, not an estimate of when the oldest counted request will expire. This is safe as a simple response but can tell clients to wait longer than necessary.

## 4. Why these technologies?

| Choice | Reasoning |
|---|---|
| Redis | Shared, low-latency state across gateway instances; process-local counters would diverge across replicas and reset on restarts. |
| Redis Lua | Makes the rate-limit decision and update atomic without a separate lock or round trips for each step. |
| PostgreSQL | Durable relational data with constraints, transactions, and indexes for tenants, rules, subscriptions, and usage aggregates. |
| Node.js and Express | Asynchronous network I/O fits an HTTP gateway and proxy; Express middleware makes the request pipeline explicit. |
| Nginx | Central public entry point, path routing, and forwarding headers without exposing every backend service to clients. |
| Docker Compose | Reproducible local multi-service environment with service-name DNS and persistent named volumes. |
| Next.js, React, TypeScript | Separate frontend with typed API calls, route-based pages, and a clear boundary from the backend services. |

These are architectural choices, not proof of production readiness. An interview answer is stronger when it includes the trade-off and the conditions under which another choice might be better.

## 5. `docker-compose.yml` in detail

The Compose file defines five backend/infrastructure services and two named volumes. It does **not** start the dashboard.

### PostgreSQL

- Uses `postgres:16-alpine`.
- Reads user, password, and database name from environment variables.
- Persists database files in the named `pgdata` volume. Recreating the container normally keeps the data.
- Publishes port `5432` to the host for local tools; production access should normally be restricted.
- Runs `pg_isready` every five seconds as a health check. Other dependent services wait for it to be healthy.

### Redis

- Uses `redis:7-alpine`.
- Enables append-only persistence and stores data in the named `redisdata` volume.
- Publishes `6379` to the host for local access; reconsider this exposure for production.
- Uses `redis-cli ping` as a health check.

### Rate-limiter service

- Builds from `./rate-limiter` using that directory's Dockerfile.
- Loads shared settings from `.env` and explicitly sets Docker-network addresses for Redis and PostgreSQL.
- Waits for Redis and PostgreSQL health checks.
- Does not publish port `3000` to the host. Nginx can reach it by the Compose service name over the default Compose network.

### Management API

- Builds from `./management-api`.
- Waits for Redis and PostgreSQL health checks.
- Publishes `4000:4000`, so it is reachable directly from the host as well as through Nginx. This is convenient during development but should be a deliberate production decision.
- Mounts `./migrations` read-only at `/app/migrations`, allowing the migration runner to read SQL files without copying them into the image.

### Nginx

- Uses `nginx:alpine` and publishes host port 80.
- Mounts `nginx.conf` read-only.
- Depends on the gateway and Management API starting. These two dependencies do not have application health checks in this Compose file, so “started” does not guarantee “ready.”

Compose creates a default private network, so services resolve one another by service name, such as `redis` and `management-api`. The `pgdata` and `redisdata` named volumes are managed by Docker. Database migrations are not automatically run by Compose; the getting-started guide asks the developer to run them separately.

Related files: [docker-compose.yml](../docker-compose.yml), [nginx.conf](../nginx/nginx.conf), [rate-limiter Dockerfile](../rate-limiter/Dockerfile), [Management API Dockerfile](../management-api/Dockerfile), and [getting-started.md](getting-started.md).

## 6. Data model and migrations

The SQL migrations create these main tables:

- **`tenants`:** tenant identity, project key, password hash, plan, upstream URL, status, and role.
- **`rate_rules`:** tenant-owned route, keying strategy, maximum requests, window size, and priority.
- **`usage_logs`:** allowed and blocked request totals per tenant per hour.
- **`subscriptions`:** Razorpay subscription/plan identifiers, status, and billing-cycle timestamps.
- **`_migrations`:** migration filenames already applied.

Foreign keys connect tenant-owned data to `tenants`; cascading deletion removes dependent rules, logs, and subscriptions. Indexes support project-key/email lookup, tenant rule retrieval by priority, and tenant usage history.

The migration runner sorts `.sql` filenames, skips filenames recorded in `_migrations`, and applies each pending migration in a transaction. See [migrate.js](../management-api/src/migrate.js) and [migrations/](../migrations).

## 7. Management API, authentication, and dashboard

The Management API exposes registration/login, rule CRUD, usage, billing, and owner/admin routes. Passwords are hashed with bcrypt; login issues a JWT used by protected endpoints. The API verifies the token and uses its tenant ID to scope tenant operations. Owner endpoints additionally check the role.

Rule mutations update PostgreSQL and invalidate that tenant's cached rules in Redis. The next gateway request reloads the rules. Usage tracking groups events into hourly aggregates and uses an upsert to increment the appropriate allowed or blocked count, rather than storing one row per request.

The dashboard calls the API through a typed fetch wrapper. It uses React Query for server-state fetching and Recharts for charts. Its cookie and middleware checks are convenience mechanisms for the browser UI; they are not a substitute for API-side JWT verification and authorization.

Relevant files: [Management API entry point](../management-api/src/index.js), [authentication middleware](../management-api/src/middleware/authenticate.js), [auth routes](../management-api/src/routes/auth.js), [rule routes](../management-api/src/routes/rules.js), [usage routes](../management-api/src/routes/usage.js), and [dashboard API client](../dashboard/src/lib/api.ts).

## 8. Billing and plan enforcement

Plan limits are centralized in [planLimits.js](../management-api/src/planLimits.js). The Management API uses them to validate rules, expose plan information, and calculate the effect of downgrades. Billing routes create and cancel Razorpay subscriptions; webhook events update subscription and tenant plan state.

For a downgrade, the API can preview which rules would be removed. This is a useful product pattern because it lets the customer understand the impact before destructive cleanup.

Important production topics include transactional handling of plan changes and rule deletion, webhook signature verification, idempotency for retried events, and reconciliation if the payment provider and local database disagree.

## 9. Improvement scope, ordered by priority

Describe these as opportunities, not as capabilities already completed.

### Security and correctness first

1. **Secrets:** require a strong `JWT_SECRET` at startup instead of falling back to a known development value. Keep production credentials out of source control and replace any seeded default owner credentials.
2. **Project keys:** the schema and gateway query appear to store and compare project keys as plaintext, despite documentation describing them as hashed. Hash keys at rest and design a safe lookup approach; add key rotation and cache invalidation.
3. **Webhook verification:** require a signature when a webhook secret is configured, verify the exact raw request bytes, and make event processing idempotent. Return a failure status when processing fails if the payment provider should retry.
4. **Upstream URL safety:** customers control the upstream URL and the gateway makes outbound requests to it. Validate protocols and destinations, block internal/private address ranges, and defend against DNS rebinding to reduce SSRF risk.
5. **Proxy trust:** configure Express to trust only the known proxy hop(s), and ensure the edge proxy sanitizes forwarding headers. Blindly trusting forwarded IP headers can make IP-based limits spoofable.
6. **Validation:** validate field types and bounds on both create and update paths, including route patterns, `keyBy`, `windowMs`, and date query parameters. Put a maximum on usage-history query ranges.
7. **Browser token storage:** the dashboard stores the JWT in a JavaScript-readable cookie. Consider a server-managed, `HttpOnly`, `Secure`, `SameSite` cookie design to reduce token theft from XSS.

### Reliability, scale, and operations

8. **Failure policy:** explicitly decide whether Redis or PostgreSQL outages should fail open or fail closed, and test that behavior.
9. **Health and observability:** add health checks for Node services, structured logs, metrics, tracing, and alerts for latency, rejection rates, dependency health, and queue/backlog issues.
10. **Rate-limit response:** calculate a more precise reset/retry estimate; consider whether blocked requests should contribute to abuse metrics.
11. **Redis efficiency:** measure Sorted Set memory use and Lua latency under representative load. Consider token-bucket or approximate algorithms only if semantics permit and measurements justify them.
12. **Database lifecycle:** set usage retention/partitioning policies, review pool sizes, and test database behavior under sustained writes.
13. **Deployment hardening:** restrict direct host exposure of PostgreSQL, Redis, and the Management API; use TLS, secret management, resource limits, non-root containers, and production image practices.
14. **Automated testing:** add unit tests for rule matching and plan limits, integration tests for cache invalidation and tenant isolation, concurrent rate-limit tests, and tests for webhook replay and upstream URL validation.

## 10. Discrepancies to know before an interview

The implementation is more authoritative than older documentation. Be ready to explain these differences honestly:

- The docs say project keys are hashed, but registration stores the generated key directly and the gateway looks up that value.
- The API reference describes login with email and project key; the implementation uses email and password.
- Registration requires a password in code, while some examples omit it.
- The dashboard documentation's login description is stale relative to its API client, which sends email and password.
- Usage is aggregated by tenant and hour. Route-level and per-IP usage are documented in code as future enhancements/placeholders.
- The gateway's `Retry-After` is the configured window length, not the exact time until the oldest request expires.
- The dashboard is in this workspace but is not part of the Compose stack.
- Route matching iterates rules sorted by priority. A high-priority catch-all can therefore win before a lower-priority exact route; route specificity is not automatically preferred over priority.

Pointing out these items demonstrates that you inspected the implementation rather than memorizing marketing claims.

## 11. Likely interview questions

### Why not keep counters in PostgreSQL?

The request path needs a fast shared counter. Redis is better suited to that hot-path workload; PostgreSQL remains the durable source for configuration and reporting.

### Why Lua instead of separate Redis commands?

The check and increment must be one atomic operation. Separate commands can interleave under concurrency and allow more requests than the configured maximum.

### How are tenants isolated?

The project key resolves to a tenant ID, database queries scope tenant-owned resources to that ID, and rate-limit Redis keys include tenant identity. This prevents different tenants from sharing counters under normal operation.

### What happens when a rule changes?

The Management API writes the change to PostgreSQL and deletes the tenant's rule-cache entry in Redis. The gateway then reloads the rules on the next cache miss.

### What is the main scaling concern?

Every gateway request performs a Redis rate-limit operation, and the current Sorted Set design stores each allowed request in the window. Usage also performs an asynchronous database upsert for requests. Measure these costs and dependency saturation under realistic load before optimizing.

### What would you improve first?

I would address security-sensitive gaps first: secrets, project-key storage, webhook verification, upstream URL validation, and proxy trust. Then I would add automated concurrency/integration tests and production observability before performance tuning.

### How would you test tenant isolation?

Create two tenants with independent rules, exhaust one tenant's quota, then verify the other remains allowed. Also attempt cross-tenant rule updates/deletes and verify they are rejected. The manual smoke tests already include a basic independent-counter check.

## 12. Useful files to study

- Project overview: [README.md](../README.md)
- Service orchestration: [docker-compose.yml](../docker-compose.yml)
- HTTP routing: [nginx.conf](../nginx/nginx.conf)
- Gateway pipeline: [rateLimiter.js](../rate-limiter/src/rateLimiter.js)
- Tenant and rule caches: [tenantResolver.js](../rate-limiter/src/tenantResolver.js), [ruleLoader.js](../rate-limiter/src/ruleLoader.js)
- Atomic algorithm: [slidingWindow.lua](../rate-limiter/src/lua/slidingWindow.lua)
- Forwarding and usage: [forwarder.js](../rate-limiter/src/forwarder.js), [usageTracker.js](../rate-limiter/src/usageTracker.js)
- Management API: [management-api/src/](../management-api/src/)
- Schema: [migrations/](../migrations/)
- Smoke and load tests: [manual.sh](../tests/manual.sh), [loadtest.js](../tests/loadtest.js)

## 13. A concise closing pitch

“I built RateLatch as a multi-tenant gateway that can enforce configurable HTTP limits without requiring changes to a customer's backend. The interesting engineering part is the request-path coordination: tenant resolution and rule caching, an atomic Redis sliding-window check, and proxying only after the decision. PostgreSQL stores durable configuration and aggregated usage, while Compose makes the services reproducible locally. My next production-readiness priorities would be key/secret handling, upstream URL protection, verified and idempotent webhooks, explicit dependency-failure behavior, and stronger automated concurrency tests.”
