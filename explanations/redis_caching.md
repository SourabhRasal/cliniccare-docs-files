# Redis Caching in ClinicCare V2

## What is Redis?

Redis is an in-memory database. It stores data in RAM instead of on disk, which makes reads and writes extremely fast — typically under 1 millisecond. It is not a permanent database. It is a temporary, high-speed layer that sits in front of slower operations (like calling OpenAI or querying MongoDB).

Think of it like this:
- MongoDB = the filing cabinet (permanent, slow to search)
- ChromaDB = the AI search index (permanent, takes time to query)
- OpenAI = the doctor who synthesizes the answer (costs money, takes 1-3 seconds)
- Redis = the sticky note on the desk (temporary, instant, free after written)

---

## Why Redis Was Used in This Project

The core problem: RAG queries are expensive.

Every time a doctor asks something like "What medications has this patient been on?", the system does this:

1. Searches ChromaDB (vector similarity search)
2. Searches MongoDB (BM25 keyword search)
3. Fuses both results (RRF algorithm)
4. Sends top chunks to a cross-encoder reranker
5. Calls OpenAI GPT-4o-mini to synthesize the answer

That entire flow takes 1-3 seconds and costs API tokens every single time.

The insight: **doctors ask the same questions repeatedly**.

Before an appointment, a doctor will open the patient profile and ask "summarize this patient's history." They may click refresh. Their colleague may open the same patient. The answer does not change — the patient's visit history is the same. Running the full pipeline 5 times for the same query is wasteful.

Redis solves this by remembering the answer for 1 hour.

---

## Where Redis is Used — All 3 Places

### 1. RAG Query Cache (`/rag/query`)

When a doctor submits a query, the system checks Redis first before doing anything else.

**The flow:**

```
Doctor asks: "Has this patient had any adverse reactions to NSAIDs?"
↓
Generate cache key: sha256("Has this patient...?" + "PT92D3B32E")
↓
Check Redis: does this key exist?
  YES → return the cached answer instantly (< 1ms, zero API cost)
  NO  → run full RAG pipeline (1-3 seconds, API call)
       → store result in Redis with 1 hour TTL
       → return result to doctor
```

**The cache key formula:**
```python
cache_key = sha256(query_text + patient_id)
```

This is deterministic — the same query for the same patient always produces the same key. Different patients produce different keys even for identical questions.

**Example of what gets stored in Redis:**

Key:
```
rag:a3f92bc1e847d2309f1a...  (sha256 hash)
```

Value (JSON string):
```json
{
  "answer": "Based on visit records, the patient was prescribed Ibuprofen in March 2024 and reported gastric irritation. No further NSAIDs were prescribed after that. The record from November 2024 notes an allergy flag for Ibuprofen.",
  "sources": [
    {"visit_id": "VS001", "visit_date": "2024-03-12", "diagnosis": "Back Pain", "doctor_name": "Dr. Sharma"},
    {"visit_id": "VS004", "visit_date": "2024-11-08", "diagnosis": "Follow-up", "doctor_name": "Dr. Sharma"}
  ],
  "cached": false,
  "retrieval_count": 8
}
```

TTL: 3600 seconds (1 hour) — after that Redis deletes it automatically.

When the cached result is returned, the `"cached"` field is set to `true` so the API response tells you it came from cache.

---

### 2. Pre-Visit Brief Cache (`/rag/previsit-brief/{patient_id}`)

Same mechanism, different cache key prefix.

```
cache_key = sha256("previsit:PT92D3B32E" + "PT92D3B32E")
```

A pre-visit brief is a structured summary (chronic conditions, medications, alerts, pending follow-ups) generated before the doctor sees the patient. This is expensive — it retrieves all relevant records and asks GPT to synthesize a structured report. Caching this for 1 hour means the doctor can open and close the patient profile multiple times without repeating the API call.

---

### 3. RAG Chat — NOT Cached

The `/rag/chat` endpoint (multi-turn conversation) is deliberately not cached.

Why: Every message in a chat changes the conversation history, which changes the full prompt sent to GPT. The cache key would be different every single turn anyway. Caching would provide zero benefit and just waste Redis memory.

---

## Cache Invalidation — The Simple Strategy

A common problem with caching: what if the data changes?

If a new visit is added for a patient, the cached RAG answer becomes stale. The doctor might get an answer that does not include yesterday's visit.

The decision made: **use TTL-based expiry, not event-based invalidation.**

Why:
- 1 hour TTL is acceptable for clinic workflow. Doctors don't add a visit and then immediately query the same patient's history.
- Event-based invalidation (deleting cache when a visit is saved) adds complexity — you'd need to track which cache keys belong to which patient and delete them on write.
- A doctor can force a fresh result by rephrasing the question slightly — the hash changes, cache miss occurs, fresh pipeline runs.

This is a pragmatic trade-off: **slight staleness is acceptable, simplicity is preferred.**

---

## Redis Configuration in This Project

From `config.py`:

| Setting | Value | Meaning |
|---|---|---|
| `REDIS_URL` | `redis://localhost:6379` | Where Redis is running |
| `REDIS_TTL_RAG_QUERY` | `3600` | RAG answers cached for 1 hour |
| `REDIS_TTL_SESSION` | `86400` | Session data cached for 24 hours |
| `REDIS_TTL_DRUG_INTERACTION` | `604800` | Drug interaction results cached for 7 days |

Drug interaction results are cached the longest (7 days) because drug interaction data almost never changes — it comes from the OpenFDA database which is updated infrequently.

---

## What Happens if Redis is Down?

Redis is treated as optional throughout the codebase. The `RAGService` accepts `redis_client=None`. Every Redis operation is wrapped in an `if self._redis:` check.

If Redis is unavailable:
- Every RAG query goes directly to the full pipeline
- No caching, no errors — the application keeps working
- Just slower and more expensive

This is called **graceful degradation** — a non-critical service failing does not break the whole system.

---

## Summary

| What | Where | Cache Key | TTL |
|---|---|---|---|
| RAG query answer | `rag_service.query()` | sha256(query + patient_id) | 1 hour |
| Pre-visit brief | `rag_service.get_previsit_brief()` | sha256("previsit:"+patient_id + patient_id) | 1 hour |
| Drug interactions | Drug checker tools | Drug name combination | 7 days |
| Chat responses | Not cached | — | — |

The single most important thing Redis does here: **prevents the same expensive OpenAI call from running multiple times for the same question**. One cache hit pays back the entire Redis setup cost.
