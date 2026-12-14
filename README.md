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

> **In progress · [TechPulse FR](https://github.com/Mednj/techpulse-fr)**
> An open data platform that measures the French tech job market from permanent (CDI) job offers: which skills are rising, which companies are hiring, where the jobs are and what they pay. A medallion lakehouse (dlt, DuckDB, dbt) with skill extraction by a local Ollama model, Dagster orchestration and a bilingual FR/EN dashboard, built to run for €0.

<p><b>🗺️ TechPulse FR architecture and build status</b></p>

<a href="https://github.com/Mednj/techpulse-fr"><img src="https://raw.githubusercontent.com/Mednj/techpulse-fr/main/docs/images/architecture-status.png" alt="TechPulse FR architecture: sources, ingestion, dbt transform, publishing and consumers, coloured by build status" width="100%"/></a>

> **New · [Job Watcher MCP server](https://github.com/Mednj/mcp-integration-for-job-application)**
> An [MCP](https://modelcontextprotocol.io) server that lets Claude (Desktop, Code, web or phone) query my Job Watcher app in plain language: today's offers, stats per job board and app health. Read-only tools, a local stdio mode and a remote endpoint behind OAuth 2.1, self-hosted on my home server behind Cloudflare.

<p><b>🗺️ How the MCP server, Claude and Job Watcher fit together</b></p>

```mermaid
flowchart LR
    CD["🖥️ Claude Desktop<br/>Claude Code"] -->|stdio| L["job-watcher-mcp<br/>local"]
    CW["📱 Claude web<br/>& phone"] -->|HTTPS · OAuth 2.1| R["/mcp endpoint<br/>remote"]
    L -->|read-only REST| JW
    R -->|in-process| JW
    subgraph HS ["🏠 Home server · Docker Compose · Cloudflare"]
      JW["Job Watcher<br/>FastAPI"] --- DB[("SQLite")]
      JW --- SC["🔎 Scanner"]
    end
    SC -->|scans| B["🌐 Job boards<br/>LinkedIn · HelloWork<br/>WTTJ · France Travail"]
    JW -->|new offers| T["💬 Telegram alerts"]
    classDef claude fill:#d97757,stroke:#d97757,color:#fff
    classDef mcp fill:#ff6a1a,stroke:#ff6a1a,color:#fff
    classDef app fill:#111827,stroke:#ffb020,color:#ffb020
    classDef tg fill:#229ED9,stroke:#229ED9,color:#fff
    classDef ext fill:#7c3aed,stroke:#7c3aed,color:#fff
    class CD,CW claude
    class L,R mcp
    class JW,SC,DB app
    class T tg
    class B ext
```

| Project | What it does | Stack |
|---|---|---|
| [**TechPulse FR**](https://github.com/Mednj/techpulse-fr) | Open data platform for the French tech job market: skill trends, hiring companies, regions and pay from CDI offers, with tested data and a public FR/EN dashboard | Python · dlt · DuckDB · dbt · Ollama · Dagster · Evidence · Cloudflare · GitHub Actions |
| [**Job Watcher MCP**](https://github.com/Mednj/mcp-integration-for-job-application) | MCP server giving AI agents read-only access to Job Watcher: offer search, stats, saved searches and health checks, usable locally or remotely | Python · MCP SDK · OAuth 2.1 · httpx · pytest · GitHub Actions · Cloudflare |
| [**Incident Platform AI**](https://github.com/Mednj/incident-platform-AI) | Distributed platform that ingests production logs, groups failures into incidents and offers an AI-assisted investigation workspace | Java 17 · Spring Boot · Kafka · Avro · Schema Registry · PostgreSQL · Angular · Kubernetes |
| [**JobWatcher**](https://github.com/Mednj/job-watcher) | Self-hosted job-alert platform for the French market, with a dashboard and per-user Telegram delivery | Python · FastAPI · SQLite · Docker Compose · GitHub Actions |
| [**ISO 8583 Core Banking Simulator**](https://github.com/Mednj/Iso8583CoreBankingSimulator) | Simulates a core banking host that processes ISO 8583 card messages | Java · Spring Boot · jPOS |

---

### 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mednj/Mednj/output/snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mednj/Mednj/output/snake-light.svg"/>
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/Mednj/Mednj/output/snake-dark.svg" width="100%"/>
</picture>

<p align="center"><img src="assets/footer.svg" alt="" width="100%"/></p>
