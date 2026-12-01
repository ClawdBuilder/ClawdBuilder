# Hi, I'm Mriganka 👋

**Backend & Applied AI Engineer** · Kolkata, India (Open to relocation)

4 years building and operating resilient **Java/Spring Boot** microservices for **Vonage's** global telecom billing and provisioning platform — and building **zero-trust governance and MCP infrastructure** so engineering teams can ship faster with AI coding agents.

<p>
  <a href="https://clawdbuilder.github.io"><img src="https://img.shields.io/badge/Portfolio-clawdbuilder.github.io-1F3A5F?style=flat-square" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/dev-mriganka"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:mrigankamondal10@gmail.com"><img src="https://img.shields.io/badge/Email-1F3A5F?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/ClawdBuilder/jig-next"><img src="https://img.shields.io/badge/Flagship_OSS-Jig_MCP_Gateway-181717?style=flat-square&logo=github&logoColor=white" alt="Jig MCP Gateway" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/MCP-111827?style=flat-square" alt="MCP" />
  <img src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
</p>

---

## Start Here — The Jig Ecosystem

> *"A coding agent with raw shell access and production credentials is an outage waiting to happen. Safety has to live beneath the model, not inside a prompt."*

| Repo | What It Does | Stack |
| :--- | :--- | :--- |
| **[jig-next](https://github.com/ClawdBuilder/jig-next)** *(Flagship)* | Agent-agnostic **policy engine, OS sandbox, and MCP gateway** — fail-closed safety floor, SHA-256-fingerprinted diff approvals, secrets by reference, PII masking, commit-pinned push/PR gates, and OpenTelemetry audit logs (`jig lens`). | TypeScript · Node.js · MCP · OTel |
| **[jig-bedrock](https://github.com/ClawdBuilder/jig-bedrock)** | AWS Bedrock provider layer with tagged inference-profile discovery, cache-friendly routing, SSO recovery, and live session budget telemetry. | TypeScript · AWS Bedrock · Claude |
| **[jig-herdr](https://github.com/ClawdBuilder/jig-herdr)** | Read-only workbench panels for agent worktrees, diffs, PRs, and CI status — strictly separated from approval authority. | JavaScript · DevTools |

### How Every Tool Call Runs Through Jig

```mermaid
flowchart LR
    Agent["AI Coding Agent"] --> Hook["Stateless Policy Hook"]
    Agent --> Gateway["Jig MCP Gateway"]
    Hook --> Policy[("jig.json · Policy-as-Code")]
    Gateway --> Policy
    Hook --> Sandbox["OS Sandbox (Fail-Closed)"]
    Gateway --> Approve["SHA-256 Diff Approval"]
    Approve --> Connectors["GitHub/GitLab · Jira · Logs · Pinned MCP"]
    Gateway --> Audit["OpenTelemetry Audit (jig lens)"]
```

---

<table>
<tr>
<td valign="top" width="50%">

### Production Systems (Vonage)

- **Event-Driven Workflows:** Replaced manual voice cancellations with an idempotent 7-step state machine (Spring Boot, MongoDB, AWS SQS, DLQs, CronJob recovery).
- **Caching & Scale (`N → 1`):** Collapsed up to 1,600 per-location catalog builds into 1 per parent account via Redis/MongoDB + Redisson distributed locks, stopping 60s 504 timeouts.
- **Zero-Loss Messaging & Concurrency:** Fixed silent SQS message loss (delete-after-success, heartbeats, FIFO fallback) and eliminated JVM thread-permit leaks in Zuora batch jobs.
- **Latency & Security:** Cut a P1 MongoDB query from ~60s to 5–7 ms; hardened fail-closed authorization across 5 microservices + HMAC carrier auth.
- **Production Forensics:** 300+ production incidents resolved (7 P1, 17 P2), 48 engineering root-cause tickets filed, plus Python reconciliation tools.

</td>
<td valign="top" width="50%">

### Production Agentic Engineering

- **Guarded Bedrock Agent:** Built an internal Claude/TypeScript workflow on AWS Bedrock used across 70+ tickets with masked read-only prod access, human-in-the-loop writes, subagent budgets, and non-retried uncertain mutations.
- **Prompt-Cache Economics:** Replayed real agent sessions to prove 1-hour caching cost +7% more, calibrated 5-minute warming to a 73% return rate, and cut modelled LLM spend 18%.
- **Empirical Evals:** Hand-labelled real-ticket evals exposed 45.5% noise in ticket memory, leading to disabling it by default rather than shipping silent context rot.
- **2026 Focus:** Agent governance & identity (MCP, OAuth2/RBAC), LLM spend/rate-limit gateways, eval harnesses, and Java 25 / Kafka / S3 platform libraries.

</td>
</tr>
</table>
