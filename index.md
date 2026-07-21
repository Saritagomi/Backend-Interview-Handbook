# Backend Interview Questions & Answers (Most Asked)

A revision handbook covering the backend topics that come up in almost every interview beyond core Node.js — databases, APIs, middleware, auth, caching, system design, queues, security, observability, and testing. Answers are written the way you'd say them out loud in the interview.

---

## SECTION 1 — Databases

### Q1. SQL vs NoSQL — when do you use each?

- **SQL** (Postgres, MySQL) – structured data, fixed schema, relations and joins, ACID guarantees. Use when data is relational and consistency matters (payments, orders, users).
- **NoSQL** (MongoDB, Redis, Cassandra) – flexible schema, scales horizontally, high write throughput. Use for large, evolving, or denormalized data (logs, catalogs, real-time feeds).

Many systems use both — SQL for core data, NoSQL for caching or high-volume data.

### Q2. What is an index and how does it work?

An index is a data structure (usually a B-tree) that lets the database find rows quickly without scanning the whole table — like an index in a book. It speeds up reads on the indexed column but slows down writes slightly, because the index also has to be updated. Index the columns you filter, join, or sort on.

### Q3. What is the downside of too many indexes?

Every insert, update, and delete has to update all the indexes, so writes get slower and you use more storage. So you index what you query often, not every column.

### Q4. What is normalization vs denormalization?

- **Normalization** – splitting data into related tables to remove duplication. Keeps data consistent, but needs joins to read.
- **Denormalization** – deliberately duplicating data into one place to avoid joins. Faster reads, but you must keep copies in sync.

Normalize for write-heavy/consistency-critical systems; denormalize for read-heavy systems.

### Q5. What is a transaction and what does ACID mean?

A transaction is a group of operations that either all succeed or all fail together. ACID stands for:
- **Atomicity** – all or nothing.
- **Consistency** – the DB moves from one valid state to another.
- **Isolation** – concurrent transactions don't interfere.
- **Durability** – once committed, changes survive crashes.

Example: transferring money — debit and credit must both happen or neither.

### Q6. What are isolation levels?

They control how much one transaction sees of another's uncommitted work. From weakest to strongest: **Read Uncommitted → Read Committed → Repeatable Read → Serializable**. Higher isolation means fewer anomalies (dirty reads, non-repeatable reads, phantom reads) but less concurrency. Most apps use Read Committed.

### Q7. What is connection pooling and why use it?

Opening a database connection is expensive. A connection pool keeps a set of reusable connections open, so requests borrow and return them instead of opening new ones each time. This bounds concurrency and cuts latency.

### Q8. What is the N+1 query problem?

You run one query to fetch a list, then one more query per item — so N items cause N+1 queries, which is slow. Fix it with a join, an `IN (...)` query, or a batching layer like DataLoader.

### Q9. How do you optimize a slow query?

Run `EXPLAIN` to see the query plan, add indexes on filtered/joined columns, avoid `SELECT *`, reduce joins, paginate large results, and cache repeated queries. Check whether it's doing a full table scan and fix that first.

### Q10. What is sharding and replication?

- **Replication** – copying data to multiple servers. Read replicas handle read load; if the primary fails, a replica takes over.
- **Sharding** – splitting data across multiple servers by a key (e.g. user ID), so each holds a portion. Used when one server can't hold or handle all the data.

---

## SECTION 2 — API Design

### Q11. What are REST principles?

REST is an architectural style using HTTP where everything is a **resource** accessed by URL. Key ideas: use proper HTTP methods (GET read, POST create, PUT/PATCH update, DELETE remove), be **stateless** (each request carries all it needs), use meaningful status codes, and keep URLs resource-based (`/users/123/orders`).

### Q12. What are the common HTTP status codes?

- **2xx success** – 200 OK, 201 Created, 204 No Content
- **3xx redirect** – 301 Moved, 304 Not Modified
- **4xx client error** – 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 429 Too Many Requests
- **5xx server error** – 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable

### Q13. REST vs GraphQL vs gRPC?

- **REST** – simple, cacheable, resource-based. Can over-fetch or under-fetch data.
- **GraphQL** – client requests exactly the fields it needs from one endpoint. Great for varied clients; adds complexity (N+1, caching, query cost).
- **gRPC** – binary protocol (Protocol Buffers) over HTTP/2, very fast, strongly typed. Great for internal service-to-service calls.

