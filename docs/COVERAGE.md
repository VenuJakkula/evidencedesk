# Resume-gap and JD coverage

Updated: December 2026, against commit c905d64.

Status key: **L** = built and verified locally on synthetic data, **E** = built as an offline experiment (not in the primary path), **P** = planned, **N** = deliberately not used. Claim only L items as hands-on work, and describe E items as experiments. No item has been run against a live LLM, live identity provider or hosted deployment.

| Concept | What is built | Evidence | Status | Still open |
|---|---|---|---|---|
| AI evaluation/output testing | 50-case synthetic release set (20/10/20 splits) with Recall@5, nDCG@5, citation integrity, abstention, contradiction and unsupported-claim metrics; CI fails on threshold regressions | `scripts.release_evaluate`, `evals/release_results.json`, OPERATIONS.md | L | Human label review, real-model scores, reviewer edit/time metrics. Ragas/DeepEval not used (N) |
| Observability (LangSmith/Langfuse) | Content-free JSONL spans across HTTP, retrieval, model, MCP/A2A and workflow; request IDs; cross-process job correlation; explicit LangSmith SDK export | `evals/trace_results.json`, OPERATIONS.md | L (local); export unexercised | No remote LangSmith account used. Langfuse not used (N) |
| Guardrails/hallucination mitigation | Exact-quote claim validation, abstention reasons, contradiction detection, injected/denied/foreign-tenant/expired evidence cases, no MCP approval tool, no automatic approval | Release set, retrieval and workflow tests | L | LLM-specific safeguards untested against a real model |
| Unit/integration/production code | Backend, API, access, MCP, retrieval, workflow, A2A, AutoGen and operations tests; frontend unit tests; Playwright browser journeys; HTTP smoke checks | IMPLEMENTATION_STATUS.md, VALIDATION.md | L | Hosted CI pass to confirm |
| Reliable agents/LangGraph | Durable LangGraph graph with SQLite checkpoints, budgets, bounded refinement, retries, worker isolation, cancellation, human-review interrupt, restart recovery | WORKFLOWS.md, `evals/workflow_results.json` | L | PostgreSQL-backed workflow execution |
| Advanced RAG/embeddings/vector DB | PostgreSQL/pgvector index; lexical, embedding, hybrid and reranked hybrid retrieval over versioned exact chunks | RETRIEVAL.md, `evals/retrieval_ablation.json` | L | Embeddings are fixtures; no neural-model quality benchmark |
| Model routing/fallback/caching/cost | Two-adapter `RoutedDraft` with policy-checked fallback and cooldown; scoped retrieval-ID cache; persisted token/cost budgets in the workflow | `scripts.routing_compare`, `evals/routing_results.json` | E (routing), L (cache, budgets) | Live two-provider routing; LiteLLM not used (N) |
| Docker/deployment | Non-root image with `/ready` health check; compose files including staging recipe; container smoke/restart script | Dockerfile, `scripts.container_smoke` | L (definitions); smoke runs in CI only | Staging deployment and rollback not executed |
| CI/CD | GitHub Actions: tests, release gate, experiments, audits, frontend build/tests, browser gates, Docker build and smoke; locked runtime and CI dependencies | `.github/workflows/ci.yml` | L (definition) | No deployment pipeline; Trivy image scan was removed on 27 Nov |
| DSPy/GEPA | DSPy `LabeledFewShot` compile and `Predict` run with a fake model on fixed splits | `scripts.optimize_classifier`, `evals/optimization_results.json` | E | No real-model optimization; GEPA not used |
| A2A | Separate evidence-expert and questionnaire services on the official A2A SDK with OIDC scoping, provenance checks, deadlines, cancellation | A2A.md, `scripts.a2a_demo` | L | Separately deployed services with TLS |
| Kubernetes | None | | P | Later learning extension |
| Tavily/Firecrawl | None | | P | Optional connector |
| Multi-agent architecture | AutoGen researcher/writer/verifier team compared with the LangGraph workflow; A2A expert service | AUTOGEN.md, `evals/autogen_comparison.json` | E | Decision recorded: keep LangGraph primary |
| MCP/tool calling | Official MCP SDK stdio server with scoped search, questionnaire reads and draft submission; real subprocess client test | MCP.md | L | HTTP transport; third-party host test |
| Multiple providers/models | Provider interfaces, deterministic fakes, trusted HTTPS gateway adapter | RETRIEVAL.md, WORKFLOWS.md | L (interfaces) | No live provider called |
| Hugging Face/Transformers/PyTorch/fine-tuning | None | | P | Learning extension |
| Backend integrations | None beyond the API and MCP/A2A | | P | SharePoint/ticketing connectors |
| Prompt engineering/software debugging | Failure taxonomy and first-check runbook; deterministic replay models | OPERATIONS.md | L (runbook) | Versioned prompts for a real model |
| Identity and access (added) | OIDC bearer sessions, tenant roles, document ACLs, dependency invalidation, audit, backup/restore | ACCESS.md | L | Live IdP/SSO |
| Full-stack frontend (added) | React/TypeScript/Vite review app with Playwright and basic axe checks | FRONTEND.md, USER_GUIDE.md | L | Production hosting |

Kubernetes, crawling and fine-tuning remain advanced extensions, not prerequisites for a first pilot.
