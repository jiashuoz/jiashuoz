# Hi, I'm Josh Zhang 👋

<img align="right" src="./assets/token-canopy.svg" alt="Token Canopy" width="56" />

I founded **[Token Canopy](https://www.tokencanopy.com)**. I build tools that let AI agents send email, share files, and ask people for approval before they act.

I spent over five years at **Google**, most recently as a **Senior Software Engineer**, building distributed data systems, cloud orchestration tools, and AI agents for data engineering. I'm the first author of an [EMNLP 2026 paper on email security for AI agents](https://aclanthology.org/2026.emnlp-demos.19/).

[Website](https://joshz.ai) · [LinkedIn](https://www.linkedin.com/in/josh-zhang) · [X](https://x.com/joshzjs) · [Sponsor](https://github.com/sponsors/jiashuoz)

## What I'm building

### [e2a](https://github.com/tokencanopy/e2a) · Email for AI agents

[![GitHub stars](https://img.shields.io/github/stars/tokencanopy/e2a?style=flat-square&label=GitHub%20stars)](https://github.com/tokencanopy/e2a/stargazers)

I built this open-source gateway in Go and PostgreSQL. **Human review is part of the API.** For example, you can let an agent read messages from trusted senders while holding its outgoing replies for approval.

- Configure inbound and outbound policies independently for each agent.
- Queue mail durably before acknowledging SMTP receipt, deduplicate retries, and publish events through a transactional outbox.
- Connect through REST, MCP, the CLI, or the Python and TypeScript SDKs.

[Try e2a](https://e2a.dev) · [Source](https://github.com/tokencanopy/e2a) · [Example agents](https://github.com/tokencanopy/e2a-runbooks)

### [AgentDrive](https://github.com/tokencanopy/agentdrive) · Versioned storage for AI agents

Agents can save work, share a rendered preview, and pick up where another agent left off.

- Immutable versions and optimistic concurrency control prevent one agent from silently overwriting another's changes.
- Role-based permissions control who can view, edit, or manage files. MCP clients connect through OAuth.
- Untrusted previews run in a sandbox on a separate domain so the browser keeps workspace session cookies out of preview requests.

[Watch the launch video hosted on AgentDrive](https://share.tokencanopy.com/a/art_05be484ad8c6d48e/) · [Source](https://github.com/tokencanopy/agentdrive) · [SDKs](https://github.com/tokencanopy/agentdrive-sdk)

## Research

**[e2a: A Secure Agent-Native Email Gateway with Phishing and Prompt-Injection Defense](https://aclanthology.org/2026.emnlp-demos.19/)**<br />
**Josh Zhang**, Hongyuan Jia, Xueyan Zhang, Hanzhi Tan, Jingzhuo Hu<br />
*EMNLP 2026 System Demonstrations*

An email can hide instructions in HTML that a plain-text parser skips. We tested the same prompt injection across eight email formats and hiding places. Every detector performed worse when the parser prioritized plain text. Our results show why an email gateway should combine structure-aware parsing, sender authentication, and LLM screening.

[Paper PDF](https://aclanthology.org/2026.emnlp-demos.19.pdf) · [Benchmark and evaluation code](https://github.com/tokencanopy/e2a-bench) · [Live system](https://e2a.dev)

## Other open-source projects

- **[AMP](https://github.com/tokencanopy/amp)** brings coding agents into live Google Meet, Zoom, and Teams calls.
- **[Project Rainier](https://github.com/tokencanopy/rainier)** runs coding agents in persistent terminal sessions in your own cloud.
- **[Agent Profile](https://github.com/agent-profile/agent-profile-spec)** defines a portable format for agent identities and plugins.

## Earlier work

**Google · Senior Software Engineer · 2020–2026**

- **Data infrastructure.** I led the design of event-level observability for distributed data pipelines. We used in-memory buffering, sharding, indexing, and compaction to handle high event volumes.
- **Data engineering agent.** I built a multi-agent system that won first place in a Google hackathon, then grew the project into a funded initiative with a dedicated team.
- **[Cloud Workflows](https://cloud.google.com/workflows/docs).** I built parts of the language parser, compiler, and execution engine and led the launch of Google Cloud API connectors.

**Resolve AI.** I worked with enterprise customers on the Forward Deployed Engineering (FDE) team.

**[Stanford ADRC’s SPHERE Research Data Hub](https://adrc-sphere.stanford.edu/).** I built a reusable agent interface for the research portal with Prof. Zihuai He.

## Systems expertise

- **Compute and storage.** I've worked with Borg, Colossus, distributed tracing, and high-throughput storage systems at Google.
- **Databases.** My experience spans distributed SQL and analytics with F1, Napa, Spanner, and BigQuery, as well as PostgreSQL and DuckDB.
- **Distributed systems.** Designed systems using durable queues, transactional outboxes, idempotent APIs, optimistic concurrency control, and distributed tracing. Familiar with replication, partitioning, consistent hashing, and consensus protocols including Raft and Paxos.

## Education

- **Princeton University** · M.S.E. in Computer Science
- **University of Washington** · B.S. in Electrical Engineering

<details>
<summary>Languages, infrastructure, and tools</summary>

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)

![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white) ![Spanner](https://img.shields.io/badge/Spanner-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

</details>
