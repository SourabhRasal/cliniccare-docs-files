# ClinicCare V2 — Scenario-Based Interview Questions

Likely questions an interviewer will ask, with clear answers.

---

## System Design & Architecture

---

**Q: Two doctors submit RAG queries at the same time. What happens?**

FastAPI is async — both requests run concurrently as coroutines. Each request goes through its own Redis cache check, then its own ChromaDB query, then its own OpenAI call. There's no shared mutable state between requests, so they don't interfere. The Redis cache means if both doctors ask the same question about the same patient within 1 hour, the second request gets the cached result instantly without hitting ChromaDB or OpenAI at all.

---

**Q: What happens if the OpenAI API is down?**

The RAG query fails with a 500 error and the doctor sees an error message. There's no fallback LLM right now — it would need to be added explicitly (e.g., try OpenAI, fall back to a local model). The Redis cache means previously answered queries still work from cache during an outage. The rest of the app — patient management, visit recording, calendar — continues working normally since they don't depend on OpenAI.

---

**Q: What happens if Redis goes down?**

On startup, the Redis connection error is caught and logged as a warning. The app starts normally. At query time, the cache check is skipped — every RAG query goes directly to ChromaDB + OpenAI. Slower (2–5 seconds instead of ~0ms for cached results), but fully functional.

---

**Q: What happens if Supabase (LangGraph checkpointer) is unavailable?**

The graph builder falls back to `MemorySaver` — an in-memory checkpointer. Agent conversations still work but state is lost on server restart. This is implemented explicitly in `graph.py` with a try/except around the Supabase connection.

---

**Q: How would you scale this to 100 concurrent doctors?**

