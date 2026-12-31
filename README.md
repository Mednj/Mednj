<p align="center">
  <img src="assets/banner.svg?v=3" alt="Mohamed Naja, Software Engineer · Cloud &amp; distributed systems · Payments" width="100%"/>
</p>

<p align="center">
  <a href="https://www.mohamednaja.com/"><img src="https://img.shields.io/badge/Portfolio-mohamednaja.com-ff6a1a?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/mohamed-naja"><img src="https://img.shields.io/badge/LinkedIn-mohamed--naja-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Based_in-Lyon,_France-7c3aed?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Lyon, France"/>
</p>

I build the quiet infrastructure behind payments: **Java services, Kafka pipelines and transactional systems built for reliability, traceability and recovery.**

Two years at **HPS** took me through banking client programmes, platform migrations and production support. Now completing **M2 MIAGE at Polytech Lyon**, I also build and run my own products. I care about service contracts, safe migrations, observability, and explaining exactly what happened to a transaction.

---

### 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,python,fastapi,kafka,kubernetes,docker,aws,terraform,postgres,githubactions,jenkins,angular,ts,linux,git&perline=8" alt="Tech stack: Java, Spring, Python, FastAPI, Kafka, Kubernetes, Docker, AWS, Terraform, PostgreSQL, GitHub Actions, Jenkins, Angular, TypeScript, Linux and Git"/>
</p>

**Also:** Avro · Confluent Schema Registry · gRPC/Protobuf · Helm · Oracle (PL/SQL, GoldenGate CDC) · ISO 8583 · Visa / Mastercard

🌍 French · English · Arabic

---

### 💳 Experience highlights

Client programmes delivered as an **HPS engineer**:

- 🏦 **HSBC UK** · Card transactions into real-time bank monitoring, with Spring Cloud Stream and SASL/Kerberos. Platform scale: **3,000 TPS, 5,000 concurrent users**.
- 🏦 **Thales / ABSA** · Payment-platform migration programme covering **9 services and 2M accounts**: Java 17, Spring Boot, gRPC, Kafka and Kubernetes/Helm.
- 🏦 **Erste Bank** · Oracle GoldenGate CDC → Kafka/Avro integration for business consumers in Hungary and Austria.
- ⛽ **FirstRand Bank** · Fleet-card authorization controls, Java 8 → 17 on JBoss, and on-site production support in South Africa.
- 🛡️ **Fraud prevention** · Contribution to an AI-based fraud detection module.

---

### 🚀 Featured projects

