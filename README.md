# EvidenceDesk

Evidence-backed RFP and security-questionnaire response workspace for IT service companies and B2B SaaS vendors. EvidenceDesk imports a customer's questionnaire workbook, drafts answers only from approved company evidence, cites the exact source text, routes unanswerable items to an owner, and exports a completed workbook after explicit human approval.

> **Status (December 2026):** tasks T01–T13 are `verified_local` on synthetic data. This is a working prototype with real frameworks (LangGraph, MCP, pgvector, A2A, AutoGen, DSPy, LangSmith SDK) running against deterministic fixture models. It has not been run against a live LLM, a live identity provider or a hosted deployment, and it is not ready for customer data. See [What is not done yet](#what-is-not-done-yet).

## What it does

1. **Evidence library.** Authors add text evidence; reviewers approve immutable versions with expiry, source ACLs and revocation.
2. **Workbook import.** Upload an `.xlsx`, map sheets/header rows/question and answer columns explicitly, preview exact cells, then import idempotently with cell provenance.
3. **Drafting.** A bounded LangGraph workflow (classify → retrieve → assess → draft → verify → human review) drafts answers from scoped hybrid retrieval. Every claim must match an exact quote from current, authorized evidence, or the item is escalated as missing or conflicting evidence.
4. **Review and approval.** Reviewers see citations, edit answers as new revisions and approve the current revision. Nothing is approved automatically.
5. **Export.** Only approved, current answers are written back into the original workbook. The export ZIP holds the completed XLSX, an unresolved-items CSV and a checksum manifest.

## What's built

| Area | What exists | Details |
|---|---|---|
| Workbook workflow (M1) | XLSX inspection, explicit mapping, immutable originals, provenance, idempotent import, revisions, concurrency-safe approval, formula-safe export with unresolved report and manifest | [WORKBOOKS.md](docs/WORKBOOKS.md) |
| React frontend (T01–T06) | React/TypeScript/Vite app covering evidence entry, workbook upload/mapping, drafting/review with citations, approval and export download; Playwright browser journeys and basic axe accessibility checks | [FRONTEND.md](docs/FRONTEND.md), [USER_GUIDE.md](docs/USER_GUIDE.md) |
| Evidence lifecycle and access (T07) | Immutable approved evidence versions, verified OIDC bearer sessions (JWT/JWKS), tenant memberships and roles, document ACLs, dependency invalidation, redacted reads, append-only audit, backup/restore | [ACCESS.md](docs/ACCESS.md) |
| MCP server (T08) | Official MCP SDK stdio server: scoped evidence search, questionnaire reads, unapproved draft submission. No approval or export tool is exposed | [MCP.md](docs/MCP.md) |
| Retrieval (T09) | Optional PostgreSQL/pgvector index; lexical, embedding and hybrid search over versioned exact chunks; reranking experiment; provider interfaces with deterministic fakes and a trusted HTTPS gateway adapter | [RETRIEVAL.md](docs/RETRIEVAL.md) |
| Agent workflow (T10) | Durable LangGraph graph with SQLite checkpoints, persisted token/cost budgets, one bounded refinement, classified retries, isolated worker processes with hard cutoffs, cancellation and a human-review interrupt | [WORKFLOWS.md](docs/WORKFLOWS.md) |
| AutoGen comparison (T11) | Offline AutoGen 0.7.5 researcher/writer/verifier team compared with the LangGraph workflow on the same cases. Decision: keep LangGraph primary | [AUTOGEN.md](docs/AUTOGEN.md) |
| A2A services (T12) | Separate evidence-expert and questionnaire-agent services on the official A2A SDK (protocol 1.0) with OIDC scoping, provenance checks, deadlines and cancellation | [A2A.md](docs/A2A.md) |
| Evaluation, observability, operations (T13) | 50-case synthetic release set (20 dev / 10 validation / 20 held-out) with CI thresholds; content-free JSONL tracing with opt-in LangSmith export; scoped retrieval cache; two-adapter routing/fallback experiment; DSPy compile experiment; locked dependencies with vulnerability audit; non-root container recipe; restore/load rehearsal | [OPERATIONS.md](docs/OPERATIONS.md) |

Architecture diagrams: [SYSTEM_ARCHITECTURE.md](docs/SYSTEM_ARCHITECTURE.md). Target design and trust boundaries: [ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Evaluation snapshot

Held-out synthetic split, hybrid retrieval, fixture embeddings and extractive claim provider (`evals/release_results.json`):

| Metric | Result |
|---|---|
| Cases correct | 20 / 20 |
| Citation integrity | 20 / 20 |
| Unsupported claims / unauthorized evidence / automatic approvals | 0 / 0 / 0 |
| Recall@5, nDCG@5 | 1.0, 1.0 (6 cases with gold sources) |
| Abstention recall | 1.0 (16 unanswerable cases) |
| Contradiction detection | 1.0 (2 cases) |
| Paid cost | $0 (no live model) |

Retrieval ablation on four fixture cases (`evals/retrieval_ablation.json`): lexical Recall@3 0.75; embedding, hybrid and reranked hybrid 1.0, on both the in-memory backend and PostgreSQL 18 / pgvector 0.8.7.

**How to read these numbers:** the labels are synthetic and author-written, the splits share templates, and the "model" is deterministic. They prove the pipeline's safety invariants (exact citations, abstention, no unauthorized evidence, no auto-approval) and regression gating, not answer quality from a real LLM. Human label review and reviewer edit/time metrics are still open.

## Quick start (no credentials)

Python 3.11+:

```bash
python -m scripts.demo
python -m scripts.evaluate
python -m unittest discover -s tests -p test_core.py -v
```

## Run the API

```bash
python -m venv .venv
source .venv/bin/activate            # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -c requirements.lock -e '.[dev]'
export EVIDENCEDESK_API_KEY=your-generated-secret   # PowerShell: $env:EVIDENCEDESK_API_KEY='...'
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open http://127.0.0.1:8000/docs and send `X-API-Key` on protected endpoints. The local key maps to a server-configured tenant; callers never choose a tenant. For verified OIDC mode see [ACCESS.md](docs/ACCESS.md). For a lost local key, the opt-in loopback-only `POST /local/api-key` recovery endpoint is described in [FRONTEND.md](docs/FRONTEND.md); keep it disabled on shared servers.

Full test suite and workbook demo:

```bash
pip install -c requirements.lock -e '.[dev,autogen,a2a,operations,optimization]'
python -m pytest -q
python -m scripts.sample_workbooks
python -m scripts.workbook_demo
```

Docker: `docker compose up --build` (with `EVIDENCEDESK_API_KEY` set). The image runs as a non-root user with a `/ready` health check.

## Run the frontend

Start the API on a single loopback worker with `EVIDENCEDESK_ALLOW_LOCAL_FRONTEND=1`, then:

```bash
cd frontend
npm ci
npm run dev
```

Open http://127.0.0.1:5173. The app obtains a local key automatically and keeps it in memory only. Walkthrough: [USER_GUIDE.md](docs/USER_GUIDE.md).

## Optional components

| Component | Start here |
|---|---|
| PostgreSQL/pgvector retrieval | `compose.retrieval.yaml`, [RETRIEVAL.md](docs/RETRIEVAL.md), `python -m scripts.retrieval_evaluate` |
| Agent workflow evaluation | `python -m scripts.workflow_evaluate` |
| MCP stdio server and client demo | [MCP.md](docs/MCP.md), `python -m scripts.mcp_client` |
| A2A two-service demo | `python -m scripts.a2a_demo` |
| AutoGen vs LangGraph comparison | `python -m scripts.autogen_compare` |
| Release gate, DSPy and routing experiments | `python -m scripts.release_evaluate`, `scripts.optimize_classifier`, `scripts.routing_compare` |
| Tracing | `EVIDENCEDESK_TRACE_FILE` for local JSONL; `EVIDENCEDESK_TRACE_EXPORT=langsmith` for explicit export |

## CI

`.github/workflows/ci.yml` installs from `requirements.ci.lock`, runs the backend tests, the synthetic held-out release gate, DSPy/routing/AutoGen comparisons, A2A demo, PostgreSQL retrieval evaluation, restore/load rehearsal, runtime dependency audit, frontend build/tests, three Playwright browser gates, HTTP smoke checks, a Docker build and a non-root container smoke/restart test, then uploads evaluation reports.

## What is not done yet

- **Live LLMs.** Drafting and embeddings use deterministic fixtures. An HTTPS model-gateway adapter exists but has not been exercised against a real provider. LiteLLM is not used.
- **Real-model evaluation.** No Ragas/DeepEval or LLM-judge scores; no human-reviewed labels or reviewer edit/time measurements.
- **Live routing.** The two-provider fallback router is an offline experiment and is not wired into the primary workflow.
- **Identity and deployment.** OIDC is tested with signed fixtures, not a live IdP/SSO. No hosted or staging deployment; no Kubernetes.
- **Scope limits.** Evidence upload is text only. XLSX support covers ordinary fixture-tested features. MCP is stdio only. Web crawling and fine-tuning are not started.

All sample content is synthetic. No proprietary employer or customer material is included.

## Documentation

- [PRODUCT.md](docs/PRODUCT.md): buyer, requirements, pilot and acceptance criteria
- [COVERAGE.md](docs/COVERAGE.md): skills and JD capabilities mapped to what is built
- [IMPLEMENTATION_STATUS.md](docs/IMPLEMENTATION_STATUS.md) and [VALIDATION.md](VALIDATION.md): dated status and exact checks per task
- [NEXT_TASKS.md](docs/NEXT_TASKS.md) and [BACKLOG.md](docs/BACKLOG.md): task queue and remaining gates
- [EvidenceDesk_Codex_Build_Plan.md](docs/EvidenceDesk_Codex_Build_Plan.md): detailed milestone plan