- **Horizontal scaling:** Run multiple FastAPI instances behind a load balancer (e.g., Render's auto-scaling). FastAPI is stateless — each instance reads from the same MongoDB/Redis/ChromaDB.
- **Redis for session cache:** Already in place.
- **Connection pooling:** Motor (async MongoDB driver) already uses a connection pool.
- **ChromaDB:** Scales independently as a managed service.
- **Bottleneck:** OpenAI rate limits. Solution: add a request queue with priority, or use a higher-tier OpenAI plan.

---

**Q: The MongoDB `visits` collection has millions of records. How does RAG retrieval stay fast?**

RAG retrieval doesn't query MongoDB for the actual retrieval step — it queries ChromaDB (vector store). ChromaDB uses ANN (Approximate Nearest Neighbour) indexing (HNSW), which scales to millions of vectors with millisecond lookup. The `patient_id` metadata filter in ChromaDB narrows the search to only that patient's visits before computing similarity. MongoDB is only hit when saving visits and updating embedding status.

---

## Database Questions

---

**Q: Why not use PostgreSQL for everything instead of MongoDB + ChromaDB + Supabase?**

PostgreSQL can do vector search (pgvector) and handle patient records. I used MongoDB because:
1. Clinical records have variable structure — different patients have different numbers of allergies, medications, conditions. MongoDB's document model handles this naturally without nullable columns.
2. ChromaDB Cloud is a purpose-built managed vector store with better tooling for embedding management (metadata filtering, collection management).
3. Supabase is PostgreSQL — it's already used for LangGraph state. The split is by responsibility: clinical data in MongoDB, vectors in ChromaDB, agent state in Postgres.

---

**Q: You use MongoDB transactions for visit saves. Aren't transactions expensive in MongoDB?**

Yes, multi-document transactions in MongoDB have overhead compared to single-document operations. But a visit save is an infrequent, user-initiated action — not a high-throughput bulk operation. The correctness guarantee (patients and visits stay in sync) is worth the overhead. For high-throughput writes (like bulk imports), I'd use a different strategy.

---

**Q: What's `embedding_status` and why does it exist?**

It tracks which visits have been embedded into ChromaDB. When a doctor saves a visit, it starts as `"pending"`. After the admin runs the embedding pipeline, it becomes `"embedded"`. If the embedding fails, it becomes `"failed"` and can be retried.

This status field lets the admin panel show a clear queue view, lets the sync-check endpoint detect mismatches between MongoDB and ChromaDB, and lets the retry endpoint target only failed visits. Without it, you'd have no way to know which visits are in ChromaDB without querying ChromaDB for every visit.

---

## Agent System Questions

---

**Q: How does the supervisor decide which agent to call?**

The supervisor is an LLM call with a routing prompt. It receives the user's message and their staff role, then outputs a routing decision (which agent to send to). For example: "Book an appointment for Rahul" → SchedulingAgent. "What did the patient take last month?" → RAGAgent. Doctors are restricted to RAGAgent and CalendarAgent regardless of message content — the routing prompt enforces this.

---

**Q: What if the supervisor routes to the wrong agent?**

The agent will try to handle the request and either return a reasonable response or say it can't help. The conversation history is preserved via thread_id, so the user can correct it and the next message goes through supervisor routing again. In practice, the routing is reliable for clear intent. Edge cases (ambiguous queries) sometimes need clarification.

---

**Q: How does the SchedulingAgent handle a slot conflict?**

It calls CalendarAgent to check available slots for the requested date and doctor. If the requested slot is taken, CalendarAgent returns the free slots. SchedulingAgent then asks the user to pick from the available options. If they confirm a valid slot, SchedulingAgent writes to the appointments collection and hands off to NotificationAgent to send the confirmation email.

---

**Q: What's a "thread" in the context of LangGraph?**

A thread is a persistent conversation session identified by a UUID (`thread_id`). All messages in a thread share the same `AgentState` — patient context, collected fields, registration state, etc. The PostgresSaver serialises this state to Supabase after every node execution. When the next message arrives with the same `thread_id`, the state is loaded from Supabase and the conversation continues exactly where it left off — even if the backend was restarted between messages.

---

## RAG & AI Questions

---

**Q: What is RRF (Reciprocal Rank Fusion) and why use it?**

RRF is an algorithm for merging two ranked lists into one. The formula is: `score = Σ 1 / (k + rank_i)` where `k` is a constant (usually 60) and `rank_i` is the position of the document in each list. Documents that appear near the top of both lists get the highest combined score. It works better than simple score averaging because scores from different retrieval systems (cosine similarity vs. BM25 TF-IDF) are on incomparable scales.

---

**Q: Why use a CrossEncoder reranker on top of the retrieval results?**

The initial retrieval (vector search + BM25) uses embedding similarity as a proxy for relevance. Embeddings are computed independently for the query and each document — they don't "see" each other. A CrossEncoder takes the query and document together and scores their joint relevance — much more accurate, but slower. Running it over 5–10 top candidates (not the full corpus) gives a big accuracy boost at manageable latency.

---

**Q: How do you prevent one doctor from seeing another doctor's RAG results?**

Two layers:
1. **ChromaDB filter:** The query passes `doctor_id` as a metadata filter to ChromaDB. Only vectors that were embedded with that `doctor_id` are considered. (Admins pass `doctor_id=None` to query across all patients.)
2. **Patient ownership check:** If a `patient_id` is provided, the backend verifies the requesting doctor is the assigned doctor for that patient. If not, it returns 403 before the RAG query runs.

---

**Q: What's the difference between the RAG chatbot and the agent chatbot?**

- **RAG chatbot** (for doctors): Stateless per query, purely retrieval-based. Doctor asks about clinical history, gets an answer from embedded visit records. No booking, no actions.
- **Agent chatbot** (for receptionists/admins): Stateful multi-turn conversation via LangGraph. Can take actions — register patients, book appointments, send emails. Uses the RAG pipeline internally (via RAGAgent node) but wraps it in a full agentic workflow.

---

## Frontend Questions

---

**Q: Why TanStack Query instead of plain useEffect + fetch?**

`useEffect + fetch` requires manually managing loading states, error states, caching, and refetching logic in every component. TanStack Query provides this out of the box: automatic background refetch when the window regains focus, deduplicated requests, cache invalidation after mutations, and clean `isLoading`/`isError`/`data` states. It also makes it easy to optimistically update the UI before the server confirms a change.

---

**Q: Why Zustand instead of Redux or Context API?**

Redux is powerful but has a lot of boilerplate for a project of this size. Context API re-renders the entire tree on every state change — bad for auth state that's accessed everywhere. Zustand is minimal (~10 lines to set up), doesn't cause unnecessary re-renders (components subscribe to specific slices), and works cleanly with the `persist` middleware for sessionStorage. It's the right size for this project.

---

## Testing Questions

---

**Q: How do you prevent tests from touching production data?**

Tests use a completely separate MongoDB database — `cliniccare_test`. This is set via `TEST_MONGODB_URL` and `TEST_MONGODB_DB_NAME` in the environment. The `conftest.py` creates the test DB before the session and drops it after. The test HTTP client uses `dependency_override` to inject a Motor client pointing at the test DB instead of the production one.

---

**Q: 3 tests fail — is that a bug?**

No. The 3 failing tests in `test_patients.py` are stale tests — they were written when patient list routes were doctor-only. The implementation was later updated to allow receptionists and admins access. The tests still assert the old 403 behavior. They document a real change in business logic that wasn't reflected in the test file. The fix is straightforward: update the assertions to match current behavior. This is documented in `tests/TEST_REPORT.md`.

---

## Deployment & Production Questions

---

**Q: How would you add Celery for background embedding instead of synchronous pipeline?**

`backend/tasks.py` already has the Celery task defined — `embed_pending_visits`. It's a periodic beat task that checks for pending visits every N minutes (configurable). To enable it:
1. Set `CELERY_BROKER_URL` and `CELERY_RESULT_BACKEND` in `.env`
2. Run `celery -A backend.tasks worker --loglevel=info` alongside the FastAPI server
3. Run `celery -A backend.tasks beat` for the scheduler

The synchronous admin trigger stays as a manual override for immediate batches.

---

**Q: How would you add a new feature — say, a drug interaction checker?**

The foundation already exists: `backend/agents/drug_checker.py` is a tool that checks drug interactions. To surface it in the UI:
1. Register it as a tool in `rag_agent.py` or `receptionist_agent.py`
2. Add a UI input on the visit form that calls the tool directly via a new `/api/rag/drug-check` endpoint
3. No changes to the LangGraph graph structure needed — it's already wired as a callable tool

---

**Q: What's the biggest bottleneck in the current system?**

The synchronous embedding pipeline. Right now, `POST /api/admin/embed-batch` runs the entire embedding job in a single request — for 100 visits, this can take 30–60 seconds and blocks the HTTP connection. The fix is moving it to Celery (already scaffolded in `tasks.py`). The second bottleneck is OpenAI rate limits during large batch embedding runs.
