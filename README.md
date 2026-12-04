# Opsora

**AI-powered operations in one conversation.** Opsora is a multi-tenant AI DevOps assistant. An engineer describes a problem in plain English ("why is the payment service failing?", "scale up auth", "show cloud costs"). Opsora investigates across Kubernetes, metrics, cloud accounts and CI/CD, and answers like a senior SRE. It also watches your systems on its own and opens incidents before anyone asks.

![Opsora](assets/opsora-demo.gif)

> **About this repository.** This is a showcase: a write-up of what I designed and built. The source code lives in private repositories, and I am glad to walk through it in an interview or screen-share.

---

## At a glance

| | |
|---|---|
| **Built** | May to Nov 2026, with 230+ commits and 80+ pull requests on a branch → PR → merge workflow |
| **Backend** | Python 3.11 / FastAPI, about 23k lines, 70 agent tools across 15 providers |
| **Frontend** | React 18 + Vite, about 13k lines, streaming chat, live health dashboard, incident and approval panels |
| **Infrastructure** | AWS (EKS, Bedrock, ECR, ALB, ElastiCache), Terraform + Terragrunt, GitHub Actions with OIDC |
| **Role** | Lead developer: product design, backend, frontend, cloud infrastructure, CI/CD |

## What it does

- **Natural-language operations.** The agent picks tools, runs them, and combines the results into a root-cause answer. Tokens and tool calls stream live to the browser.
- **Proactive monitoring.** A scheduler checks anomalies every 60 seconds, and watchers catch crash loops, OOM kills and firing alerts. Incidents are deduplicated, correlated and auto-resolved.
- **Safe by design.** Every state-changing action goes through an approval gate and is written to an audit log. Roles limit who can run what.
- **Multi-cloud and serverless.** AWS, Azure and GCP, plus AWS Lambda health (errors, throttles, latency), all from chat.
- **Specialist agents.** Sentinel (monitoring), Atlas (infrastructure), Aegis (security), Medic (reliability and incidents) and Ledger (cost) each watch their own area and suggest fixes.
- **Knowledge.** A RAG knowledge base (pgvector hybrid search with citations), plus generated post-mortems and runbooks.
- **Works where teams work.** Web app, Slack, Microsoft Teams and Google Chat share the same agent.

## Architecture

![Architecture](assets/architecture.svg)

1. A message arrives from the web app or a chat adapter and is authenticated.
2. A **tool router** narrows the 70 tools down to the ones relevant to the request.
3. The **LLM tool-calling loop** runs the tools, concurrently where it can, then writes the answer.
4. Any tool that changes state is **held at the approval gate** until the user confirms.
5. The answer streams back over WebSocket. Meanwhile the **proactive runtime** keeps running without a user.

## Engineering highlights

These are the problems I found hard, and what I did about them.

**An approval gate enforced in code, not in the prompt.**
At first, "ask for confirmation" lived only in the system prompt, which a model can ignore. I moved the check into the single place every tool call passes through. A held-back action keeps its exact arguments, and a plain "yes" runs that action and reports the real result. A bare "yes" is routed on the previous request, not on the word itself.

**Finding the real cause of "random" chat failures.**
Streams were lost, approvals forgotten and Stop was ignored. The cause was not the model. The service ran multiple worker processes while all runtime state lived in process memory, so requests landed on a different process each time. I fixed the cause by moving shared state to **Redis**: pub/sub for WebSocket delivery, pending approvals and conversation state, and **leader election** so each scheduled job runs once. I checked it on a two-container local setup.

**Keeping LLMs honest.**
One model invented CloudWatch log lines instead of calling the tool when it lacked an exact function name. I fixed it in two places: the tool now resolves bare names and returns the real log groups when it finds nothing, and the system prompt forbids fabrication. I also learned to test tool paths for confabulation, not only for correct answers.

