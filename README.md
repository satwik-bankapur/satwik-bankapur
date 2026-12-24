<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:4c1d95,100:f5b301&height=190&section=header&text=Satwik%20Bankapur&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=AI%20%26%20Backend%20Engineer%20%C2%B7%20Agentic%20Systems%20%C2%B7%20Distributed%20Systems&descSize=16&descAlignY=58&animation=fadeIn" alt="Satwik Bankapur — AI and Backend Engineer" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=500&size=18&duration=3200&pause=1200&color=A78BFA&center=true&vCenter=true&width=660&lines=I+break+my+own+systems+before+production+does;Multi-agent+pipelines+with+deterministic+guardrails;RAFT+consensus%2C+written+from+scratch;Cut+LLM+input-token+cost+by+69.3%25" alt="I break my own systems before production does. Multi-agent pipelines, RAFT consensus from scratch, and LLM cost reduction." />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/B.Tech%20CSE-PES%20University-4c1d95?style=flat-square" alt="B.Tech CSE, PES University" />
  <img src="https://img.shields.io/badge/Based%20in-Bengaluru%2C%20India-4c1d95?style=flat-square" alt="Based in Bengaluru, India" />
  <img src="https://img.shields.io/badge/Open%20to-AI%20%26%20Backend%20internships%20%C2%B7%20Jan%202027-f5b301?style=flat-square" alt="Open to AI and backend internships from January 2027" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/satwik-bankapur-011349404/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" alt="LinkedIn profile" /></a>
  <a href="mailto:satwikbankapur@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Satwik Bankapur" /></a>
  <a href="https://satwik-bankapur.github.io"><img src="https://img.shields.io/badge/Portfolio-Visit-6d28d9?style=for-the-badge" alt="Portfolio website" /></a>
  <a href="https://agentsurvival.runs-on.dev"><img src="https://img.shields.io/badge/Play-Agent%20Survival-f5b301?style=for-the-badge" alt="Play AGENT: Survival Protocol" /></a>
</p>

---

## About

I am a final-year Computer Science student at PES University. I build multi-agent workflows,
evaluation harnesses and fault-tolerant backends in Python and TypeScript, and I like proving
they work by trying to break them: killing containers, mocking outages and auditing my own code.

| Focus area | What that means in practice |
|---|---|
| **Agentic AI** | LangGraph orchestration, MCP, Claude Code sub-agents, RAG |
| **LLM reliability and cost** | Prompt caching, deterministic gates, LLM-as-judge, CI compliance checks |
| **Distributed systems** | RAFT consensus, Kafka worker pipelines, chaos testing |
| **Product engineering** | FastAPI services, React and Next.js frontends, auth and payments |

---

## Experience

### AI Engineering Intern — Nuvepro Technologies
<sub>Bengaluru · Jun 2026 – Aug 2026</sub>

- Cut input-token cost by **69.3%** on a Claude loan-assessment pipeline with prompt caching (**90% cache hit rate** across 10 applications).
- Raised CI/CD compliance pass rate from **40% to 100%** with a multi-agent pipeline and pre-execution hooks.
- Built a **PCI DSS banking chatbot** behind a CI/CD merge gate with a Claude-as-Judge score check.
- Developed a **22-exercise agentic BFSI engineering track** and capstone for a Fortune 500 IT services client.

---

## Selected Work