### Q14. How do you version an API?

Most commonly in the URL (`/v1/users`), or via headers (`Accept: application/vnd.api.v2+json`). Versioning lets you change the API without breaking existing clients. Deprecate old versions with clear timelines.

### Q15. What is pagination and why is it needed?

Instead of returning thousands of records at once, you return them in pages. Two styles:
- **Offset-based** (`?page=2&limit=20`) – simple, but slow on deep pages.
- **Cursor-based** (`?after=lastId`) – efficient and stable for large or changing datasets.

### Q16. What is idempotency in APIs?

An idempotent request gives the same result no matter how many times it's sent. GET, PUT, and DELETE are naturally idempotent; POST is not. For critical POSTs (like payments), you pass an **idempotency key** so a retry doesn't create a duplicate.

### Q17. What is rate limiting and how do you implement it?

Rate limiting caps how many requests a client can make in a time window, to prevent abuse and protect the server. Common algorithms: token bucket, sliding window. Often implemented with Redis storing a counter per client, returning **429 Too Many Requests** when exceeded.

---

## SECTION 3 — Middleware & Request Lifecycle

### Q18. What is middleware?

Middleware is a function that runs during the request-response cycle, with access to the request, response, and a `next()` function. It can run logic, modify the request/response, end the request, or pass control on. Used for logging, auth, body parsing, validation, and error handling.

### Q19. Does middleware order matter?

Yes. Middleware runs in the order it's registered. Body parsers and auth must run before route handlers, and the error-handling middleware must be registered last so it catches everything.

### Q20. Walk through the request lifecycle.

Request arrives → global middleware runs (logging, parsing, CORS) → auth middleware verifies the user → route matching → validation middleware → controller/handler runs business logic → response sent. If any step calls `next(err)`, it jumps to the error handler.

### Q21. How do you write an error-handling middleware?

In Express, an error handler takes four arguments and is registered last:

```js
app.use((err, req, res, next) => {
  logger.error(err);
  res.status(err.status || 500).json({ message: err.message });
});
```

Any `next(err)` sends the error straight here.

---

## SECTION 4 — Authentication & Authorization

### Q22. What's the difference between authentication and authorization?

- **Authentication** – verifying *who* you are (login).
- **Authorization** – verifying *what* you're allowed to do (permissions).

You authenticate first, then authorize.

### Q23. JWT vs sessions?

- **Sessions** – server stores session data, client holds a session ID cookie. Stateful; easy to revoke; needs shared storage when scaled.
- **JWT** – a signed token the client holds and sends each request; server verifies the signature without storing anything. Stateless and scalable, but harder to revoke before expiry.

### Q24. How does JWT work?

On login, the server creates a token with three parts — header, payload (claims like user ID), and a signature — and signs it with a secret. The client sends it in the `Authorization: Bearer` header. The server verifies the signature to trust the token. The payload is only base64-encoded, not encrypted, so never put secrets in it.

### Q25. Why use refresh tokens?

Access tokens are kept short-lived (minutes) to limit damage if stolen. A longer-lived **refresh token** is used to get new access tokens without logging in again. Refresh tokens are stored securely and can be revoked.

### Q26. What is OAuth 2.0?

OAuth 2.0 is a standard that lets a user grant a third-party app limited access to their account without sharing their password — like "Sign in with Google." The app receives a token from the provider instead of credentials.

### Q27. What is RBAC?

Role-Based Access Control — you assign users roles (admin, editor, viewer), and permissions are attached to roles rather than individual users. Middleware checks the user's role before allowing an action.

---

## SECTION 5 — Caching

### Q28. What is caching and why use it?

Caching stores frequently accessed data in fast storage so you don't recompute or refetch it, cutting latency and database load. Example: cache a user's profile in Redis instead of querying the DB every request.

### Q29. What caching strategies exist?

- **Cache-aside (lazy)** – app checks cache first; on miss, reads DB and populates cache. Most common.
- **Write-through** – write to cache and DB together; cache always fresh.
- **Write-behind** – write to cache, then DB asynchronously; fast but riskier.

### Q30. What is cache invalidation?

