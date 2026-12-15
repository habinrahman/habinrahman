<img src="./profile/banner.svg" alt="Habin Rahman. Reliability is a feature." width="100%"/>

I build production backend platforms — enrollment, outreach, verification — and I am applying that same reliability discipline to agentic systems, where a model plans, calls tools, and carries state across steps.

[Portfolio](https://habin-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/habinrahman/) · [Email](mailto:habin936@gmail.com)

**Live** — [MicroDegree Hub](https://central.microdegree.work/) · [Placement outreach](https://outreach.microdegree.work/) · [Certificate verification](https://certificate.microdegree.in/)

**Open source** — [AI CSV Importer](https://github.com/habinrahman/AI-CSV-IMPORTER) · [RLS Inspector](https://github.com/habinrahman/rls-inspector)

## In production

### [MicroDegree Hub](https://central.microdegree.work/)

Central is the system a live MicroDegree cohort runs on after payment: a student portal, an operations console, and support, in one place. It follows a student from enrollment through sessions, transfers, workshops, resources, and feedback, with the staff assignment and the audit trail kept beside that work.

### [Placement outreach](https://outreach.microdegree.work/)

Follow-up campaigns for placements that stop on their own once a student replies.

### [Certificate verification](https://certificate.microdegree.in/)

Issues a cohort's certificates and lets anyone check one from its QR code.

## Open source

### [AI CSV Importer](https://github.com/habinrahman/AI-CSV-IMPORTER)

Maps any lead export into a fixed CRM schema. 186 tests. Golden-set eval harness. Semantic mapping: values win over headers.

### [RLS Inspector](https://github.com/habinrahman/rls-inspector)

Visual debugger for Supabase row-level security. Six rules, copy-paste SQL fixes, credentials never leave the browser.

## Philosophy

```
Reliability is a feature, not an afterthought.
Idempotency over optimism — every operation assumes it might run twice.
State transitions should be explicit — implicit state is where incidents live.
Automation should be observable, or it isn't trustworthy.
Simplicity scales. Unnecessary complexity doesn't.
```

## Current focus

**Production** — LLM-integrated services, RAG, vector search, tool calling.

**Learning** — LangGraph, Model Context Protocol (MCP), multi-agent orchestration, AI evaluation.

I label these honestly on purpose. Expertise claimed and expertise in progress are not the same thing.

## Tech stack

**Languages** — Python, TypeScript, Java, Elixir, SQL

**Frontend** — Next.js, React, Tailwind CSS

**Backend** — FastAPI, Phoenix, Spring Boot

**Data** — PostgreSQL, Supabase, MySQL

**Models** — OpenAI, Gemini, RAG, pgvector, tool calling

**Infra** — Docker, AWS, DigitalOcean, Kubernetes

## Architecture

How I structure the systems I build — an agent pipeline, a backend service, a workflow engine, and an inference layer.

**Agentic AI application**

```mermaid
flowchart TD
    A[User Request] --> B[Agent Orchestrator]
    B --> C[Planner]
    C --> D[Retriever / RAG]
    C --> E[Tool Calls]
    D --> F[(Vector Store)]
    E --> G[External APIs]
    C --> H[FastAPI Service Layer]
    H --> I[(PostgreSQL)]
    H --> J[Background Workers]
    H --> K[Observability & Logging]
    J --> K
```

**Backend system**

```mermaid
flowchart LR
    Client[Client] --> API[FastAPI / Phoenix Service]
    API --> Auth[Auth & RBAC]
    API --> DB[(PostgreSQL)]
    API --> Cache[(Cache)]
    API --> Queue[Job Queue]
    Queue --> Worker[Background Workers]
    Worker --> DB
    API --> Obs[Logging & Monitoring]
```

**Workflow / automation engine**

```mermaid
flowchart TD
    Trigger[Cron Trigger] --> Sched[Scheduler]
    Sched --> Seq[Sequence Engine]
    Seq --> Send[Delivery Layer]
    Send --> Track[Reply Tracking]
    Track --> Class[Classification]
    Class -->|Positive reply| Suppress[Auto-Suppression]
    Class -->|No reply| Retry[Next Step in Sequence]
    Retry --> Seq
    Track --> Dash[Analytics Dashboard]
```

**Inference / observability pipeline**

```mermaid
flowchart LR
    Req[Inference Request] --> Gateway[Provider Abstraction Layer]
    Gateway --> P1[OpenAI]
    Gateway --> P2[Gemini]
    Gateway --> Stream[Streaming Handler]
    Stream --> Ingest[Ingestion Pipeline]
    Ingest --> TSDB[(Telemetry Store)]
    TSDB --> Dash[Observability Dashboard]
```

## More public work

### [Foundry](https://github.com/habinrahman/Foundry)

Hiring intelligence. Resume analysis, candidate evaluation, adaptive interviews.

### [AI Job Application Tracker](https://github.com/habinrahman/AI-Job-Application-Tracker)

Gmail sync into structured application intelligence. Elixir, Phoenix, PostgreSQL.

### [MyCareer AI](https://github.com/habinrahman/MyCareer-AI)

Resume parsing and retrieval-augmented career guidance. FastAPI and Next.js.

### [Ollive](https://github.com/habinrahman/Ollive-Inference-Platform)

Inference observability. A provider gateway, streaming ingestion, operational dashboards.

Open to roles at the intersection of backend engineering and agentic AI.

## Contribution activity

<div align="center">

<img src="https://raw.githubusercontent.com/habinrahman/habinrahman/output/github-contribution-grid-snake.svg" alt="Contribution graph for the past year, drawn as a snake" width="100%"/>

![GitHub Contributions](./profile/github-stats.svg)

</div>
