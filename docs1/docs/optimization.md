# ClinicCare V2 — LLM Scaling & Optimization Strategy

## The Core Problem: LLM Used as a Hammer for Everything

Every interaction — even trivial ones — currently flows through the full agent pipeline:

```
User message → Supervisor (LLM) → Agent (LLM) → Tools → LLM synthesis → Response
```

That is **2–3 LLM calls minimum** for things like "book appointment for tomorrow at 10am"
where the intent is completely unambiguous. The goal is to push as many calls as possible
to the left on this spectrum:

```
No LLM ──── Tiny classifier ──── Light model ──── Heavy model
 (rule)      (intent only)       (generation)    (reasoning)
```

---

## 1. Where LLM Calls Are Completely Unnecessary

### Supervisor routing — biggest waste

The supervisor is called on **every single message** to decide which of 4 agents to route to.
It is pure classification — 4 possible outputs. A regex/keyword matcher handles 85–90% of
cases deterministically:

```
"book", "appointment", "schedule", "slot"  → SchedulingAgent
"history", "diagnosis", "previous visit"   → RAGAgent
"remind", "email", "notify", "send"        → NotificationAgent
everything else                            → ReceptionistAgent
```

Only ambiguous messages (e.g. "what did the doctor say last time and can I book again?")
actually need LLM routing.

> **Already partially implemented:** `_keyword_route()` and `_RECEPTIONIST_PATTERNS` /
> `_SCHEDULING_PATTERNS` in `supervisor.py` handle common cases. The routing cache
> (see `optimization_v2.md`) extends this with TTL-based memory of LLM routing decisions.

### Form submissions — zero LLM needed

Any operation where the user has already provided all structured inputs through a form
has no reason for an LLM to be in that path:

- `__PATIENT_BOOK__:` fast-path → direct DB insert, no LLM
- `__PATIENT_REGISTER__:` fast-path → direct patient creation, no LLM
- Appointment cancellations → structured ID → direct DB delete
- Slot availability checks → pure DB query

---

## 2. Model Tiering — Right Model for the Right Job

| Task | Should Use | Reason |
|------|-----------|--------|
| Supervisor routing (unmatched) | `gpt-4o-mini` + cache | Pure classification |
| Patient identity extraction | Zero LLM (form) | User fills name/phone |
| Appointment booking | Zero LLM (form fast-path) | All data structured |
| Email standard reminder | Template (zero LLM) | 90% identical structure |
| Email custom/complex | `gpt-4o-mini` | Fine |
| RAG simple fact lookup | `gpt-4o-mini`, fewer chunks | Single record lookup |
| RAG trend/multi-condition | `gpt-4o-mini` full pipeline | Needs reasoning depth |
| Drug interaction check | `GPT-4o` or `claude-opus` | Safety-critical accuracy |
| Pre-visit brief (complex patient) | `GPT-4o` | Multi-condition, long history |

---

## 3. Caching — Largest Single Optimization

### Existing cache
- RAG query results in Redis with 1hr TTL (`sha256(query + patient_id)` key)

### Recommended additions

**Pre-compute pre-visit briefs (nightly batch)**
Run a Celery beat task at 11pm that generates briefs for all next-day appointments.
Eliminates ~780 on-demand LLM calls/month, replaced by off-peak batch at same cost.

**Supervisor routing cache**
Cache `hash(normalised_message + staff_role)` → `{agent, intent, confidence}` with 10-minute TTL.
In a 30-message receptionist session, 26+ messages can be served from cache after
the first occurrence of each pattern type.

---

## 4. The ReAct Loop Problem in RAGAgent

The RAG agent uses a ReAct loop with up to 5 tool calls. In practice, most clinical
queries follow the same pattern:

```
Think → retrieve_patient_history → Think → synthesize → respond
```

A query complexity classifier (see `optimization_v2.md`) detects simple vs complex queries
before the loop starts, skipping unnecessary reasoning cycles.

---

## 5. Notification Agent — Template vs Generation

Appointment reminders are structurally identical 80% of the time. LLM generation is only
needed for:
- Custom doctor notes (prep instructions, fasting, bring specific documents)
- Staff context longer than ~80 characters (implies bespoke content)
- Non-standard email types

For everything else, a Jinja-style template with variable substitution costs $0 and
runs in microseconds.

---

## 6. Conversation State Compression

LangGraph checkpointer saves full message history. A 30-turn receptionist session
sends all 30 messages on every new turn. By turn 25, each new message costs 5–8×
what it cost at turn 3.

Rolling summary compression fires every 8–10 turns, replacing the oldest messages
with a compact bullet-point summary. The last 3–4 turns stay verbatim for coherence.

---

## 7. Where NOT to Optimize

Some cases genuinely need intelligence — cutting corners creates patient safety risk:

- **Drug interaction warnings** — never use a light model
- **Complex multi-condition clinical summaries** — real reasoning required
- **Unusual/ambiguous clinical queries** — needs medical knowledge, not just retrieval
- **Any agentic decision that modifies data** — high-confidence routing before executing

---

## 8. Cost Impact Summary

For a small clinic (30 patients/day, 26 working days/month):

| Baseline (no optimization) | ~$3.15/month AI API cost |
|---------------------------|--------------------------|
| + Templates                | −$0.25 (notification cost) |
| + Routing cache            | −$0.50 (supervisor cost) |
| + Complexity classifier    | −$0.45 (RAG loop cost) |
| + History compression      | −$0.40 (long thread cost) |
| **Optimised total**        | **~$1.55/month** |

**~50% reduction** in AI API cost with no degradation in quality for standard operations.
Complex clinical queries remain on the full pipeline.

---

## Scaling Estimates

| Clinic Size | Patients/day | Baseline | Optimised |
|-------------|-------------|---------|-----------|
| Small       | 15–30       | $2–4    | $1–2      |
| Medium      | 50–80       | $6–12   | $3–6      |
| Large       | 100–150     | $15–25  | $7–12     |
| Hospital    | 300+        | $50–90  | $25–45    |
