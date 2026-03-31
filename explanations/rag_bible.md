# RAG Bible — ClinicCare V2
## The Complete Guide to How the AI Clinical Query System Works

---

## What is RAG and Why Does This Project Use It?

RAG stands for Retrieval-Augmented Generation. It is a technique where instead of asking an AI to answer from memory (which can hallucinate), you first *retrieve* relevant documents from your own database, then *give those documents to the AI* as context, and then the AI *generates* an answer based only on what it was given.

**The problem without RAG:**

A doctor asks: *"What medications has Arjun Mehta been on?"*

If you ask GPT directly: it doesn't know Arjun Mehta. It has never seen his records. It will either say "I don't know" or, worse, hallucinate a plausible-sounding but completely wrong answer.

**The solution with RAG:**

1. Search through Arjun Mehta's actual visit records stored in your database
2. Find the most relevant ones (the ones that mention medications)
3. Give those records to GPT as reading material
4. Ask GPT: "Based only on these records, what medications has this patient been on?"
5. GPT reads the actual records and gives an accurate, cited answer

RAG turns a general-purpose AI into a domain expert on your specific data.

---

## The Two Pipelines

There are two completely separate pipelines in this project. They run at different times, triggered by different people.

```
PIPELINE 1: INGESTION (Admin runs this)
  "Take visit records and make them searchable by AI"

PIPELINE 2: RETRIEVAL + SYNTHESIS (Doctor runs this in real-time)
  "Search the indexed records and answer my clinical question"
```

Pipeline 1 must happen first. Without it, there is nothing to search. Pipeline 2 is what the doctor actually experiences.

---

## PIPELINE 1 — INGESTION (The Setup)

### Who Triggers It
The admin clicks "Run Pipeline" in the admin panel. It can also be scheduled to run nightly via Celery.

### What It Does, Step by Step

```
MongoDB visits (embedding_status = "pending")
         ↓
    VisitChunker
    (convert visit to text + metadata)
         ↓
    OpenAIEmbedder
    (convert text to a vector of 1536 numbers)
         ↓
    ChromaDB upsert
    (store the vector permanently)
         ↓
    MongoDB update
    (mark visit as embedding_status = "embedded")
```

Every new visit starts with `embedding_status = "pending"`. The pipeline picks up all pending visits, processes them, and marks them done.

---

### Step 1A — Chunking: Converting a Visit to Text

**What it is:**
A "chunk" is a piece of text that will be converted to a vector. The `VisitChunker` converts one structured `VisitDocument` (a Python object with fields like `diagnosis`, `medications`, `symptoms`) into one plain text string.

**Why convert to prose instead of keeping JSON?**

Embedding models are trained on natural language text — books, articles, clinical notes. They understand prose deeply. JSON is not natural language.

```
BAD (JSON):
{"diagnosis": "URTI", "medications": [{"name": "Azithromycin", "dose": "500mg"}]}

GOOD (prose):
Diagnosis: Upper Respiratory Tract Infection
Medications Prescribed:
  - Azithromycin 500mg once daily for 5 days
```

The prose version embeds far better. When a doctor asks "what antibiotic was prescribed for the chest infection?" — the prose chunk matches semantically; the JSON chunk might not.

**What the chunker produces (example output):**

```
Patient: Arjun Mehta
Doctor: Dr. Anika Sharma
Visit Date: 2024-11-08
Visit Type: follow_up

Chief Complaint: Persistent cough and fever for 3 days
Symptoms: Cough, fever 38.5°C, mild sore throat
Diagnosis: Upper Respiratory Tract Infection (URTI)

Medications Prescribed:
  - Azithromycin 500mg once daily for 5 days
  - Paracetamol 500mg as needed for fever

New Allergies Discovered: Penicillin
Follow-up Required: 2024-11-15
Follow-up Reason: Review if symptoms resolved

Clinical Notes: Patient reports allergy to Penicillin discovered last month...
```

**Why one visit = one chunk (not splitting into smaller pieces)?**

The alternative (sliding window chunking) cuts text into overlapping pieces of e.g. 200 words each. Common in general-purpose RAG.

