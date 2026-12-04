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

**Infrastructure as code with cost discipline.**
The infrastructure lives in its own Terragrunt repo with separate non-prod and prod accounts, per-developer sandboxes, remote state with locking, and a scheduled teardown so a demo environment doesn't keep billing. One command brings the whole stack up or down.

## Tech stack

- **Backend:** Python, FastAPI, WebSocket, APScheduler, Pydantic, SQLite and Postgres with pgvector, Redis
- **AI:** Amazon Bedrock, Groq, OpenAI, Gemini, Ollama, tool calling, RAG, embeddings
- **Frontend:** React 18, Vite, streaming UI
- **Cloud and infra:** AWS (EKS, ECR, ALB, IAM/IRSA, Lambda, CloudWatch), Kubernetes, Docker, Terraform, Terragrunt, Kustomize
- **Observability:** Prometheus, Datadog, New Relic, OpenTelemetry (OTLP) ingest
- **CI/CD:** GitHub Actions (lint, test, build, deploy with OIDC), secret scanning

## Status

Opsora is a working platform that I run in a non-production AWS environment and locally against demo targets, a microservices app on Kubernetes and a serverless app on Lambda. It has not been through a production rollout with real customers, and some cost figures are synthetic until a real cloud account is connected.

## Contact

Questions about the project are welcome. Reach me through my GitHub profile: [@yashwanthan00](https://github.com/yashwanthan00).
