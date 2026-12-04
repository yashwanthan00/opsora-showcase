# Opsora

### Your on-call engineer that never sleeps.

Ask your infrastructure questions in plain English. Opsora investigates across Kubernetes, metrics, cloud accounts and CI/CD, explains the root cause, and fixes things, but only after a human approves. It also watches your systems on its own, so problems are found before the pager goes off.

![Opsora JARVIS command center](assets/jarvis.gif)

> *Every recording below was made on Opsora's built-in demo dataset. Panels that show sample data say so in the product. No customer systems are shown.*

---

## The problem

When production breaks, the slow part is rarely the fix. It's the ten browser tabs: metrics in one, logs in another, the deploy history in a third, and someone asking in chat who is on call. Opsora brings all of it into one conversation and one screen.

## See it work

### A command center that tells you what to do next
Five specialist agents each watch a different part of your stack: **Sentinel** (monitoring), **Atlas** (infrastructure), **Aegis** (security), **Medic** (incidents) and **Ledger** (cost). Opsora pulls their findings into one view, points to the likely cause (here, a payment error spike that began right after a deploy), recommends the next step, and shows who is on call and what is waiting for approval.

![JARVIS command center](assets/jarvis.gif)

### Ask anything, get an answer
Plain-English questions about incidents, on-call, runbooks and live infrastructure. Common questions are answered instantly without waiting for a language model, so they keep working even when an AI provider is rate-limited or down.

![Chat](assets/chat.gif)

### From alert to resolved, with the paper trail
Open incidents are tracked, deduplicated and correlated. Resolving one records the time to restore and unlocks a post-mortem and a "recall similar" search over past incidents, so each outage makes the next one faster to solve.

![Incident lifecycle](assets/incident.gif)

### Every engineering metric in one place
DORA metrics, SLAs and error budgets, cloud cost with a forecast and budget tracking, infrastructure drift, vulnerabilities with suggested fixes, runbooks and alert rules.

![Insights](assets/insights.gif)

### Changes need a human, and everything is recorded
Deploys go through approvals with change windows and named approvers. Every action by every user, including the AI agent, lands in an audit log.

![Approvals and audit log](assets/governance.gif)

---

## Why teams would want it

- **Minutes to root cause, not an hour of tab-hopping.** One question reaches Kubernetes, metrics, cloud and CI/CD together.
- **Safe by design.** Nothing that changes infrastructure runs without an explicit "yes". Roles limit who can do what, and every action is audited.
- **Proactive.** A scheduler checks health every minute, catches crash loops, OOM kills and firing alerts, and opens an incident once instead of paging ten times.
- **Meets engineers where they work.** The web app, Slack, Microsoft Teams and Google Chat share one agent.
- **Resilient.** If the main AI provider fails, Opsora falls through a chain of providers down to a rule-based answer instead of going silent.
- **Multi-tenant and multi-cloud.** One deployment serves several teams and projects across AWS, Azure and GCP, including serverless.

## How it works

![Architecture](assets/architecture.svg)

1. A message arrives from the web app or a chat platform and is authenticated.
2. A **tool router** narrows 70 tools down to the few that matter for the request.
3. The **language-model loop** runs those tools, concurrently where it can, then writes the answer.
4. Anything that changes state is **held at the approval gate** until the user confirms.
5. The answer streams back live. Meanwhile the **proactive runtime** keeps watching without a user.

## Built to be trusted

- **Approval is enforced in code, not in the prompt.** A state-changing tool cannot run until the user answers an explicit request with "yes". An old "yes" can never approve a later action.
- **No default credentials.** The superadmin account stays disabled until a password is configured, and a missing signing key produces a random one, never a published constant. Each rule has a test, including one that forges a token with the old default key and checks that it is rejected.
- **Credentials protected at rest and in transit.** Stored cloud credentials are encrypted and never returned by the API. Editing a project keeps its secrets unless you replace them.
- **Keyless cloud access.** In AWS the backend uses IAM roles for service accounts and assumes a **read-only monitoring role** to inspect other accounts, so no long-lived keys are stored. CI deploys use GitHub OIDC instead of access keys.
- **Honest AI.** The system forbids inventing tool output, and tools resolve names or return the real options instead of letting a model guess. Cached answers are never reused for requests that depend on context.
- **Cost control.** A daily token budget stops runaway spend, and infrastructure is torn down on a schedule so a demo environment doesn't keep billing.

## Under the hood

The design choices behind it: what was picked, what it was picked over, and what it costs.

### 1. Approval is a property of the code, not the prompt
- **Decision:** A gated tool cannot run until an explicit confirmation arrives. The check sits at the one place every tool call passes through, a held-back action keeps its exact arguments, and approvals expire after 5 minutes.
- **Instead of:** an instruction in the system prompt to "always ask first", which a model can ignore under unusual wording.
- **Trade-off:** The gate covers infrastructure, deployment, approval and alert-rule changes, not every action. Harmless ones such as switching project are left out on purpose.