Deciding when cached data is stale and removing/updating it. Options: set a **TTL** (expiry), delete the cache entry on write, or version the keys. It's hard because stale cache serves wrong data, but over-invalidating kills the benefit.

### Q31. In-memory cache vs Redis?

- **In-memory** (inside the process) – fastest, but not shared across instances and lost on restart.
- **Redis** – separate service, shared across all instances, survives restarts. Use Redis when running multiple servers.

---

## SECTION 6 — System Design & Architecture

### Q32. Monolith vs microservices?

- **Monolith** – one codebase and deployment. Simpler to build, test, and debug. Best to start with.
- **Microservices** – app split into small independent services. Scale and deploy independently, but add complexity (networking, data consistency, monitoring).

Move to microservices only when you have clear boundaries and scaling/team needs.

### Q33. How do microservices communicate?

- **Synchronous** – REST or gRPC (request-response; caller waits).
- **Asynchronous** – message queues / events (Kafka, RabbitMQ) where services publish and consume messages without waiting.

Prefer async events for decoupling; use sync when you need an immediate answer.

### Q34. What is load balancing?

A load balancer distributes incoming requests across multiple server instances so no single one is overwhelmed. Strategies include round-robin, least-connections, and IP hash. It also enables high availability by routing away from unhealthy instances.

### Q35. Horizontal vs vertical scaling?

- **Vertical** – add more power (CPU/RAM) to one server. Simple, but has a ceiling.
- **Horizontal** – add more servers and distribute load. Scales further; requires the app to be stateless.

### Q36. How do you design for resilience?

- **Timeouts** on every external call.
- **Retries** with exponential backoff + jitter.
- **Circuit breaker** – stop calling a failing service temporarily so it can recover.
- **Idempotency** so retries are safe.
- **Graceful degradation** – serve partial or cached data instead of failing completely.

### Q37. What is a circuit breaker?

A pattern that monitors calls to a dependency. If failures cross a threshold, it "opens" and fails fast for a while instead of hammering the broken service, then tries again after a cooldown. Protects the system from cascading failures.

### Q38. How would you design a URL shortener / rate limiter / notification system? (open-ended)

Interviewers want your *approach*: clarify requirements, estimate scale, define the API, choose data storage, identify bottlenecks, and discuss trade-offs. For a URL shortener: generate a short key (base62 of an ID or hash), store key→URL mapping in a fast DB, cache popular ones in Redis, and handle redirects with a 301/302.

---

## SECTION 7 — Message Queues & Async Processing

### Q39. Why use a message queue?

To decouple services and handle work asynchronously. The producer drops a message and moves on; a consumer processes it later. Benefits: buffering spikes, retrying failures, and not blocking the user (e.g. sending emails in the background).

### Q40. What is pub/sub?

Publish/Subscribe — a publisher sends messages to a topic, and multiple subscribers each receive a copy. Good for broadcasting events (e.g. "order placed") to several services at once.

### Q41. What are consumer groups?

In systems like Kafka, a consumer group lets multiple consumers share the work of reading a topic — each message goes to only one consumer in the group. This scales processing horizontally.

### Q42. At-least-once vs exactly-once delivery?

- **At-least-once** – a message may be delivered more than once (on retry), so consumers must be **idempotent**.
- **Exactly-once** – each message processed once; harder and more expensive to guarantee.

Most systems use at-least-once + idempotent consumers.

### Q43. What are background jobs?

Tasks run outside the request cycle — sending emails, generating reports, processing images. A queue holds jobs and worker processes pick them up, keeping the API fast and responsive.

---

## SECTION 8 — Security

### Q44. What are the main backend security practices?

- Validate and sanitize all input.
- Use parameterized queries (prevent SQL injection).
- Hash passwords with bcrypt/argon2.
- Use HTTPS everywhere.
- Set secure HTTP headers (helmet).
- Rate-limit endpoints.
- Store secrets in a secret manager, not in code.
- Keep dependencies patched.

### Q45. What is SQL injection and how do you prevent it?

An attacker injects malicious SQL through input to manipulate your query. Prevent it by using **parameterized queries / prepared statements** so input is treated as data, never as executable SQL. Never build queries by string concatenation.

### Q46. What is XSS and CSRF?