In clinical RAG, splitting is wrong because:
- "Patient has fever" + "Diagnosed with malaria" belong together. Split, they lose meaning.
- A visit is already a natural semantic unit — beginning, middle, end of one clinical encounter.
- Visits are not long enough to need splitting (typically 200–500 words, well within the 8191-token embedding limit).

If notes are unusually long (over 1500 characters), only the notes are truncated. Diagnosis, medications, and symptoms are always fully preserved — they are the clinically critical fields.

**The metadata stored alongside each chunk:**

```python
metadata = {
    "patient_id": "PT92D3B32E",
    "patient_name": "Arjun Mehta",
    "doctor_id": "doc_001",
    "doctor_name": "Dr. Anika Sharma",
    "visit_date": "2024-11-08",        # ISO string for range filtering
    "visit_type": "follow_up",
    "diagnosis": "URTI",
    "medication_names": ["Azithromycin", "Paracetamol"],  # for exact drug filter
    "followup_required": True,
    "has_allergies": True,
    "visit_id": "VS4A2F1B3C",
}
```

Metadata is what lets you filter. ChromaDB can filter by `patient_id`, `medication_names`, `visit_date` etc. Without metadata, you'd retrieve visits for all patients when a doctor asks about one specific patient.

**The chunk ID (deterministic):**

Every chunk gets an ID: `visit_chunk_VS4A2F1B3C`

It is derived from the visit ID, not random. This is intentional. If a doctor edits a visit note and the admin re-runs the pipeline, the same chunk ID is used — ChromaDB upserts (updates) the existing vector instead of creating a duplicate. Random IDs would cause duplicate entries that degrade retrieval quality.

---

### Step 1B — Embedding: Converting Text to a Vector

**What is a vector (embedding)?**

A vector is a list of 1536 numbers. For example:
```
[0.023, -0.145, 0.891, 0.002, ..., -0.334]  ← 1536 numbers total
```

This list is a mathematical representation of the *meaning* of the text. Two texts with similar meanings will have vectors that are close to each other in 1536-dimensional space.

**Why 1536 dimensions?**
OpenAI's `text-embedding-3-small` model produces 1536-dimensional vectors. This is the specific model used here. Higher dimensions = more nuance captured, but also more storage. 1536 is the sweet spot for quality vs cost with this model.

**Semantic similarity example:**
```
"Patient has high blood pressure"     → vector A
"Hypertensive patient on medication"  → vector B
"Invoice for dental treatment"        → vector C

Distance(A, B) = very small  ← similar meaning
Distance(A, C) = very large  ← different meaning
```

This is how AI search finds relevant documents without needing exact keyword matches.

**Batching:**
All visits in one pipeline run are embedded in one API call to OpenAI (batch call). This is much cheaper and faster than one API call per visit.

---

### Step 1C — Storing in ChromaDB

ChromaDB stores three things per entry:
1. The chunk ID (e.g., `visit_chunk_VS4A2F1B3C`)
2. The vector (1536 numbers)
3. The metadata (patient_id, visit_date, etc.)
4. The original text (for the reranker to read later)

ChromaDB is optimized for vector similarity search — finding which stored vectors are closest to a query vector. This is its entire purpose.

**Why ChromaDB instead of storing vectors in MongoDB?**

MongoDB can store arrays of numbers, but it was not built for searching through millions of vectors efficiently. ChromaDB uses specialized algorithms (HNSW index) designed specifically for nearest-neighbor search in high-dimensional space. Searching 100,000 vectors in ChromaDB takes milliseconds; doing the same in MongoDB would take seconds.

---

### Step 1D — Marking as Embedded in MongoDB

After ChromaDB upsert succeeds, MongoDB marks the visit:
```python
{
    "embedding_status": "embedded",
    "embedded_at": "2026-03-31T19:00:00Z",
    "chroma_chunk_id": "visit_chunk_VS4A2F1B3C"
}
```

**Transaction safety:**
ChromaDB upsert happens first, MongoDB update second. If the server crashes between them, the visit stays "pending" and gets re-processed next run. ChromaDB upsert is idempotent — same chunk ID being written twice just overwrites. No data is lost or duplicated.