### 2. Shared state in Redis, with a fallback to in-process state
- **Decision:** Conversation history, pending approvals, Stop flags, rate limits and WebSocket routing live in Redis, and a leader election makes the scheduler run on one pod only. If Redis is down, each piece falls back to per-process state, so the app degrades instead of failing.
- **Instead of:** sticky sessions or a single worker. A single worker was the interim fix on dev, but it caps scale and doesn't help multi-replica production.
- **Trade-off:** One more dependency, and a quiet failure mode where the app looks healthy while state is no longer shared, so Redis health must be monitored.

### 3. A tool router instead of sending all 70 tools to the model
- **Decision:** For each query the router keeps the top 10 most relevant tools by embedding similarity, plus a small always-on set of read-only tools. Without embeddings it falls back to keyword overlap, and if routing fails it sends the full set.
- **Instead of:** exposing every tool schema on every call, which costs tokens, slows replies and gives the model more wrong tools to pick.
- **Trade-off:** A bad ranking could hide the right tool, so the safety net exists to make sure routing can never leave the model without a way to answer.

### 4. Cheap, deterministic fast paths before the model
- **Decision:** Common commands ("SLA status", "who is on call") match a pattern and call the tool directly, with no model in the loop.
- **Instead of:** sending everything through the model. Fast paths are instant and keep working when the free AI quota runs out.
- **Trade-off:** The patterns need upkeep and must be strict enough not to hijack a real question.

### 5. Every layer degrades instead of failing
- **Decision:** AI providers are tried in order down to a rule-based answer. Embedding providers get a live test call before they are trusted, so a key that is set but out of quota falls through to the next one. Memory recall falls back to keyword search when no embedder works.
- **Instead of:** trusting that a configured key works.
- **Trade-off:** Answer quality varies with whichever layer replied.

### 6. Learning by remembering, not by training
- **Decision:** Resolved incidents, post-mortems and applied fixes are embedded and stored per tenant. On each model turn the closest matches are added to the prompt. In testing, a query about a service collapsing under load recalled an earlier retry-storm incident with no words in common.
- **Instead of:** fine-tuning a model. Recall is cheap, explainable, instantly updatable and keeps each customer's data separate.
- **Trade-off:** Prompt space is limited, and recall quality depends on how well incidents are written up.

### 7. Infrastructure in its own repo, manifests next to the code
- **Decision:** Terraform and Terragrunt (accounts, networking, cluster, IAM) live in a separate repo with separate non-prod and prod accounts and per-developer sandboxes. The Kubernetes manifests ship with the code they deploy.
- **Instead of:** one repo for everything, or a GitOps controller. Infrastructure changes rarely and needs stricter review, while app manifests change with every release.
- **Trade-off:** Two repos to keep in step, for example when the CI trust policy has to match the app repo's identity.

## Tech stack

- **Backend:** Python 3.11, FastAPI, WebSocket, APScheduler, Pydantic, SQLite and Postgres with pgvector, Redis
- **AI:** Amazon Bedrock, Groq, OpenAI, Gemini, Ollama, tool calling, RAG, embeddings
- **Frontend:** React 18, Vite, streaming UI
- **Cloud and infrastructure:** AWS (EKS, ECR, ALB, IAM/IRSA, Lambda, CloudWatch), Kubernetes, Docker, Terraform, Terragrunt, Kustomize
- **Observability:** Prometheus, Datadog, New Relic, OpenTelemetry (OTLP) ingest
- **CI/CD:** GitHub Actions (lint, test, build, deploy with OIDC), secret scanning

By the numbers: 70 agent tools, 15 provider integrations, 5 specialist agents, 3 clouds, about 23,000 lines of Python and 13,000 of React.

## Where it stands

Opsora is a working platform. It runs in a non-production AWS environment and locally against demo targets: a microservices app on Kubernetes and a serverless app on Lambda. It has not yet been rolled out to production customers, and some figures, such as cost, use sample data until a real cloud account is connected.

## What's next

**Proving it works**
- Validate multi-replica behaviour on a real multi-pod cluster. The shared state is verified on a single replica and on two local containers.
- Offline evaluation cases and tool-router recall, run in CI and reported honestly (cases run versus skipped).
- Broader automated tests for the approval gate, role checks and shared state.

**Hardening**
- Require sign-in for the project-setup endpoints and replace passwordless admin names with real accounts.
- Make the superadmin role part of the enforced role set, so the UI and the backend agree.
- Keep project credentials in a secrets manager instead of the application database.
- Scope the CI deploy role down to what the pipeline needs, and run Redis highly available in production.

**Product depth**
- Real deploys from the approvals panel, and real cost data from connected billing.
- Finish the Mattermost adapter, and show which AI model produced each answer.
- Azure and GCP parity for resource listing and deletion.

## Get in touch

The source is private. A live walkthrough is available on request: reach out through my GitHub profile, [@yashwanthan00](https://github.com/yashwanthan00).
