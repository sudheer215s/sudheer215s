<div align="center">

# Sudheer Singh

[![Typing SVG](https://readme-typing-svg.demolab.com/?font=Fira+Code&size=20&pause=1200&color=7AA2F7&center=true&vCenter=true&width=560&lines=Backend+Engineer+%7C+AI+Application+Backends;Real-Time+LLM+%26+Voice+Pipelines;Distributed+Systems+%26+PostgreSQL+at+Scale)](https://git.io/typing-svg)

Backend Engineer for AI-powered products &nbsp;·&nbsp; New Delhi, India

[![Email](https://img.shields.io/badge/Email-singhsudheer215%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:singhsudheer215@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sudheer--singh-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/sudheer-singh-975889195)
[![GitHub](https://img.shields.io/badge/GitHub-sudheer215s-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/sudheer215s)

</div>

---

### `$ whoami`

I build the backend systems AI products depend on: orchestration layers for LLM and speech APIs, real-time pipelines, and the async/state-management plumbing that keeps those services fast and stateless under load.

That work is grounded in 2.5+ years at **C-DOT**, India's national telecom R&D lab, where I worked on production systems handling millions of subscriber lookups daily, rebuilt a high-availability PostgreSQL cluster, and tuned latency-critical query paths under peak load.

### `$ cat ./current-focus.txt`

- Real-time voice and LLM application backends
- Stateless service design with shared session state
- PostgreSQL performance, HA, and failure recovery
- Distributed systems that stay predictable under load

### `$ ls ./selected-work`

<table>
<tr>
<td width="50%" valign="top">

**🎙️ TranslateLive — Real-Time AI Voice Pipeline**

Live voice pipeline orchestrating three AI services in sequence — Deepgram STT → GPT translation → TTS playback — end-to-end in under 3 seconds. Python asyncio + connection pooling ran 10+ concurrent WebSocket sessions with zero dropped connections in load tests. Session state lives in Redis so the service stays stateless and scales horizontally without instances needing to know about each other. Deployed on Kubernetes with CI, integration tests, and health checks from day one.

`Python` `FastAPI` `OpenAI GPT` `Deepgram` `WebSocket` `Redis` `Kubernetes`

[`→ repo`](https://github.com/sudheer215s/TranslateLive)

</td>
<td width="50%" valign="top">

**🔀 Distributed Social Media Backend**

NestJS monorepo, 5 microservices (User / Post / Graph / Notification / Search) over gRPC. Kafka transactional outbox so events survive mid-flight crashes. Redis fan-out for timelines + Pub/Sub notifications across instances. Elasticsearch full-text search. Runs on Kubernetes with CI/CD, Prometheus/Grafana, and distributed tracing — the systems foundation behind the AI-pipeline work.

`NestJS` `TypeScript` `PostgreSQL` `Kafka` `Redis` `Elasticsearch` `Kubernetes`

</td>
</tr>
</table>

---

### `$ cat ./pattern.md` — an AI pipeline backend, generically

The shape behind TranslateLive: a stateless orchestration layer that fans a request out to speech/LLM providers, streams the result back, and keeps per-session state in a shared store so any instance can pick up any request.

```mermaid
flowchart LR
    Client[Client / WebSocket] --> API[Orchestration Layer]
    API --> STT[Speech-to-Text API]
    STT --> LLM[LLM Provider]
    LLM --> TTS[Text-to-Speech API]
    TTS --> Client
    API --> State[(Session State — Redis)]
    API --> Queue[[Async Task Queue]]
```

*(Illustrative pattern based on TranslateLive's architecture.)*

---

### `$ cat ./foundation.md` — production numbers behind the AI work

The AI-facing work above is backed by 2.5+ years running live telecom infrastructure at C-DOT:

| metric | value |
|:--|:--:|
| Uptime on a primary-replica PostgreSQL cluster I built (streaming replication + auto-failover) | **99.99%** |
| Query latency improvement after rewriting plans & indexes, under peak load | **40% faster** |
| Requests served daily, sub-second response | **millions/day** |
| Deployment & config time cut via Python/Bash automation | **−70%** |

### `$ cat ./stack.json`

**AI / LLM Integration** &nbsp; `OpenAI GPT` `Deepgram STT` `Realtime WebSocket`

**Languages** &nbsp; `Python` `TypeScript` `SQL` `Bash`

**Frameworks** &nbsp; `FastAPI` `NestJS` `Node.js`

**Data & Messaging** &nbsp; `PostgreSQL` `Redis` `Kafka` `Elasticsearch` `MongoDB`

**Infra** &nbsp; `Docker` `Kubernetes` `AWS` `Linux`

---

<div align="center">

*Pinned repositories below carry the full project detail.*

<br />

*Reach me at [singhsudheer215@gmail.com](mailto:singhsudheer215@gmail.com) or [LinkedIn](https://linkedin.com/in/sudheer-singh-975889195).*

</div>