---

## PIPELINE 2 — RETRIEVAL + SYNTHESIS (Real-time Doctor Query)

This runs every time a doctor asks a clinical question. It must complete in under 3 seconds.

### Full Pipeline Diagram

```
Doctor types: "Has this patient had any reactions to NSAIDs?"
                          ↓
               [1] Redis Cache Check
               (return instantly if seen before)
                          ↓ (cache miss)
               [2] Complexity Classifier
               (simple or complex query? — microseconds)
                          ↓
               [3] Hybrid Retrieval (runs in parallel)
               ┌──────────────────┬──────────────────────┐
               │ Vector Search    │ BM25 Keyword Search   │
               │ (ChromaDB)       │ (MongoDB $text)       │
               │ ~200ms           │ ~30ms                 │
               └──────────────────┴──────────────────────┘
                          ↓
               [4] RRF Fusion
               (merge both result sets into one ranked list)
                          ↓
               [5] Reranker  [complex queries only]
               (Cohere API — picks best 4 from top 10)
                          ↓
               [6] GPT-4o-mini Synthesis
               (reads top 4 visit records, writes clinical answer)
                          ↓
               [7] Store in Redis (1 hour TTL)
                          ↓
               Doctor receives: answer + source citations
```

---

### Step 2-1 — Redis Cache Check

Before doing anything expensive, the system checks if this exact question for this patient was asked recently.

**Cache key formula:**
```python
cache_key = sha256("Has this patient had any reactions to NSAIDs?" + "PT92D3B32E")
# Result: "rag:a3f92bc1e847d2309f1a..."
```

Same question + same patient → same key → instant cache hit.

**What is stored in Redis:**
```json
{
  "answer": "Based on visit records from March 2024, the patient...",
  "sources": [{"visit_id": "VS001", "visit_date": "2024-03-12", "diagnosis": "Back Pain"}],
  "cached": false,
  "retrieval_count": 8
}
```

When served from cache, `"cached"` is set to `true` in the response so the frontend knows it was a cache hit.

**TTL = 1 hour.** After 1 hour, the entry expires and the next request runs the full pipeline again. This handles the staleness problem — if a new visit is added, the next query after expiry will include it.

**Cache hit = under 5ms. Cache miss = 1.5–3 seconds.**

Why not cache forever? If a doctor adds a visit today, the cached answer from this morning would be missing today's data. 1 hour is the balance — stale answers are acceptable for clinic workflow (you don't add a visit and immediately re-query the same patient in the same hour).

---

### Step 2-2 — Complexity Classifier

Before any AI work, the system decides: is this a simple question or a complex question? This is done with pure regex — no LLM call, takes microseconds.

**Simple queries** — single fact, most recent value, current status:
```
"What was the last prescribed medication?"     → simple
"Any allergies on file?"                       → simple
"How many visits has this patient had?"        → simple
"What was the last BP reading?"               → simple
```

**Complex queries** — trends, time ranges, multi-condition, causal:
```
"How has the patient's blood pressure changed over 6 months?"  → complex
"Compare diabetes control before and after insulin increase"   → complex
"Summarize the patient's complete history"                     → complex
"What patterns do you see in recurring symptoms?"              → complex
```

**Why does this matter?**

| | Simple path | Complex path |
|---|---|---|
| Retrieval candidates | Top 4 | Top 10 |
| Reranker | Skip | Run (Cohere API call) |
| GPT max tokens | 300 | 600 |
| Average cost | ~1,800 tokens | ~5,500 tokens |
| Speed | Faster | Slower |

A doctor asking "what's the last medication?" doesn't need 10 candidates reranked with a neural model and a 600-token answer. Giving them that wastes time and money. Routing simple queries to a lighter path makes the system both faster and cheaper without sacrificing quality.

**Complex patterns always win.** If a query matches both simple and complex patterns, it goes complex. Conservative by design.

---

### Step 2-3 — Hybrid Retrieval

This is the most important part of the pipeline. It runs two completely different search methods simultaneously and combines them.

#### Why Hybrid? What Each Type Finds

**Vector search alone is not enough:**
Vector search works on semantic similarity — meaning. It finds documents that mean the same thing even with different words.

