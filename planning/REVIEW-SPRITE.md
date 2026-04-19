# FinAlly PLAN.md — Sprite Review

**Reviewed by**: Claude Code (Sprite VM)
**Date**: 2026-04-19
**Source**: `planning/PLAN.md`

---

## Summary

The plan is well-structured and thorough. It describes a full-stack AI trading workstation with a clear architecture, defined API contracts, database schema, and testing strategy. The decisions are well-reasoned and the scope is appropriate for a capstone course project.

---

## Strengths

- **Clear single-container architecture** — one Docker command to run, one port, no service orchestration. Excellent for a course demo environment.
- **Good technology choices** — SSE over WebSockets is the right call for one-way push; static Next.js export eliminates CORS complexity; SQLite is appropriate for single-user.
- **`user_id` future-proofing** — defaulting to `"default"` throughout the schema is a clean way to support multi-user later without a migration.
- **Two-implementation market data strategy** — simulator + Massive API behind a shared interface is a good abstraction; the fallback to simulation when no API key is set is developer-friendly.
- **LLM mock mode** — `LLM_MOCK=true` for E2E tests is essential; deterministic test runs without API costs or flakiness.
- **Auto-execution of LLM trades** — deliberate and well-justified; fits the agentic AI demo purpose perfectly.
- **Lazy DB initialization** — no migration step, no manual setup; clean for course participants.

---

## Issues & Recommendations

### 1. Missing Frontend Directory in Structure (Minor)

The directory tree in Section 4 shows `frontend/` as a top-level directory but does not include it in the `Key Boundaries` summary narrative, which only mentions `backend/`, `db/`, `planning/`, and `test/`. Add a `frontend/` bullet for completeness and symmetry.

### 2. Chat Endpoint — No Streaming, Needs Timeout Guidance (Moderate)

Section 9 states the `/api/chat` endpoint returns a complete JSON response (no streaming) because "Cerebras inference is fast enough." This is reasonable, but the plan does not specify a timeout for the HTTP request. LLM calls can occasionally be slow. Recommend documenting a client-side timeout (e.g., 30s) and a server-side `asyncio.wait_for` guard so hung requests don't block the backend.

### 3. Portfolio Snapshots — Background Task Not Documented in Architecture (Minor)

Section 7 mentions portfolio snapshots are "recorded every 30 seconds by a background task." This background task is not mentioned in the architecture overview (Section 3) or the directory structure. It should be called out alongside the market data background task so implementers know to expect two long-running async tasks in the FastAPI app.

### 4. SSE Stream Scope — Single User Only (Noted Limitation)

Section 6 states the SSE stream pushes updates for "all tickers known to the system" and that "in the single-user model this is equivalent to the user's watchlist." This is correct but means the stream broadcasts all tickers regardless of what the user is watching. If someone adds a ticker that's not in the simulator's seed list, the plan doesn't clarify whether the simulator dynamically adds it or ignores it. Recommend clarifying this edge case.

### 5. `watchlist` vs. Simulator Ticker Set — Potential Mismatch (Moderate)

The watchlist API allows adding arbitrary tickers (POST `/api/watchlist`). The simulator generates prices only for its seed tickers. The plan does not define what happens when a user adds a ticker not in the simulator's set — does the simulator start generating prices for it? Does the price show as "N/A"? This gap could cause frontend confusion. Recommend documenting the expected behavior.

### 6. No Rate Limiting on Trade Endpoint (Minor)

`POST /api/portfolio/trade` has no mention of rate limiting or idempotency. Rapid double-clicks or network retries could result in duplicate trades. For a course demo this is low-risk, but noting it as a known limitation would help implementers decide if they want a simple debounce on the frontend.

### 7. Dockerfile — Static File Copy Path Ambiguity (Minor)

Section 11 says the Dockerfile copies "frontend build output into a static/ directory." It's not explicit whether this is `/app/static/` or a path relative to the backend's working directory. The FastAPI static file mount path should be defined here to avoid implementer guesswork.

### 8. E2E Tests — No CI/CD Pipeline Defined (Minor)

Section 12 describes E2E test infrastructure well but doesn't mention how or where these tests run automatically (GitHub Actions, etc.). Given this is a course project that students fork, a sample CI workflow file would be valuable. Recommend noting this as a stretch goal or adding a brief CI section.

---

## Schema Notes

- `positions.quantity` is typed `REAL` — this correctly supports fractional shares, consistent with the stated design.
- `trades` is append-only with no `updated_at` — correct for an audit log pattern.
- `chat_messages.actions` stores JSON as TEXT — acceptable for SQLite; implementers should ensure the backend always serializes/deserializes this field consistently (e.g., always `json.dumps` on write, `json.loads` on read).

---

## Overall Assessment

The plan is production-quality documentation for a course capstone. The architecture is sound, the tradeoffs are well-justified, and the scope is well-bounded. The issues above are mostly minor clarifications rather than design flaws. The most actionable items are **#2** (chat timeout), **#4/#5** (SSE/watchlist ticker mismatch), and **#7** (Dockerfile static path). Addressing these will prevent implementer confusion and reduce back-and-forth during the build phase.
