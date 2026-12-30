<p align="center">
  <img src="assets/banner.svg?v=3" alt="Mohamed Naja, Software Engineer · Cloud &amp; distributed systems · Payments" width="100%"/>
</p>

<p align="center">
  <a href="https://www.mohamednaja.com/"><img src="https://img.shields.io/badge/Portfolio-mohamednaja.com-ff6a1a?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/mohamed-naja"><img src="https://img.shields.io/badge/LinkedIn-mohamed--naja-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Based_in-Lyon,_France-7c3aed?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Lyon, France"/>
</p>

I build the quiet infrastructure behind payments: **Java services, Kafka pipelines and transactional systems that have to work every time.**

For two years at **HPS** (card payments software), I delivered client programmes for **4 banks across 5 countries**, where reliability, traceability and transaction correctness are non-negotiable. I care about the parts of a system you only notice when something breaks: service contracts, safe migrations, observability, and being able to explain exactly what happened to a transaction.

---

### 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,python,fastapi,kafka,kubernetes,docker,aws,terraform,postgres,githubactions,jenkins,angular,ts,linux,git&perline=8" alt="Tech stack"/>
</p>

**Also:** Avro · Confluent Schema Registry · gRPC/Protobuf · Helm · Oracle (PL/SQL, GoldenGate CDC) · ISO 8583 · Visa / Mastercard

🌍 French · English · Arabic

---

### 💳 Experience highlights

- 🏦 **HSBC UK** · Real-time transaction pipeline publishing card transactions to bank monitoring (**3,000 TPS, 5,000 concurrent users**), with Spring Cloud Stream producers secured by SASL/Kerberos.
- 🏦 **Thales / ABSA** (South Africa) · Card platform migration: **9 services migrated for 2M accounts**, Java 17 / Spring Boot microservices, REST and gRPC/Protobuf, Kafka, Kubernetes/Helm, Visa/Mastercard certification.
- 🏦 **Erste Bank** (Hungary · Austria) · Event-driven payments integration: Oracle CDC (GoldenGate) to Kafka/Avro, wired to business consumers.
- ⛽ **FirstRand Bank** (South Africa) · Fleet fuel-card pre-authorization controls, Java 8 → 17 migration on JBoss, on-site production support.
- 🛡️ **Fraud prevention** · Contribution to an AI-based fraud detection module.

---

### 🚀 Featured projects