But it fails at:
- Exact drug names: *"Azithromycin"* in vector space is close to *"Amoxicillin"* (both are antibiotics, similar embeddings). A search for Azithromycin might return Amoxicillin results.
- Exact IDs or codes: *"J18.9"* (ICD code) has no semantic signal — pure string match needed.
- Rare terms that don't appear often in training data.

**BM25 keyword search alone is not enough:**
BM25 (keyword) works on term frequency — exact word matches. It finds documents containing the exact words in the query.

But it fails at:
- Synonyms: *"high blood pressure"* does not match a document that says *"hypertensive crisis"*
- Paraphrasing: *"patient is on diabetes medication"* does not match *"prescribed Metformin for Type 2 DM"*
- Conceptual queries: *"heart-related visits"* does not match documents that say *"tachycardia"* or *"angina"*

**Hybrid = best of both:**

| | Vector Search | BM25 Keyword |
|---|---|---|
| Finds synonyms | ✅ Yes | ❌ No |
| Finds exact drug names | ❌ Approximate | ✅ Exact |
| Finds conceptual matches | ✅ Yes | ❌ No |
| Finds exact ICD codes | ❌ No | ✅ Yes |
| Speed | ~200ms | ~30ms |
| Needs embedding model | ✅ Yes | ❌ No |

Running both and combining gives the recall of semantic search plus the precision of keyword search.

---

#### Vector Search (ChromaDB)

The doctor's question is first embedded using the same OpenAI model used during ingestion:

```
"Has this patient had reactions to NSAIDs?"
→ [0.021, -0.134, 0.876, ...]  ← query vector (1536 numbers)
```

This query vector is sent to ChromaDB. ChromaDB computes the cosine distance between this vector and every stored visit vector (filtered by `patient_id`), and returns the top 20 most similar ones.

**Cosine distance** = measures the angle between two vectors. Vectors pointing in the same direction (similar meaning) have distance near 0. Vectors pointing in opposite directions have distance near 1.

The filter happens here:
```python
chroma_where = {"patient_id": {"$eq": "PT92D3B32E"}}
```

Without this filter, every patient's visits would be searched. With it, only this patient's visits are candidates. This is both a privacy control and a quality improvement.

**ChromaDB runs synchronously** (its Python client is not async). To avoid blocking FastAPI's event loop during the 200ms ChromaDB call, it runs in a thread pool executor.

---

#### BM25 Keyword Search (MongoDB)

Simultaneously with the vector search, a MongoDB `$text` search runs:

```python
{
  "$match": {
    "$text": {"$search": "NSAIDs reactions"},
    "patient_id": "PT92D3B32E"
  }
}
```

MongoDB's text index (built on `diagnosis`, `symptoms`, `medication_names`, `chief_complaint`, `notes`) scores each document by term frequency. Documents with the word "NSAID" or "reaction" appearing more times and in more important fields score higher.

**Text index weights:**
```python
weights = {
    "diagnosis": 3,        # most authoritative
    "medication_names": 2, # exact drug names matter
    "chief_complaint": 2,  # structured field
    "symptoms": 1,         # descriptive prose
    "notes": 1             # supplementary
}
```

A match in `diagnosis` is worth 3x a match in `symptoms` because a diagnosis is a precise clinical term, not a patient's vague description.

**Score normalization:** MongoDB's raw text scores vary by query and collection size, making them incomparable to ChromaDB's cosine scores. Normalization converts them to a `[0, 1]` scale so they can participate meaningfully in RRF fusion.

**Both searches run concurrently** via `asyncio.gather`. Total wait time is the maximum of the two, not their sum. Since ChromaDB is slower (~200ms), the ~30ms BM25 search finishes while ChromaDB is still running — essentially free in terms of latency.

---

### Step 2-4 — RRF Fusion

After hybrid retrieval, we have two separate lists of 20 results each. They need to be merged into one ranked list of 10.

**The problem with naive merging:**

ChromaDB returns cosine similarity scores (e.g., 0.82, 0.79, 0.71...).
MongoDB returns text scores (e.g., 14.3, 9.1, 6.7...).