> **Flagship · [Agent Pay Guard](https://github.com/Mednj/agent-pay-guard)**
>
> An AI agent proposes a purchase; a human approves a maximum; a Java authorization layer applies the payment rules. **Sandbox demonstration, test money only.**
>
> - 🛡️ Human approval and spending limits; the agent's MCP tools do not pay.
> - 💳 Provider failover, ISO 8583 messages and reversals.
> - 🧪 **26 defined adversarial scenarios in CI**, within the [documented test scope and limitations](https://github.com/Mednj/agent-pay-guard/blob/main/docs/security.md).
>
> [🎮 Try the interactive demo](https://www.mohamednaja.com/#guard-demo) · [📖 Explore the project](https://github.com/Mednj/agent-pay-guard)

<p align="center">
  <a href="https://github.com/Mednj/agent-pay-guard"><img src="assets/agent-pay-guard-architecture.webp" alt="Agent Pay Guard architecture: an untrusted AI agent proposes through an MCP server, the user approves a maximum, the Payment Guard authorizes, and the payment switch pays through a sandbox or simulated card host" width="90%"/></a>
</p>

> **Distributed systems · [Incident Platform](https://github.com/Mednj/incident-platform-AI)**
>
> Spring Boot services ingest logs through Kafka/Avro, group repeated errors into incidents, and expose an Angular investigation workspace. A personal project exploring production-style debugging.
>
> [🖥️ Live demo](https://incident-platform-ai.vercel.app/) · [📖 Architecture and setup](https://github.com/Mednj/incident-platform-AI#readme)

<p align="center">
  <a href="https://github.com/Mednj/incident-platform-AI"><img src="https://raw.githubusercontent.com/Mednj/personal-portfolio-naja-mohamed/main/src/assets/incident-incidents-1200.webp" alt="Incident Platform dashboard showing grouped incidents and their investigation details" width="85%"/></a>
</p>

> **Monitoring &amp; operations · [JobWatcher](https://github.com/Mednj/job-watcher)**
>
> A self-hosted job-alert platform for France, with matching, a durable Telegram alert queue, application tracking and read-only MCP tools.
>
> - 🔎 Source-check history, administrator paging and AI-assisted incident diagnosis.
> - 🚢 GitHub Actions deployment with database backups and rollback images.
>
> Coverage and timing depend on the sources and deployment: [source limits](https://github.com/Mednj/job-watcher#source-availability).
>
> [⚡ Live app](https://job-watcher.yndevs.com/) · [📖 End-to-end architecture](https://github.com/Mednj/job-watcher#end-to-end-architecture)

<p align="center">
  <a href="https://github.com/Mednj/job-watcher#end-to-end-architecture"><img src="assets/jobwatcher-end-to-end.webp" alt="JobWatcher end-to-end architecture: scanning, matching, queued alerts, monitoring, paging, AI diagnosis, application replies, MCP and deployment" width="90%"/></a>
</p>

---

### 🧩 Companion projects

> **[Job Watcher MCP server](https://github.com/Mednj/mcp-integration-for-job-application)**
>
> Claude can query offers, statistics and app health through read-only tools, locally over stdio or remotely with OAuth 2.1.

<p align="center">
  <a href="https://github.com/Mednj/mcp-integration-for-job-application"><img src="assets/jobwatcher-deployment.webp" alt="Job Watcher MCP architecture: Claude connects locally or remotely to the self-hosted JobWatcher application" width="85%"/></a>
</p>

> **[Gmail to Job Watcher with n8n](https://github.com/Mednj/n8n-gmail-job-watcher)**
>
> Claude classifies recruiters' replies; code matches them to applications. Clear rejections update the tracker; interviews, offers and doubtful cases go to Telegram for a person to decide.

<p align="center">
  <a href="https://github.com/Mednj/n8n-gmail-job-watcher#how-it-works"><img src="assets/n8n-replies-workflow.webp" alt="n8n workflow: Gmail replies are classified, matched with tracked applications, then update the status or ask on Telegram" width="85%"/></a>
</p>

> **In progress · [TechPulse FR](https://github.com/Mednj/techpulse-fr)**
>
> An open-data platform exploring skills, employers, regions and pay in French CDI offers. A medallion lakehouse with local skill extraction and a planned bilingual dashboard.

<p align="center">
  <a href="https://github.com/Mednj/techpulse-fr"><img src="https://raw.githubusercontent.com/Mednj/techpulse-fr/main/docs/images/architecture-status.png" alt="TechPulse FR architecture and build status: sources, ingestion, transformation, publishing and consumers" width="85%"/></a>
</p>

### 🧰 Project stacks

| Project | Stack |
|---|---|
| [**Agent Pay Guard**](https://github.com/Mednj/agent-pay-guard) | Java 17 · Python · MCP · ISO 8583 · Stripe sandbox · Ed25519/ECDSA · GitHub Actions |
| [**Incident Platform**](https://github.com/Mednj/incident-platform-AI) | Java 17 · Spring Boot · Kafka · Avro · Schema Registry · PostgreSQL · Angular · Kubernetes |
| [**JobWatcher**](https://github.com/Mednj/job-watcher) | Python · FastAPI · SQLite · Playwright/CDP · Claude API · ntfy · Docker Compose · GitHub Actions |
| [**Deals Watcher**](https://github.com/Mednj/deals-watcher) | Python · FastAPI · Docker · Telegram · MCP |
| [**Job Watcher MCP**](https://github.com/Mednj/mcp-integration-for-job-application) | Python · MCP SDK · OAuth 2.1 · httpx · pytest · Cloudflare |
| [**Gmail to Job Watcher**](https://github.com/Mednj/n8n-gmail-job-watcher) | n8n · JavaScript · Claude API · Gmail · Telegram · Docker |
| [**TechPulse FR**](https://github.com/Mednj/techpulse-fr) | Python · dlt · DuckDB · dbt · Ollama · Dagster · Evidence · Cloudflare |
| [**ISO 8583 Core Banking Simulator**](https://github.com/Mednj/Iso8583CoreBankingSimulator) | Java · Spring Boot · jPOS |

---

### 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mednj/Mednj/output/snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mednj/Mednj/output/snake-light.svg"/>
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/Mednj/Mednj/output/snake-dark.svg" width="100%"/>
</picture>

<p align="center"><img src="assets/footer.svg" alt="" width="100%"/></p>
