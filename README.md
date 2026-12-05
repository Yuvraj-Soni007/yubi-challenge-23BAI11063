# AI Voice Agent Safety Audit

**Problem 4:** AI Voice Agent Safety & Invariant Verification  
**Candidate:** Yuvraj (`23BAI11063`)

A deterministic, local audit pipeline for synthetic voice-agent transcripts. It combines compiled PII and policy invariants, a startup-trained TF-IDF/logistic-regression risk scorer, and ordered multiprocessing batches.

## Repository Structure

```text
yubi-challenge-23BAI11063-v2/
├── README.md           # Architectural execution flow and run commands
├── SUBMISSION.md       # Technical engineering write-up (800-word limit)
├── Dockerfile          # Production container definition
├── Makefile            # Single-command local and Docker execution targets
├── pytest.ini          # Pytest pythonpath configuration
├── requirements.txt    # Strictly pinned Python dependencies
├── src/                # Modular safety verification engine
│   ├── classifier.py   # Startup-trained TF-IDF + Logistic Regression scorer
│   ├── engine.py       # Ordered ProcessPoolExecutor batching & deduplication
│   ├── generator.py    # Deterministic 100k synthetic call stream (85/15 split)
│   ├── invariants.py   # Tier-1 regex guardrails & Tier-2 disclosure state checks
│   ├── main.py         # CLI entry point and telemetry reporter
│   └── models.py       # Strict Pydantic v2 data schemas
└── tests/              # Unit, invariant, and adversarial stress test suite
    ├── test_engine.py
    ├── test_invariants.py
    └── test_stress.py
```

## Architectural Execution Flow

1. **Transcript Generation & Validation (`src/generator.py`, `src/models.py`):** Generates a reproducible stream of 100,000 `CallTranscript` objects (85% compliant, 15% adversarial) validated by Pydantic v2 (`extra="forbid"`).
2. **Idempotent Batching (`src/engine.py`):** Computes a SHA-256 fingerprint per `call_id` payload, skipping exact duplicates and raising `ValueError` on conflicting payloads before dispatching batches of 512 to a `ProcessPoolExecutor`.
3. **Tier-1 Deterministic Guardrails (`src/invariants.py`):** Pre-compiled regex checks flag Indian PAN, Aadhaar, 16-digit payment cards, spaced OTP/CVV disclosures, agent profanity, and unauthorized financial promises.
4. **Tier-2 Disclosure State Check (`src/invariants.py`):** Enforces that a recording disclosure appears within the first two agent turns.
5. **Tier-3 Semantic Classifier (`src/classifier.py`):** Scores each agent turn using a startup-trained `scikit-learn` TF-IDF + Logistic Regression pipeline and flags scores `>= 0.65` as `classifier.elevated_risk`.
6. **Aggregation & Telemetry (`src/main.py`):** Collects ordered `AuditResult` verdicts and prints total time, throughput (calls/sec), p50/p95/p99 latencies, duplicate count, and violation breakdown.

## Requirements

- Python 3.11+
- Docker (optional, for the containerized one-command workflow)

Dependencies are pinned in `requirements.txt`.

## One-Command Execution Routine

Run the complete test suite and 100,000-call benchmark in one command:

```bash
make run
```

Or build and execute end-to-end inside Docker:

```bash
make docker-run
```

## Run In Docker

Build the image once:

```bash
docker build -t voice-agent-audit .
```

Run the complete pytest suite followed by the 100,000-call benchmark:

```bash
docker run --rm voice-agent-audit
```

## Run Locally

```bash
python -m pip install -r requirements.txt
python -m pytest -q
python -m src.main
```

## Benchmark Output

Audits 100,000 deterministic synthetic calls (85% normal, 15% adversarial) and prints total wall time, throughput, p50/p95/p99 per-call latency, skipped duplicate IDs, and violation counts.