| Project | Description | Key result |
|---|---|---|
| [**AGENT: Survival Protocol**](https://github.com/satwik-bankapur/agent-survival) | Real-time game modeling production LLM systems | [**Live**](https://agentsurvival.runs-on.dev), 300+ tests |
| [**MiniRAFT**](https://github.com/satwik-bankapur/Distributed-Real-Time-Drawing-Board-with-Mini-RAFT-Consensus) | Fault-tolerant collaborative whiteboard | **9/9** fault scenarios |
| [**FPL Analyst**](https://github.com/satwik-bankapur/fpl-analyst) | AI Fantasy Premier League scout reports | **499** tests |
| [**LiteLLM Router Repros**](https://github.com/satwik-bankapur/litellm-router-repros) | Outage and fallback bug reproductions | Dead-primary attempts down to **0.31/req** |
| [**Finora**](https://github.com/satwik-bankapur/Finora) | Multi-agent AI financial advisor | **0–100** health score |
| [**pipecat-vox**](https://github.com/satwik-bankapur/pipecat-vox) | Custom TTS service for voice agents | Handles **barge-in** |

<sub>Select a project below to expand the engineering details.</sub>

<details>
<summary><b>AGENT: Survival Protocol</b> — a strategy game about keeping LLM systems alive</summary>
<br/>

- **Problem:** production AI fails in three ways at once (cost, silent wrong answers, latency), and fixing one often feeds another.
- **Approach:** wire 19 components (semantic cache, model router, RAG and reranker, guardrails, LLM-as-judge evals, MCP tools, vLLM) on an isometric board. A deterministic engine with seeded RNG and command logging gives exact replay, with deadlock-free cyclic agent loops and a zero-allocation 2,000-slot packet pool.
- **Results:** 300+ tests and a 40-seed balance suite in CI. [Play it in your browser](https://agentsurvival.runs-on.dev) (desktop).
- **Stack:** TypeScript, React, Three.js, Zustand, Vitest

</details>

<details>
<summary><b>MiniRAFT</b> — a whiteboard that survives its servers dying</summary>
<br/>

- **Problem:** a shared canvas has to keep every committed stroke when nodes crash.
- **Approach:** RAFT written from scratch: leader election, log replication, quorum commits and divergent-log truncation, across 5 containers (3 replicas, a gateway and an Nginx UI).
- **Results:** all 9 fault scenarios verified by a chaos suite that kills live containers.
- **Stack:** Node.js, Docker, WebSockets, Nginx

</details>

<details>
<summary><b>FPL Analyst</b> — scout reports where the model never invents the numbers</summary>
<br/>

- **Problem:** LLM advice is worthless if it contradicts the data underneath it.
- **Approach:** 5 layers, with pure deterministic scoring isolated from a single LLM writer, 5 validation gates and a deterministic fallback. Includes magic-link and OAuth login, HMAC payment webhooks and DB-backed rate limiting.
- **Results:** 499-test offline suite; a 30-finding security audit, with the critical set patched.
- **Stack:** Python, FastAPI, LangGraph, SQLAlchemy, Next.js

</details>

<details>
<summary><b>LiteLLM Router Repros</b> — catching what happens when a provider goes down</summary>
<br/>

- **Problem:** router behaviour during outages is hard to see against real APIs.
- **Approach:** mock FastAPI providers that isolate LiteLLM issues #40405 (cooldowns) and #44815 (silent fallback).
- **Results:** showed single-deployment groups spending about 4.5 s per request on a dead primary; a cooldown setting cut primary attempts to 0.31 per request.
- **Stack:** Python, FastAPI, LiteLLM

</details>

<details>
<summary><b>Finora</b> — multi-agent financial planning</summary>
<br/>

- **Problem:** financial advice from an LLM needs grounding in documents and computed data.
- **Approach:** a coordinator agent routes work to Tax and Investment agents plus PDF retrieval (500-token overlapping chunks, MiniLM embeddings, FAISS).
- **Results:** statistical anomaly detection and a 0–100 health score ground the recommendations.
- **Stack:** LangGraph, LangChain, FAISS, Groq, FastAPI, React

</details>

<details>
<summary><b>pipecat-vox</b> — Vox text-to-speech for voice agents</summary>
<br/>

- **Problem:** the Vox API has no cancel message, so an interrupted bot keeps talking.
- **Approach:** a Pipecat TTS service that reconnects on barge-in, filters stale audio by request ID and queues sentences to respect concurrency limits.
- **Results:** tested against a local mock server, so the demo runs with no API key.
- **Stack:** Python, Pipecat, WebSockets, pytest

</details>

<details>
<summary><b>Additional projects</b></summary>
<br/>

| Project | Description |
|---|---|
| [Distributed Image Processing Pipeline](https://github.com/satwik-bankapur/Distributed-Image-Processing-Pipeline-) | Kafka master/worker image tiling that scales by adding workers |
| [Hangman AI](https://github.com/satwik-bankapur/Hangman-AI) | An agent that plays Hangman |
| [Terrain Classification](https://github.com/satwik-bankapur/terrain_classification) | Machine learning on terrain data |

</details>

---

## Technical Skills

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python,ts,js,java,cpp,fastapi,nodejs,react,nextjs&perline=9&theme=dark" />
    <img src="https://skillicons.dev/icons?i=python,ts,js,java,cpp,fastapi,nodejs,react,nextjs&perline=9&theme=light" alt="Python, TypeScript, JavaScript, Java, C++, FastAPI, Node.js, React, Next.js" />
  </picture>
  <br/>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=threejs,kafka,postgres,sqlite,docker,githubactions,nginx,git,vitest&perline=9&theme=dark" />
    <img src="https://skillicons.dev/icons?i=threejs,kafka,postgres,sqlite,docker,githubactions,nginx,git,vitest&perline=9&theme=light" alt="Three.js, Kafka, PostgreSQL, SQLite, Docker, GitHub Actions, Nginx, Git, Vitest" />
  </picture>
</p>

<details>
<summary><b>Full skills list</b></summary>
<br/>

| Area | Skills |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, SQL, Java, C++ |
| **AI / LLM** | LangGraph, LangChain, Claude API, RAG, agent evals, prompt caching, HuggingFace Transformers |
| **Backend and systems** | FastAPI, Pydantic, WebSockets, Apache Kafka, RAFT consensus |
| **Databases and DevOps** | PostgreSQL, SQLite, Docker, GitHub Actions (CI/CD), Git |
| **Testing** | pytest, Vitest, chaos testing, security audits |

</details>

---

## Education

**PES University** — Bengaluru, India<br/>
Bachelor of Technology in Computer Science and Engineering · 2023 – 2027

---

## GitHub Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=satwik-bankapur&show_icons=true&hide_rank=true&hide_border=true&include_all_commits=true&theme=github_dark&bg_color=0d1117&title_color=a78bfa&icon_color=f5b301" />
    <img height="160" src="https://github-readme-stats.vercel.app/api?username=satwik-bankapur&show_icons=true&hide_rank=true&hide_border=true&include_all_commits=true&title_color=6d28d9&icon_color=6d28d9" alt="GitHub statistics" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=satwik-bankapur&layout=compact&langs_count=8&hide_border=true&theme=github_dark&bg_color=0d1117&title_color=a78bfa&icon_color=f5b301" />
    <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=satwik-bankapur&layout=compact&langs_count=8&hide_border=true&title_color=6d28d9&icon_color=6d28d9" alt="Most used languages" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=satwik-bankapur&hide_border=true&theme=github-dark-blue&background=0D1117" />
    <img src="https://streak-stats.demolab.com?user=satwik-bankapur&hide_border=true&theme=default" alt="Contribution streak" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/satwik-bankapur/satwik-bankapur/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/satwik-bankapur/satwik-bankapur/output/github-snake.svg" alt="Animated snake moving across the contribution graph" width="100%" />
  </picture>
</p>

---

<p align="center">
  <a href="https://www.linkedin.com/in/satwik-bankapur-011349404/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" alt="LinkedIn profile" /></a>
  <a href="mailto:satwikbankapur@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Satwik Bankapur" /></a>
  <a href="https://satwik-bankapur.github.io"><img src="https://img.shields.io/badge/Portfolio-Visit-6d28d9?style=for-the-badge" alt="Portfolio website" /></a>
  <a href="https://agentsurvival.runs-on.dev"><img src="https://img.shields.io/badge/Play-Agent%20Survival-f5b301?style=for-the-badge" alt="Play AGENT: Survival Protocol" /></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:f5b301,50:4c1d95,100:0d1117&height=100&section=footer&animation=fadeIn" alt="" width="100%" />
</p>