These are completely different scales. You cannot average them. If you did, MongoDB's larger raw numbers would dominate.

**RRF (Reciprocal Rank Fusion) solution: ignore the scores, only use rank positions.**

Formula: `RRF_score(document) = Σ 1 / (60 + rank)`

Where `k=60` is a constant that reduces sensitivity to the top-1 position.

**Concrete example from the codebase:**

```
Vector search results:   [A rank-1, B rank-2, C rank-3]
BM25 search results:     [B rank-1, C rank-2, D rank-3]

RRF scores:
  Document A: 1/(60+1)            = 0.0164  (only in vector)
  Document B: 1/(60+2) + 1/(60+1) = 0.0325  (in BOTH lists → wins)
  Document C: 1/(60+3) + 1/(60+2) = 0.0320  (in BOTH lists)
  Document D: 1/(60+3)            = 0.0159  (only in BM25)

Final order: B > C > A > D
```

**The key insight:** Document B appeared in both the vector results AND the BM25 results. Both search methods agreed it's relevant. RRF rewards this agreement heavily. A document that only one method found gets a lower score.

This "agreement between methods = stronger signal" is exactly what you want. If both semantic similarity AND keyword matching point to the same visit, that visit is very likely what the doctor needs.

---

### Step 2-5 — Reranker (Complex Queries Only)

After RRF fusion, we have 10 candidates. For complex queries, these go to the reranker. For simple queries, the top 4 are taken directly (cheaper, faster).

**Why a reranker after hybrid retrieval?**

Retrieval (vector + BM25) is fast but approximate. It finds candidates that are *probably* relevant. But it doesn't deeply understand the specific relationship between the query and each candidate.

A reranker reads the query and each candidate *together* and produces a fine-grained score: "Given this specific question, how relevant is this specific visit record?"

**Analogy:** Retrieval is like a librarian who quickly scans the shelves and picks 10 books that might be relevant. The reranker is a doctor who reads all 10 books and picks the 4 most useful for answering your exact question.

**This project uses Cohere Rerank API (`rerank-english-v3.0`):**

Why Cohere instead of a local cross-encoder model?
- No local model download (sentence-transformers is 1–2 GB)
- No GPU/RAM overhead — runs entirely on Cohere's servers
- Zero impact on server memory (important for Render free tier)
- ~200ms API latency per rerank call
- Quality: specifically trained for reranking, best-in-class

**What happens:**
Cohere receives:
```
Query: "Has this patient had any reactions to NSAIDs?"
Document 1: "Patient: Arjun Mehta... Diagnosis: Back Pain... Medications: Ibuprofen..."
Document 2: "Patient: Arjun Mehta... Chief Complaint: Gastric pain after Ibuprofen..."
Document 3: "Patient: Arjun Mehta... Diagnosis: URTI... Medications: Azithromycin..."
...10 documents total
```

Cohere returns relevance scores:
```
Document 2: 0.94  ← "gastric pain after Ibuprofen" = NSAID reaction → top
Document 1: 0.72  ← "Ibuprofen prescribed" → relevant but less specific
Document 3: 0.08  ← URTI with antibiotic → not relevant
...
```

Top 4 by reranker score are passed to the LLM.

**Fallback:** If `COHERE_API_KEY` is not set, the reranker returns the top 4 from RRF order. Quality is slightly lower but the pipeline keeps working.

---

### Step 2-6 — GPT Synthesis

The final step. The top 4 visit records (in structured prose format) are given to GPT-4o-mini along with the doctor's question.

**Context construction:**
```
--- RECORD 1 (Visit on 2024-03-12) ---
Patient: Arjun Mehta
Diagnosis: Back Pain
Medications Prescribed:
  - Ibuprofen 400mg as needed

--- RECORD 2 (Visit on 2024-05-18) ---
Patient: Arjun Mehta
Chief Complaint: Stomach pain after taking prescribed Ibuprofen
New Allergies Discovered: Ibuprofen (NSAID)
...

--- RECORD 3 ...
--- RECORD 4 ...

Doctor's Query: Has this patient had any reactions to NSAIDs?
```

