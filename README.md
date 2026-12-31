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

🌍 French · English · Arabic

---

### 🚀 Projects

> **[Agent Factory](https://github.com/Mednj/agent-factory)**
>
> A local AI-agent orchestration dashboard that turns Claude Code sessions into a living pixel-art office. Manage agents across projects, monitor their work in real time, approve actions, organize tasks and review code changes.
>
> [🏢 Explore the project & demo](https://github.com/Mednj/agent-factory#try-it) · [💻 View the code](https://github.com/Mednj/agent-factory)

<p align="center">
  <a href="https://github.com/Mednj/agent-factory"><img src="https://raw.githubusercontent.com/Mednj/agent-factory/main/docs/building.png" alt="Agent Factory demo: a pixel-art building with a CEO office, project floors and Claude Code agents working at their desks" width="95%"/></a>
</p>

> **[Agent Pay Guard](https://github.com/Mednj/agent-pay-guard)**
>
> Controls an AI agent’s purchases using your approved budget. You approve a maximum, and Java payment rules check the request. **Demonstration with test money.**
>
> [🎮 Try the demo](https://www.mohamednaja.com/#guard-demo) · [💻 View the code](https://github.com/Mednj/agent-pay-guard)

<p align="center">
  <a href="https://github.com/Mednj/agent-pay-guard"><img src="assets/agent-pay-guard-architecture.webp" alt="Agent Pay Guard architecture: an untrusted AI agent proposes through an MCP server, the user approves a maximum, the Payment Guard authorizes, and the payment switch pays through a sandbox or simulated card host" width="90%"/></a>
</p>

> **[Incident Platform](https://github.com/Mednj/incident-platform-AI)**
>
> Groups application errors into incidents so developers can investigate failures in one dashboard.
>
> [🖥️ Try the demo](https://incident-platform-ai.vercel.app/) · [💻 View the code](https://github.com/Mednj/incident-platform-AI)

<p align="center">
  <a href="https://github.com/Mednj/incident-platform-AI"><img src="https://raw.githubusercontent.com/Mednj/personal-portfolio-naja-mohamed/main/src/assets/incident-incidents-1200.webp" alt="Incident Platform dashboard showing grouped incidents and their investigation details" width="85%"/></a>
</p>

> **[JobWatcher](https://github.com/Mednj/job-watcher)**
>
> Finds matching job offers on selected French job sites and sends alerts to your Telegram.
>
> [⚡ Open the app](https://job-watcher.yndevs.com/) · [💻 View the code](https://github.com/Mednj/job-watcher)

<p align="center">
  <a href="https://github.com/Mednj/job-watcher#end-to-end-architecture"><img src="assets/jobwatcher-end-to-end.webp" alt="JobWatcher end-to-end architecture: scanning, matching, queued alerts, monitoring, paging, AI diagnosis, application replies, MCP and deployment" width="90%"/></a>
</p>

---

<details>
<summary><strong>🧩 More projects and integrations</strong></summary>

> **[Deals Watcher](https://github.com/Mednj/deals-watcher)**
>
> Finds products within your budget on selected shopping sites and sends matching deals to Telegram.

> **[Job Watcher MCP server](https://github.com/Mednj/mcp-integration-for-job-application)**
>
> Ask Claude about your JobWatcher offers and app health. The integration gives it read-only access, locally or remotely.

<p align="center">
  <a href="https://github.com/Mednj/mcp-integration-for-job-application"><img src="assets/jobwatcher-deployment.webp" alt="Job Watcher MCP architecture: Claude connects locally or remotely to the self-hosted JobWatcher application" width="85%"/></a>
</p>

> **[Gmail to Job Watcher with n8n](https://github.com/Mednj/n8n-gmail-job-watcher)**
>
> Helps keep your JobWatcher application tracker up to date from recruiters’ email replies. Clear rejections update automatically; interviews, offers and doubtful cases go to Telegram for your review.

<p align="center">
  <a href="https://github.com/Mednj/n8n-gmail-job-watcher#how-it-works"><img src="assets/n8n-replies-workflow.webp" alt="n8n workflow: Gmail replies are classified, matched with tracked applications, then update the status or ask on Telegram" width="85%"/></a>
</p>

> **In progress · [TechPulse FR](https://github.com/Mednj/techpulse-fr)**
>
> An in-progress project for exploring hiring trends, skills and salaries in French tech job offers.

<p align="center">
  <a href="https://github.com/Mednj/techpulse-fr"><img src="https://raw.githubusercontent.com/Mednj/techpulse-fr/main/docs/images/architecture-status.png" alt="TechPulse FR architecture and build status: sources, ingestion, transformation, publishing and consumers" width="85%"/></a>
</p>

</details>

<details>
<summary><strong>💳 Banking experience at HPS</strong></summary>

Client programmes delivered as an **HPS engineer**:

- 🏦 **HSBC UK** · Card transactions into real-time bank monitoring, with Spring Cloud Stream and SASL/Kerberos. Platform scale: **3,000 TPS, 5,000 concurrent users**.
- 🏦 **Thales / ABSA** · Payment-platform migration programme covering **9 services and 2M accounts**: Java 17, Spring Boot, gRPC, Kafka and Kubernetes/Helm.
- 🏦 **Erste Bank** · Oracle GoldenGate CDC → Kafka/Avro integration for business consumers in Hungary and Austria.
- ⛽ **FirstRand Bank** · Fleet-card authorization controls, Java 8 → 17 on JBoss, and on-site production support in South Africa.
- 🛡️ **Fraud prevention** · Contribution to an AI-based fraud detection module.

</details>

<details>
<summary><strong>🧰 Project stacks and additional tools</strong></summary>

| Project | Stack |
|---|---|
| [**Agent Factory**](https://github.com/Mednj/agent-factory) | Node.js · JavaScript · Claude Code · MCP · Git worktrees · GitHub Actions |
| [**Agent Pay Guard**](https://github.com/Mednj/agent-pay-guard) | Java 17 · Python · MCP · ISO 8583 · Stripe sandbox · Ed25519/ECDSA · GitHub Actions |
| [**Incident Platform**](https://github.com/Mednj/incident-platform-AI) | Java 17 · Spring Boot · Kafka · Avro · Schema Registry · PostgreSQL · Angular · Kubernetes |
| [**JobWatcher**](https://github.com/Mednj/job-watcher) | Python · FastAPI · SQLite · Playwright/CDP · Claude API · ntfy · Docker Compose · GitHub Actions |
| [**Deals Watcher**](https://github.com/Mednj/deals-watcher) | Python · FastAPI · Docker · Telegram · MCP |
| [**Job Watcher MCP**](https://github.com/Mednj/mcp-integration-for-job-application) | Python · MCP SDK · OAuth 2.1 · httpx · pytest · Cloudflare |
| [**Gmail to Job Watcher**](https://github.com/Mednj/n8n-gmail-job-watcher) | n8n · JavaScript · Claude API · Gmail · Telegram · Docker |
| [**TechPulse FR**](https://github.com/Mednj/techpulse-fr) | Python · dlt · DuckDB · dbt · Ollama · Dagster · Evidence · Cloudflare |
| [**ISO 8583 Core Banking Simulator**](https://github.com/Mednj/Iso8583CoreBankingSimulator) | Java · Spring Boot · jPOS |

**Also:** Avro · Confluent Schema Registry · gRPC/Protobuf · Helm · Oracle (PL/SQL, GoldenGate CDC) · ISO 8583 · Visa / Mastercard

</details>

---

### 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mednj/Mednj/output/snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mednj/Mednj/output/snake-light.svg"/>
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/Mednj/Mednj/output/snake-dark.svg" width="100%"/>
</picture>

<p align="center"><img src="assets/footer.svg" alt="" width="100%"/></p>