> **Flagship · [JobWatcher](https://github.com/Mednj/job-watcher)** · live at [job-watcher.yndevs.com](https://job-watcher.yndevs.com/)
> A self-hosted, multi-user job-alert platform for the French market, built to be **first to apply, never miss an offer, and never fail silently**. It scans LinkedIn, JobTeaser, HelloWork, Welcome to the Jungle, France Travail and 28 company career sites, matches titles with synonyms and cross-board dedupe, and pushes each match to the user's own Telegram bot within seconds.
>
> - ⚡ **Speed:** one shared, rate-limit-aware LinkedIn query serves every user's searches, so each search refreshes about every minute; adaptive pacing backs off on HTTP 429 instead of getting banned.
> - 🔎 **Observability:** every check of every board is logged (result, latency, error) and browsable in an admin Monitoring page.
> - 📟 **On-call:** if scanning stops or a major board fails for 10 minutes, my phone is paged through ntfy; known faults self-heal (worker restart, headless Chromium recycle).
> - 🤖 **AI incident diagnosis:** each incident triggers one Claude Haiku call with a compact evidence bundle and a runbook; the probable cause and fix land on my phone a minute after the page, capped at 20 calls a day.
> - 🧩 **MCP server:** Claude (desktop, web or phone) can query offers, stats and app health through an OAuth 2.1 MCP endpoint.
> - 🚢 **CI/CD:** GitHub Actions with a self-hosted runner: tested, promoted through dev, test, pre-prod and main, and deployed with backup and rollback images **about 4 minutes after a merge**.

<p><b>🗺️ JobWatcher end to end: scanning, matching, alerts, paging, Claude diagnosis, application replies, MCP and the release path</b></p>

<a href="https://github.com/Mednj/job-watcher#end-to-end-architecture"><img src="assets/jobwatcher-end-to-end.webp" alt="JobWatcher end-to-end architecture: job boards feed the scanner, matching and a durable alert queue to Telegram; check history feeds a health monitor, on-call pager to ntfy and a Claude diagnosis agent; an n8n workflow reads application replies from Gmail; a FastAPI dashboard and MCP endpoint behind Cloudflare; GitHub Actions deploys in about 4 minutes" width="100%"/></a>

> **AI × payments · [Agent Pay Guard](https://github.com/Mednj/agent-pay-guard)**
> An AI agent that can shop, and the payment control layer that decides whether it may. Claude proposes a purchase through MCP, I approve a maximum price, and a Java authorization layer with no AI in it checks every rule and pays. Test money only.
>
> - 🛡️ **Built for a tricked AI:** the agent has no payment key. An attack suite plays 19 attacks in CI, from hidden instructions on a shop page to forged prices and replayed requests.
> - 💳 **Real payment mechanics:** limits, velocity and merchant categories, a payment switch with failover, ISO 8583 messages with reversals, and the Stripe sandbox.
> - ⏳ **Approve now, buy later:** the Guard watches the price and buys within the approval, with stricter limits when nobody is present.
> - 🎮 **Real offers:** it can follow the PS5 deals found by my [PS5 Deal Watcher](https://github.com/Mednj/ps5-deal-watcher).

<p><b>🗺️ From the agent's proposal to an authorized payment</b></p>

<a href="https://github.com/Mednj/agent-pay-guard"><img src="assets/agent-pay-guard-architecture.webp" alt="Agent Pay Guard architecture: an untrusted AI agent proposes through an MCP server, the user approves a maximum, the Payment Guard authorizes with no AI, and a payment switch pays through the Stripe sandbox or an ISO 8583 test card host" width="100%"/></a>

> **Companion · [Job Watcher MCP server](https://github.com/Mednj/mcp-integration-for-job-application)**
> An [MCP](https://modelcontextprotocol.io) server that lets Claude (Desktop, Code, web or phone) query my Job Watcher app in plain language: today's offers, stats per job board and app health. Read-only tools, a local stdio mode and a remote endpoint behind OAuth 2.1, self-hosted on my home server behind Cloudflare.

<p><b>🗺️ How the MCP server, Claude and Job Watcher fit together</b></p>

<a href="https://github.com/Mednj/mcp-integration-for-job-application"><img src="assets/jobwatcher-deployment.webp" alt="Job Watcher MCP architecture: Claude apps connect to the MCP server in local (stdio) or remote (OAuth 2.1) mode, which reads the self-hosted Job Watcher app; its scanner checks job boards, Telegram sends alerts and an n8n workflow reads replies from Gmail" width="100%"/></a>

> **Automation · [Gmail to Job Watcher with n8n](https://github.com/Mednj/n8n-gmail-job-watcher)**
> An n8n workflow that reads recruiters' replies and keeps my application tracker up to date. Claude Haiku says what an email means, plain code matches it to the right application, and only a clear rejection changes a status. Interviews, offers and doubtful cases go to Telegram for me to decide.
>
> - 🧪 **Tested in a real n8n:** every change is released, repeated and rolled back in a throwaway n8n before it can go live.
> - 🚢 **Same release path as JobWatcher:** merged into dev, promoted to main, then published on my home server, with the previous version put back if anything fails.
> - 🔐 **Limited access:** a revocable key that can only list applications and change their status.

<p><b>🗺️ From a recruiter's email to an updated application</b></p>

<a href="https://github.com/Mednj/n8n-gmail-job-watcher#how-it-works"><img src="assets/n8n-replies-workflow.webp" alt="n8n workflow: Gmail replies are filtered, read by Claude Haiku and matched with tracked applications; a clear rejection updates the status, anything else asks on Telegram" width="100%"/></a>

> **In progress · [TechPulse FR](https://github.com/Mednj/techpulse-fr)**
> An open data platform that measures the French tech job market from permanent (CDI) job offers: which skills are rising, which companies are hiring, where the jobs are and what they pay. A medallion lakehouse (dlt, DuckDB, dbt) with skill extraction by a local Ollama model, Dagster orchestration and a bilingual FR/EN dashboard, built to run for €0.

<p><b>🗺️ TechPulse FR architecture and build status</b></p>

<a href="https://github.com/Mednj/techpulse-fr"><img src="https://raw.githubusercontent.com/Mednj/techpulse-fr/main/docs/images/architecture-status.png" alt="TechPulse FR architecture: sources, ingestion, dbt transform, publishing and consumers, coloured by build status" width="100%"/></a>

| Project | What it does | Stack |
|---|---|---|
| [**JobWatcher**](https://github.com/Mednj/job-watcher) | Multi-user job-alert platform for France: rate-limit-aware scanning of 30+ boards, smart matching, Telegram alerts in seconds, per-check logs, phone paging and Claude-written incident diagnosis | Python · FastAPI · SQLite · Playwright/CDP · Claude API · ntfy · Docker Compose · GitHub Actions |
| [**Agent Pay Guard**](https://github.com/Mednj/agent-pay-guard) | Payment control layer for AI agents: human approval, signed mandates, layered limits, payment switch, ISO 8583 reversals and an attack suite, with test money only | Java 17 · Python · MCP · ISO 8583 · Stripe sandbox · Ed25519/ECDSA · GitHub Actions |
| [**Job Watcher MCP**](https://github.com/Mednj/mcp-integration-for-job-application) | MCP server giving AI agents read-only access to Job Watcher: offer search, stats, saved searches and health checks, usable locally or remotely | Python · MCP SDK · OAuth 2.1 · httpx · pytest · GitHub Actions · Cloudflare |
| [**Gmail to Job Watcher**](https://github.com/Mednj/n8n-gmail-job-watcher) | n8n workflow that reads recruiters' replies with Claude, matches them to tracked applications and records clear rejections; everything else is asked on Telegram | n8n · JavaScript · Claude API · Gmail (IMAP) · Telegram · Docker · GitHub Actions |
| [**TechPulse FR**](https://github.com/Mednj/techpulse-fr) | Open data platform for the French tech job market: skill trends, hiring companies, regions and pay from CDI offers, with tested data and a public FR/EN dashboard | Python · dlt · DuckDB · dbt · Ollama · Dagster · Evidence · Cloudflare · GitHub Actions |
| [**Incident Platform AI**](https://github.com/Mednj/incident-platform-AI) | Distributed platform that ingests production logs, groups failures into incidents and offers an AI-assisted investigation workspace | Java 17 · Spring Boot · Kafka · Avro · Schema Registry · PostgreSQL · Angular · Kubernetes |
| [**ISO 8583 Core Banking Simulator**](https://github.com/Mednj/Iso8583CoreBankingSimulator) | Simulates a core banking host that processes ISO 8583 card messages | Java · Spring Boot · jPOS |

---

### 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mednj/Mednj/output/snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mednj/Mednj/output/snake-light.svg"/>
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/Mednj/Mednj/output/snake-dark.svg" width="100%"/>
</picture>

<p align="center"><img src="assets/footer.svg" alt="" width="100%"/></p>