**System prompt instructs GPT to:**
1. Only use information from the provided records — never add external clinical knowledge
2. Cite specific dates and record numbers
3. Flag patterns (recurring symptoms, escalating conditions)
4. If records don't contain enough information, say so clearly — do NOT guess
5. Use clinical terminology appropriate for a doctor audience

**Why temperature=0.1 and top_p=0.3?**

`temperature` controls randomness. At temperature=1.0, the model is creative and varied. At temperature=0.0, it always picks the most likely next word — completely deterministic. Clinical answers must be consistent and accurate. Creativity is dangerous here. 0.1 means almost no randomness.

`top_p=0.3` means the model only considers the top 30% most probable next tokens. This narrows the probability space, further reducing the chance of unexpected or fabricated content.

**Token limits:**
- Simple queries: 300 tokens (~225 words) — enough for a brief factual answer
- Complex queries: 600 tokens (~450 words) — enough for a detailed clinical summary

**The response includes sources:**
```json
{
  "answer": "Yes, this patient had an adverse reaction to Ibuprofen (an NSAID) noted in the visit of 18 May 2024. The patient reported gastric pain after taking prescribed Ibuprofen for back pain. The visit record notes 'Ibuprofen (NSAID)' as a newly discovered allergy...",
  "sources": [
    {"visit_id": "VS002", "visit_date": "2024-05-18", "diagnosis": "NSAID intolerance", "rerank_score": 0.94},
    {"visit_id": "VS001", "visit_date": "2024-03-12", "diagnosis": "Back Pain", "rerank_score": 0.72}
  ],
  "cached": false,
  "retrieval_count": 10
}
```

The doctor can see exactly which visit records informed the answer.

---

### Step 2-7 — Redis Cache Store

After synthesis, the result is stored in Redis with a 1-hour TTL. The next time the same question is asked for the same patient, it returns in under 5ms.

---

## The Pre-Visit Brief

This is a special case of the retrieval pipeline — triggered when a doctor opens a patient profile before an appointment.

Instead of a free-form question, a fixed structured prompt is used:

```
"Based on the patient's visit history below, provide a pre-visit brief covering:
1. Chronic conditions and ongoing issues
2. Current medications (most recently prescribed)
3. Recurring symptoms or patterns
4. Pending follow-ups (if any)
5. Key alerts (allergies, adverse reactions, escalating symptoms)

Be brief. The doctor has 5 minutes before the appointment."
```

This always runs the full pipeline (reranker included) because it needs a comprehensive multi-record synthesis. The cache key includes the prefix `"previsit:"` so it has its own cache entry separate from ad-hoc queries.

---

## The RAG Chat (Multi-Turn)

The `/rag/chat` endpoint allows multi-turn conversation with memory:

```
Doctor: "How many visits has this patient had?"
AI:     "This patient has had 5 visits, the most recent on November 2024."

Doctor: "What was prescribed in the latest one?"  ← references previous answer
AI:     "In the November 2024 visit, Amlodipine 5mg was prescribed..."
```

The full conversation history is passed to the LLM on every turn. GPT sees both the visit records (retrieved fresh each time) and the prior conversation turns, so follow-up questions resolve correctly.

**Why no caching for chat?**
Every message changes the conversation history. The effective "prompt" is different every single turn. Caching would be useless (cache miss every time) and would waste Redis memory.

History is capped at 20 messages (10 turns) to control context length and cost.

---

## The RAG Agent (LangGraph ReAct Loop)

The RAG functionality also exists inside the LangGraph agent system, used when the receptionist or doctor chats through the agent interface.

**ReAct pattern (Reason and Act):**

```
Doctor says: "Tell me about Priya Patel's allergy history"
                    ↓
think_and_act: LLM reasons:
  "patient_id is unknown, user mentioned 'Priya Patel', I need to look her up first"
  → Tool call: lookup_patient_by_name("Priya Patel")
                    ↓
run_tool: executes lookup → returns patient_id = "PT55A1B2C3"
                    ↓
think_and_act: LLM reasons:
  "I now have the patient_id, I can query her history"
  → Tool call: rag_query("allergy history", patient_id="PT55A1B2C3")
                    ↓
run_tool: executes full RAG pipeline → returns answer
                    ↓
think_and_act: LLM reasons:
  "I have the answer, I don't need more tools"
  → No tool call → format_answer node → return to doctor
```