**LLM resilience and cost control.**
Providers are tried in order (Bedrock, Groq, OpenAI, Gemini, Ollama, then a rule-based fallback). A daily token budget stops runaway spend, and cached answers are never reused for requests that depend on context.

**Keyless cloud access.**
In AWS the backend uses IAM roles for service accounts and assumes a separate **read-only monitoring role** to inspect other accounts, so no long-lived keys are stored. CI deploys use GitHub OIDC instead of access keys. A trust-policy mismatch here cost me a debugging session, and CloudTrail was what showed the cause.

**No default credentials.**
A security review of my own work found that the superadmin password and the login-token signing key had built-in defaults, which meant a deployment that forgot to set them was open. I removed both: the superadmin account is now disabled until a password is configured, and a missing signing key gives a random one instead of a published constant. Stored cloud credentials are encrypted at rest and masked in the API, edits keep a secret unless you replace it, and the infrastructure code generates all three values per environment. Each rule has a test, including one that forges a token with the old default key and checks it is rejected.

**Infrastructure as code with cost discipline.**
The infrastructure lives in its own Terragrunt repo with separate non-prod and prod accounts, per-developer sandboxes, remote state with locking, and a scheduled teardown so a demo environment doesn't keep billing. One command brings the whole stack up or down.

## Design decisions

The choices I'd defend in a design review: what I picked, what I picked it over, and what it costs.

### 1. Approval is a property of the code, not the prompt
- **Decision:** A gated tool cannot run until the user answers an explicit confirmation request with "yes". The check sits at the one place every tool call passes through. Any other message, including "no", discards the pending request, so an old "yes" can never approve a later action. Approvals expire after 5 minutes.
- **Instead of:** telling the model in the system prompt to "always ask first". That worked in demos and failed under unusual wording.
- **Trade-off:** The gate covers infrastructure, deployment, approval and alert-rule changes. It does not cover every action; harmless ones such as switching project or saving a runbook are left out on purpose.

### 2. Shared state in Redis, with a fallback to in-process state
- **Decision:** Conversation history, pending approvals, Stop flags, rate limits and WebSocket routing live in Redis, and a leader election makes the scheduler run on one pod only. If Redis is unset or down, each piece falls back to per-process state, so the app degrades instead of failing. A short back-off stops a dead Redis from slowing every request.
- **Instead of:** sticky sessions at the load balancer, or running a single worker. Single worker was my interim fix on dev, but it caps scale and doesn't help multi-replica production.
- **Trade-off:** One more dependency to run. The fallback is also a quiet failure mode, because the app can look healthy while state is no longer shared, so Redis health needs to be monitored.

### 3. A tool router instead of sending all 70 tools to the model
- **Decision:** For each query the router keeps the top 10 most relevant tools by embedding similarity, plus a small always-on set of read-only tools (pods, alerts, health, metrics, events, incidents). If embeddings are unavailable it falls back to keyword overlap, and if routing fails at all it sends the full set.
- **Instead of:** exposing every tool schema on every call. That costs tokens, slows replies and gives the model more wrong tools to pick.
- **Trade-off:** A bad ranking could hide the right tool. The always-on set and the fall-back-to-everything rule are there so routing can never leave the model without a way to answer. Measuring recall of the router is on the roadmap.

### 4. Cheap, deterministic fast paths before the LLM
- **Decision:** Common commands ("SLA status", "who is on call") match a pattern and call the tool directly, with no model in the loop. Everything else goes to the LLM tool loop.
- **Instead of:** sending everything through the model. Fast paths are instant and keep working when the free LLM quota runs out.
- **Trade-off:** The patterns need upkeep, and they must be strict enough not to hijack a real question.

### 5. Every layer degrades instead of failing
- **Decision:** LLM providers are tried in order down to a rule-based answer. Embedding providers are checked with a live test call before being trusted, so a key that is set but out of quota falls through to the next one. Memory recall falls back to keyword search when no embedder works.
- **Instead of:** trusting that a configured key works. Several real outages looked like "the assistant says it couldn't process that", and this design turns them into slightly worse answers.
- **Trade-off:** Quality varies with whichever layer answered, so the response should say which provider was used. That is on the roadmap.

