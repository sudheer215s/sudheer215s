<div align="center">

# Sudheer Singh

[![Typing SVG](https://readme-typing-svg.demolab.com/?font=Fira+Code&size=20&pause=1200&color=7AA2F7&center=true&vCenter=true&width=560&lines=Backend+Engineer+%7C+AI+Application+Backends;Real-Time+LLM+%26+Voice+Pipelines;Distributed+Systems+%26+PostgreSQL+at+Scale)](https://git.io/typing-svg)

🤖 Backend Engineer building the systems behind AI-powered products &nbsp;·&nbsp; 📍 New Delhi, India

[![Email](https://img.shields.io/badge/Email-singhsudheer215%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:singhsudheer215@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sudheer--singh-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/sudheer-singh-975889195)
[![GitHub](https://img.shields.io/badge/GitHub-sudheer215s-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/sudheer215s)

</div>

---

### `$ whoami`

Backend Engineer building the infrastructure that AI-powered products run on — orchestration layers, real-time inference pipelines, and the async/state-management plumbing that keeps LLM and speech APIs fast and stateless under load. That's paired with 2.5+ years at **C-DOT**, India's national telecom R&D lab, running production systems at a scale most backend engineers never touch: millions of daily lookups, a self-owned database cluster, sub-second latency under load. That production discipline is what I bring to AI backends now.

### `$ ls ./selected-work`

<table>
<tr>
<td width="50%" valign="top">

**🎙️ TranslateLive — Real-Time AI Voice Pipeline**

Live voice pipeline orchestrating three AI services in sequence — Deepgram STT → GPT translation → TTS playback — end-to-end in under 3 seconds. Python asyncio + connection pooling ran 10+ concurrent WebSocket sessions with zero dropped connections in load tests. Session state lives in Redis so the service stays stateless and scales horizontally without instances needing to know about each other. Deployed on Kubernetes with CI, integration tests, and health checks from day one.

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![OpenAI](https://img.shields.io/badge/-OpenAI%20GPT-412991?style=flat-square&logo=openai&logoColor=white)
![WebSocket](https://img.shields.io/badge/-WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

[`→ repo`](https://github.com/sudheer215s/translate-live)

</td>
<td width="50%" valign="top">

**🔀 Distributed Social Media Backend**

NestJS monorepo, 5 microservices (User / Post / Graph / Notification / Search) over gRPC. Kafka transactional outbox so events survive mid-flight crashes. Redis fan-out for timelines + Pub/Sub notifications across instances. Elasticsearch full-text search. Runs on Kubernetes with CI/CD, Prometheus/Grafana, and distributed tracing — the systems foundation behind the AI-pipeline work.

![NestJS](https://img.shields.io/badge/-NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Kafka](https://img.shields.io/badge/-Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

[`→ repo`](https://github.com/sudheer215s/distributed-social-backend)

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

Most people moving into AI backend work haven't run anything at production scale before. This is the track record that comes with mine, from 2.5+ years running live telecom infrastructure at C-DOT:

| metric | value |
|:--|:--:|
| Uptime on a primary-replica PostgreSQL cluster I built (streaming replication + auto-failover) | **99.99%** |
| Query latency improvement after rewriting plans & indexes, under peak load | **40% faster** |
| Requests served daily, sub-second response | **millions/day** |
| Deployment & config time cut via Python/Bash automation | **−70%** |

### `$ cat ./stack.json`

**AI / LLM Integration** &nbsp; ![OpenAI](https://img.shields.io/badge/-OpenAI%20GPT-412991?style=flat-square&logo=openai&logoColor=white) ![Deepgram](https://img.shields.io/badge/-Deepgram%20STT-13EF93?style=flat-square) ![WebSocket](https://img.shields.io/badge/-Realtime%20WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white)

**Languages** &nbsp; ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![Bash](https://img.shields.io/badge/-Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Frameworks** &nbsp; ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![NestJS](https://img.shields.io/badge/-NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)

**Data & Messaging** &nbsp; ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Kafka](https://img.shields.io/badge/-Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/-Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white) ![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

**Infra** &nbsp; ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white) ![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=sudheer215s&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" height="165" alt="GitHub stats" />
<img src="https://github-readme-streak-stats.herokuapp.com/?user=sudheer215s&theme=tokyonight&hide_border=true" height="165" alt="GitHub streak stats" />

</div>

<div align="center">

*Reach me at [singhsudheer215@gmail.com](mailto:singhsudheer215@gmail.com) or [LinkedIn](https://linkedin.com/in/sudheer-singh-975889195).*

</div>