Maximum 5 tool calls per session. If the loop guard triggers, the agent formats whatever it has so far.

**Tools available to the RAG agent:**
1. `lookup_patient_by_name` — finds patient_id from a name
2. `rag_query` — runs the full retrieval + synthesis pipeline
3. `previsit_brief` — generates structured pre-visit summary

---

## Active States at Each Pipeline Stage

| Stage | What is Active |
|---|---|
| Pipeline 1 triggered | Admin session, MongoDB (pending visit query), OpenAI (embedding API) |
| Chunking | VisitChunker in memory — no external calls |
| Embedding | OpenAI text-embedding-3-small — one batched API call |
| ChromaDB upsert | ChromaDB Cloud — persistent write |
| MongoDB update | Motor async MongoDB write |
| Pipeline 2 triggered | Doctor session, Redis (cache check) |
| Complexity classification | Pure Python regex — no external calls |
| Vector search | OpenAI (query embedding) + ChromaDB (similarity search) |
| BM25 search | MongoDB $text search |
| RRF fusion | Pure Python math — no external calls |
| Reranker (complex) | Cohere Rerank API |
| GPT synthesis | OpenAI GPT-4o-mini chat completion |
| Cache store | Redis setex (write with TTL) |

---

## Comparison with Alternative Approaches

### Chunking Comparison

| Strategy | This Project | Sliding Window | Sentence Splitter |
|---|---|---|---|
| Chunk unit | One visit = one chunk | Overlapping word windows | Sentence boundaries |
| Preserves clinical context | ✅ Fully | ❌ Splits related fields | ⚠️ Partial |
| Works for structured data | ✅ Purpose-built | ❌ Generic | ❌ Generic |
| Duplicate content | ❌ None | ✅ Overlaps intentional | ❌ None |
| Best for | Structured medical records | Long prose documents | Article summarization |

### Retrieval Comparison

| Strategy | This Project | Vector Only | BM25 Only | Elasticsearch |
|---|---|---|---|---|
| Semantic understanding | ✅ Yes (ChromaDB) | ✅ Yes | ❌ No | ⚠️ Partial |
| Exact keyword match | ✅ Yes (MongoDB) | ❌ No | ✅ Yes | ✅ Yes |
| Drug name precision | ✅ High | ❌ Low | ✅ High | ✅ High |
| Infrastructure | MongoDB + ChromaDB | ChromaDB only | MongoDB only | Separate service |
| Operational complexity | Medium | Low | Low | High |

### Reranker Comparison

| Strategy | This Project | No Reranker | Local Cross-Encoder |
|---|---|---|---|
| Quality | ✅ High (Cohere) | ⚠️ RRF order only | ✅ High |
| Server RAM | ✅ Zero (API) | ✅ Zero | ❌ 1–2 GB model |
| Latency | ~200ms | 0ms | ~100ms (CPU) |
| Cost | $0.001/call | Free | Free (local) |
| Render-compatible | ✅ Yes | ✅ Yes | ❌ RAM limit |
| Fallback on failure | ✅ RRF order | — | ❌ Hard failure |

---

## Summary: The Full RAG Chain in One View

```
INGESTION (once, admin-triggered):
  Visit saved → status="pending"
  Admin runs pipeline:
    VisitChunker → prose text + metadata
    OpenAIEmbedder → 1536-dim vector
    ChromaDB → store vector + metadata + text
    MongoDB → status="embedded"

RETRIEVAL (every doctor query, real-time):
  Doctor asks question
    → Redis: cache hit? return in 5ms
    → Complexity: simple or complex?
    → Hybrid (concurrent):
        ChromaDB vector search (semantic)
        MongoDB BM25 search (keyword)
    → RRF: merge by rank, reward agreement
    → Reranker (complex): Cohere picks best 4
    → GPT-4o-mini: synthesize from records
    → Redis: store answer for 1 hour
    → Doctor gets: answer + source citations
```
