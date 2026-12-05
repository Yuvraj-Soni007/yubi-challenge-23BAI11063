Submission Header: Problem 4 - AI Voice Agent Safety & Invariant Verification
Candidate Name: Yuvraj
Institution & Roll Identifier: VIT Bhopal University | 23BAI11063
GitHub Repository Link: https://github.com/Yuvraj-Soni007/yubi-challenge-23BAI11063-v2
Target Commit Hash: d7e60e18de215c43a21c7d208cab0fa7472d1b31

### 1. Problem Definition
Voice agents handle high-volume (100k+ daily) financial calls where unauthorized Personally Identifiable Information (PII) sharing, missing recording disclosures, unauthorized financial promises, and abusive language pose severe regulatory and compliance risks. Relying on heavy LLM-as-a-judge pipelines at this scale introduces prohibitive latency, cost, and non-determinism. The objective is a deterministic, high-throughput validation system that continuously audits call transcripts against strict safety invariants with zero critical false negatives.

### 2. Solution Approach with Usecase
As an automated post-call and batch compliance pipeline, the service operates in four stages:
1. **Ingestion:** Structured `CallTranscript` payloads with speaker-attributed turns and timestamps enter the audit engine.
2. **Tiered Screening:** Each transcript undergoes deterministic regex guardrails (Tier 1), conversational state checks (Tier 2), and a local ML risk scorer (Tier 3).
3. **Deduplication & Reporting:** Identical `(call_id, payload)` duplicates are idempotently skipped, while conflicting payloads for an existing `call_id` are rejected.
4. **Actionable Output:** The engine produces per-call `AuditReport` verdicts (`passed`, violation findings, latency) plus batch throughput and latency percentiles.

**Key Trade-Off:** Combining compiled deterministic rules for hard compliance boundaries with a lightweight TF-IDF + Logistic Regression risk classifier sacrifices deep contextual nuance on rare phrasings in exchange for sub-4ms p99 latency and 100% deterministic recall on critical PII and disclosure rules.

### 3. User Interface Design
Engineered as a headless, CLI-first batch verification service and containerized microservice (`python -m src.main`), it emits structured tabular telemetry to `stdout` for CI/CD and observability pipelines.

### 4. System Architecture & Technical Approach
- **Schema Validation (`src/models.py`):** Pydantic v2 models (`Turn`, `CallTranscript`, `InvariantFinding`, `AuditReport`) enforce strict runtime types (`extra="forbid"`).
- **Tier-1 Deterministic Guardrails (`src/invariants.py`):** Pre-compiled regular expressions with boundary and delimiter normalization detect Indian PAN, Aadhaar, 16-digit payment cards, spaced OTP/CVV disclosures, agent profanity, and unauthorized financial promises.
- **Tier-2 Conversational State Machine (`src/invariants.py`):** Verifies turn ordering so recording disclosure occurs within the first two agent turns.
- **Tier-3 Semantic Classifier (`src/classifier.py`):** A self-contained `scikit-learn` TF-IDF (`ngram_range=(1, 2)`) + Logistic Regression model trained deterministically at startup on curated safety/coercion samples—requiring no external weights or GPU.
- **Parallel Execution (`src/engine.py`):** `ProcessPoolExecutor` bypasses Python's GIL across CPU-bound regex and vectorization batches while preserving input ordering.

### 5. Invariants, Concurrency & Edge Conditions
- **INV-01 (Zero Critical PII Leakage):** 100% recall on PAN, Aadhaar, card numbers, and spaced OTP/CVV patterns across turns.
- **INV-02 (Mandatory Disclosure Boundary):** Flags calls lacking recording disclosure within the first two agent turns.
- **INV-03 (Idempotency & Conflict Safety):** Re-auditing identical `(call_id, payload)` pairs prevents double-counting; conflicting payloads for an existing `call_id` raise `ValueError`.
- **Adversarial Suite (`tests/`):** Covers empty calls, blank turns, obfuscated spaced digits (`4 8 2 6`), Unicode/emoji/bidi fuzzing, and 100,000-call streaming validation.

### 6. Empirical Benchmarks & Performance Metrics
Executed on Python 3.13.1 (Windows local runtime, multi-process pool) over 100,000 deterministic synthetic transcripts (85% normal, 15% adversarial):
- **Total Calls Audited:** 100,000 (0 duplicates skipped)
- **Total Wall-Clock Time:** 24.81 s | **Throughput:** 4,030.72 calls/sec
- **Latency Distribution:** p50 = `1.335 ms` | p95 = `2.325 ms` | p99 = `3.896 ms`
- **Violations Detected:** `classifier.elevated_risk` (6,428), `disclosure.recording_missing` (4,286), `financial.unauthorized_promise` (2,142), `language.profanity` (2,143), `pii.otp` (2,143).
- **Test Verification:** 15/15 automated unit, invariant, and stress tests passing (100% critical breach recall).

### 7. Trade-Off Analysis & Scalability Limits
- **Trade-Off:** Deterministic startup training of the TF-IDF classifier adds minor initialization overhead in exchange for offline reproducibility and zero external model dependencies.
- **10x Scale Bottleneck (1M+ calls/day):** At 10x volume, single-node `ProcessPoolExecutor` IPC pickling and the in-memory `call_id` SHA-256 deduplication dictionary become CPU and memory bottlenecks.
- **Remediation Architecture:** Partition incoming call streams via Kafka/RabbitMQ across stateless worker replicas and externalize `call_id` idempotency state to a distributed Redis cluster with TTL expiration.

### 8. AI Assistance Audit Log
- **Tools Used:** VS Code with GitHub Copilot (scaffolding and unit test generation).
- **Diagnosed Bug & Fix:** Copilot initially generated the `tests/` suite without root package resolution (`pythonpath`), causing `pytest` collection to fail with `ModuleNotFoundError: No module named 'src'` when invoked directly rather than via `python -m pytest`. I diagnosed the `sys.path` mismatch and added `pytest.ini` (`pythonpath = .`) at the repository root, ensuring deterministic test discovery locally and inside Docker.