### 6. "Learning" by remembering, not by training
- **Decision:** Resolved incidents, post-mortems and applied fixes are embedded and stored per tenant. On each LLM turn the top matches are added to the prompt. In testing, a query about a service collapsing under load recalled an earlier retry-storm incident with no words in common.
- **Instead of:** fine-tuning a model. Recall is cheap, explainable, immediately updatable and keeps each customer's data separate.
- **Trade-off:** Prompt space is limited, and recall quality depends on how well incidents are written up.

### 7. Infrastructure in its own repo, manifests next to the code
- **Decision:** Terraform and Terragrunt (accounts, networking, cluster, IAM) are in a separate repo with separate non-prod and prod accounts. The Kubernetes manifests stay in the app repo and ship with the code they deploy.
- **Instead of:** one repo for everything, or a GitOps controller. Infrastructure changes rarely and needs a stricter review. App manifests change with every release.
- **Trade-off:** Two repos to keep in step, for example when the CI trust policy in the infra repo has to match the app repo's identity. I'd adopt a GitOps controller only if the number of environments grows.

## Tech stack

- **Backend:** Python, FastAPI, WebSocket, APScheduler, Pydantic, SQLite and Postgres with pgvector, Redis
- **AI:** Amazon Bedrock, Groq, OpenAI, Gemini, Ollama, tool calling, RAG, embeddings
- **Frontend:** React 18, Vite, streaming UI
- **Cloud and infra:** AWS (EKS, ECR, ALB, IAM/IRSA, Lambda, CloudWatch), Kubernetes, Docker, Terraform, Terragrunt, Kustomize
- **Observability:** Prometheus, Datadog, New Relic, OpenTelemetry (OTLP) ingest
- **CI/CD:** GitHub Actions (lint, test, build, deploy with OIDC), secret scanning

## Status

Opsora is a working platform that I run in a non-production AWS environment and locally against demo targets, a microservices app on Kubernetes and a serverless app on Lambda. It has not been through a production rollout with real customers, and some cost figures are synthetic until a real cloud account is connected.

## Roadmap

What I would do next, in order. These are real gaps, not wishes.

**Next: proving it works**
- **Validate multi-replica behaviour** on a real multi-pod cluster. The Redis shared state is verified on a single-replica environment and on two local containers, and the multi-pod test is still to do.
- **Measure, don't assert.** Offline evaluation cases with pass rates, and tool-router recall before and after changes, run in CI with results reported honestly (cases run versus cases skipped).
- **More automated tests** for the approval gate, role checks and shared state. Coverage today is thin for a system that can change infrastructure.

**Then: hardening**
- **Authenticate the onboarding API and replace passwordless admin names.** Project setup endpoints should require a signed-in admin, and admin rights should come from real accounts rather than usernames typed at login.
- **Role model.** Make the superadmin role part of the enforced role set, so the UI and the backend agree.
- **Secrets manager for project credentials.** Stored credentials are encrypted at rest and never returned by the API. Next step is to keep them in a secrets manager instead of the application database.
- **Least privilege in CI.** The deploy role currently has broad cluster-admin and should be scoped down to what the pipeline needs.
- **Highly available Redis** in production, replacing the single node.

**Later: product depth**
- **Real deploys from the approvals panel.** Approving a deploy today records the decision, and the "Deploy now" action is not yet wired to a pipeline.
- **Real cost data.** Cost figures use synthetic data until a cloud account is connected, so connect real billing.
- **Chat adapters.** Finish the Mattermost adapter, which is a stub, and add provider name to each answer so users know which model replied.
- **Azure and GCP parity** for resource listing and deletion.

## Contact

Questions about the project are welcome. Reach me through my GitHub profile: [@yashwanthan00](https://github.com/yashwanthan00).