- **XSS (Cross-Site Scripting)** – attacker injects malicious scripts into pages viewed by others. Prevent by escaping output and setting a Content-Security-Policy.
- **CSRF (Cross-Site Request Forgery)** – tricks a logged-in user's browser into making unwanted requests. Prevent with anti-CSRF tokens and SameSite cookies.

### Q47. How do you store passwords securely?

Never store plain text. Hash them with a slow, salted algorithm like **bcrypt** or **argon2**. The salt prevents rainbow-table attacks, and slowness makes brute-forcing expensive.

### Q48. How do you manage secrets?

Keep them out of code and git. Use environment variables or a dedicated secret manager (AWS Secrets Manager, Vault). Rotate them periodically and restrict access.

---

## SECTION 9 — Observability & Production

### Q49. What are the three pillars of observability?

- **Logs** – discrete events (what happened).
- **Metrics** – numeric measurements over time (latency, error rate, throughput).
- **Traces** – the path of a single request across services.

Together they let you understand and debug a running system.

### Q50. What is structured logging and why use correlation IDs?

Structured logging writes logs as JSON with consistent fields instead of plain text, so they're searchable. A **correlation/request ID** is attached to every log line for one request (and passed across services), so you can trace a single request end-to-end.

### Q51. How do you debug a slow API in production?

Check metrics for where the time goes: is it the DB (slow query, missing index), an external call, or CPU work blocking the loop? Use traces to find the slow span, check logs around the request, and reproduce with the same input. Measure before optimizing.

### Q52. How do you do a zero-downtime deployment?

Use rolling or blue-green deploys behind a load balancer, with health checks so traffic only goes to ready instances. Combine with **graceful shutdown** — on shutdown, stop taking new requests, finish in-flight ones, then exit.

### Q53. What is graceful shutdown?

When the app gets a stop signal (SIGTERM), it stops accepting new requests, finishes the ones in progress, closes DB connections, then exits — so no request is dropped mid-flight during a deploy or restart.

---

## SECTION 10 — Testing

### Q54. What are the types of tests?

- **Unit** – test a single function/module in isolation, dependencies mocked. Fast, most numerous.
- **Integration** – test how parts work together (e.g. API + real DB).
- **End-to-end (e2e)** – test the full flow like a real user. Slow, fewest.

This is the "testing pyramid."

### Q55. What is mocking?

Replacing a real dependency (DB, external API, time) with a fake version you control, so tests are fast, isolated, and deterministic. You mock at boundaries, not your own business logic.

### Q56. How do you test async code?

Use async/await in the test and assert on the resolved or rejected result. For rejections: `await expect(fn()).rejects.toThrow()`. Use fake timers for time-based code to avoid flaky, slow tests.

### Q57. What makes a good test suite?

Fast, reliable (no flakiness), independent (tests don't depend on each other's state), and focused on behavior rather than implementation. Coverage is useful but chasing 100% isn't the goal — test the important paths and edge cases.

---

## Quick Recall Table

Cover the right side and test yourself.

| Question | Key point |
|---|---|
| Speeds up reads, slows writes | Index |
| All-or-nothing operation | Transaction |
| A=Atomicity, C, I, D | ACID |
| Reuses DB connections | Connection pooling |
| One query per item problem | N+1 |
| Copy data to multiple servers | Replication |
| Split data by key across servers | Sharding |
| Same result on repeat request | Idempotency |
| 429 status means | Too Many Requests |
| Cap requests per client | Rate limiting |
| Stateless auth token | JWT |
| Short + long lived tokens | Access + refresh |
| "Sign in with Google" standard | OAuth 2.0 |
| Permissions by role | RBAC |
| Check cache, then DB on miss | Cache-aside |
| Shared cache across instances | Redis |
| Stop calling a failing service | Circuit breaker |
| Retry safely | Backoff + jitter + idempotency |
| One message → one consumer in group | Consumer group |
| Message may arrive twice | At-least-once |
| Prevents SQL injection | Parameterized queries |
| Password hashing | bcrypt / argon2 |
| Trace one request across services | Correlation ID |
| Logs, metrics, traces | Three pillars of observability |
| Finish requests then exit | Graceful shutdown |
| Fast isolated tests | Unit tests |

---

**How to revise:** read all questions once, mark the ones you can't answer instantly, drill those, then run the recall table before the interview. Pair this with your Node.js handbook for full backend coverage.
