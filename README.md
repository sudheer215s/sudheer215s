# Sudheer Singh

AI engineer in Bengaluru. I build RAG systems, LLM evals and guardrails for agents, on top of 3+ years of production backend work at C-DOT, India's national telecom R&D lab.

## What I work on

- **Grounded answers.** At C-DOT I built SpecAnchor, a compliance Q&A system over 3GPP standards. It answers only with clause-level citations a reviewer can check, and abstains otherwise. Hybrid retrieval in PostgreSQL (pgvector + BM25 + reranker) gets 92% recall@5; answers hold 94% citation faithfulness.
- **Agents that can't do damage.** Least-privilege tool access, human approval for risky calls, hash-chained audit logs, and release gates on an adversarial suite (prompt injection, hostile PDFs/DOCX).
- **LLM cost and reliability.** An OpenAI-compatible gateway over OpenAI, Claude and Bedrock with token budgets, retries, circuit breakers and model fallback: $0.004 per successful task under failure injection.

## Open source

- [**toolism**](https://github.com/rakeshnitb23/toolism) (co-creator, with [Rakesh Singh](https://github.com/rakeshnitb23)): measures and trims the tokens agents re-send in tool and MCP schemas, and proves the slimmed schema accepts the same calls. On PyPI, with a CI gate for token budgets. I've reviewed PRs from 15 external contributors.
- **opfence** (creator, early development): a Go proxy that checks every cloud-API and MCP call a coding agent makes, then allows it, asks you, or blocks it.
- [**TranslateLive**](https://github.com/sudheer215s/TranslateLive): real-time voice translation over WebSockets (speech-to-text → GPT → text-to-speech) in under 3 seconds end to end.
- [**social-backend**](https://github.com/sudheer215s/social-backend): NestJS microservices for a social feed with gRPC, Kafka outbox, Redis timelines and Elasticsearch.

## Production background

At C-DOT I own a PostgreSQL-backed lookup backend for India's telecom network: 500M+ subscribers, millions of real-time lookups a day at p99 < 1 s. I set up streaming replication with automatic failover (99.99% uptime, recovery under 30 s) and cut query time 40% under peak load.

**Stack:** Python (FastAPI), TypeScript, Go, SQL · LangGraph, MCP, Ragas, DeepEval, Langfuse · PostgreSQL, pgvector, Redis, Kafka · Docker, Kubernetes, AWS

[LinkedIn](https://linkedin.com/in/sudheer-singh-975889195) · [Portfolio](https://portfolio-henna-psi-85.vercel.app)
