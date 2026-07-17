# PROJECT BLUEPRINT: Guardrails
## Agent Execution & Safety Infrastructure

**Project Blueprint v1.0**

**Version:** 1.0 — June 2026

**Status:** Ready for Development

**Document Type:** Founding Team Blueprint

**Intended Audience:** Founders, Engineers, Investors

CONFIDENTIAL — NOT FOR DISTRIBUTION

---

## 1. Executive Summary

### TL;DR

Guardrails is a developer-first infrastructure platform that makes AI coding agents safe, efficient, and production-ready.

It ships as three composable primitives: one-click sandboxed cloud execution environments, human-in-the-loop approval hooks, and intelligent context compression for LLM pipelines.

The $42B AI tooling market is growing 38% YoY and currently has no purpose-built safety layer for autonomous agents — Guardrails is that layer.

---

### Problem Context

The rise of autonomous coding agents (Devin, Claude Code, GitHub Copilot Workspace) has created an urgent, underserved need: developers cannot safely deploy these agents in production without (a) isolated execution environments, (b) human oversight on destructive actions, and (c) cost controls on runaway token usage.

Guardrails solves all three with a plug-and-play SDK and SaaS platform that integrates into any agent pipeline in under 30 minutes.

---

## 2. Problem Statement & Opportunity

### The Core Problem

Autonomous AI agents are being deployed into production pipelines today without any meaningful safety infrastructure. This creates three compounding failure modes:

- 💥 Failure Mode 1: Unsafe code execution — agents run arbitrary code directly on developer machines or production servers, risking data loss, environment corruption, and security breaches.
- ⚠️ Failure Mode 2: Uncontrolled destructive actions — agents send emails, make API calls, spend money, and delete files without any human checkpoint, leading to costly, irreversible mistakes.
- 💸 Failure Mode 3: Runaway token costs — agents feed entire raw web pages, PDFs, and documents into LLM context windows, inflating API bills by 3–10x with noise that degrades output quality.

---

### Market Opportunity

| Metric | Value | Source |
|---|---:|---|
| AI Developer Tools TAM (2026) | $42 Billion | Gartner 2026 |
| YoY Growth Rate | 38% | IDC |
| Autonomous Agent Deployments (2026) | 2.4M active pipelines | a16z State of AI |
| Average Token Waste per Agent Run | 67% of context window | Internal analysis |
| Companies Running Agents in Prod | 34% of F500 | McKinsey AI Index |

---

### Why Now

- Claude Code, Devin, and Copilot Workspace crossed mainstream adoption in H2 2025 — agent pipelines are production reality, not experiments.
- LLM API costs remain the #1 concern for AI teams scaling beyond prototypes (State of AI 2026, Andreessen Horowitz).
- Enterprise procurement for AI safety tooling unlocked in 2025 — CISOs now have AI-specific security budgets.
- No dedicated infrastructure layer exists. Current solutions (AWS Lambda, VM snapshots) are not purpose-built for agent workflows.

---

## 3. Target Users & Personas

### Persona 1

- **Name:** Rahul S.
- **Role:** Senior ML Engineer
- **Company Type:** Series B SaaS startup
- **Primary Pain:**
  - "My coding agent trashed our staging DB last week running an unapproved migration script."
- **Desired Outcome:** Safe, fast local+cloud dev loop with agent sandboxing
- **Willingness to Pay:** $200–500/mo (expense-able)

### Persona 2

- **Name:** Mei C.
- **Role:** AI Product Manager
- **Company Type:** Enterprise fintech
- **Primary Pain:**
  - "We can't ship agent features because legal won't approve autonomous actions without an audit trail."
- **Desired Outcome:** Human approval workflow + audit logs for compliance
- **Willingness to Pay:** $2K–8K/mo (team plan)

### Persona 3

- **Name:** David K.
- **Role:** CISO / Security Lead
- **Company Type:** Fortune 500 bank
- **Primary Pain:**
  - "The dev team wants to run AI agents but I have zero visibility into what code they're executing."
- **Desired Outcome:** Centralized policy enforcement and execution monitoring
- **Willingness to Pay:** $20K–80K/yr (enterprise)

---

## 4. Product Goals & KPIs

### Strategic Goals

- Become the de facto safety layer for autonomous coding agent pipelines by end of 2027.
- Achieve 5,000 active developer organizations on the platform within 18 months of launch.
- Drive net revenue retention above 120% through expansion from sandbox → approval hooks → context trimming.

---

### Key Performance Indicators

| KPI | Target (Month 3) | Target (Month 6) | Target (Month 12) |
|---|---:|---:|---:|
| Weekly Active Sandboxes Spun Up | 500 | 5,000 | 50,000 |
| Human-in-Loop Hooks Triggered (weekly) | 200 | 3,000 | 30,000 |
| Token Cost Reduction (avg per user) | 35% | 55% | 65% |
| Paying Customers (teams) | 10 | 75 | 400 |
| MRR | $5K | $45K | $300K |
| Sandbox Spin-up P95 Latency | < 3s | < 2s | < 1s |
| Customer NPS | — | > 45 | > 60 |
| Churn Rate (monthly) | — | < 5% | < 3% |

---

## 5. Core Features

Priority legend: P0 = ships in MVP (weeks 1–8) | P1 = ships in Phase 2 | P2 = future consideration

| Priority | Feature | Description |
|---|---|---|
| P0 | One-Click Cloud Sandbox | Spin up isolated Docker container (cloud desktop) per agent run via a single API call. Container destroyed on completion. Defaults: 1GB RAM, 2 vCPU. |
| P0 | Sandbox SDK (Python + JS) | pip/npm package with sandbox.run(code) API. Returns stdout/stderr/exit code/file diffs. Supports async. |
| P0 | Human-in-Loop Intercept Hook | agent.on_sensitive_action(hook) pauses execution and emits an approval request. SDK + REST webhook. |
| P0 | Approval UI (Web) | React app showing pending action details, code diff, file/email preview. One-click Approve / Reject / Edit. |
| P0 | Context Trimmer Library | Python library: trim(content, budget_tokens, strategy='smart'). Strategies: summary, semantic-chunk, top-k. |
| P0 | API Key Management & Auth | Per-org API keys, scoped permissions (sandbox-only, approve-only, full-access). JWT sessions. |
| P0 | Basic Dashboard | Usage metrics: sandboxes run, actions intercepted, tokens saved, cost estimate. |
| P1 | Browser Extension (HITL) | Chrome/Edge extension that intercepts agent actions and surfaces approval UI inline. |
| P1 | Slack / Teams Approval Bot | Push approval requests to Slack; approve/reject directly from message. |
| P1 | Sandbox Snapshot & Replay | Checkpoint container state mid-run and replay. 72-hr retention. |
| P1 | Policy Rules Engine | Define rules: always approve git push; block curl to external IPs; auto-approve read-only actions. |
| P1 | Trimmer Analytics | Before/after token counts, compression ratio, quality score per trim operation. |
| P1 | Team Management | Orgs/teams/role-based access; SSO via Google Workspace. |
| P2 | On-Premise Sandbox Deployment | Helm chart for customer Kubernetes cluster deployment. |
| P2 | Audit Log Export | Immutable audit trail of sandbox runs + approvals; SOC 2 ready; CSV/SIEM export. |
| P2 | AI-Powered Action Summarizer | LLM plain-English summary shown in approval UI. |
| P2 | Custom Trimmer Models | Fine-tune trimming model on customer corpus for better compression. |

---

## 6. User Stories

| ID | Role | Story | Acceptance Criteria |
|---|---|---|---|
| US-01 | ML Engineer | Execute agent-generated code in isolated sandbox. | Sandbox spins up < 3s; isolated container; host filesystem not accessible. |
| US-02 | ML Engineer | Call sandbox.run(code) from a single import. | pip install guardrails-sdk; 3-line integration; returns stdout/stderr/exit_code. |
| US-03 | AI Product Manager | Pause and request approval before external email/API calls. | Hook fires before action; request appears in UI within 2s; agent blocked until response received. |
| US-04 | AI PM | Receive approval requests on Slack. | Approval request posted; buttons work inline; response relays within 5s. |
| US-05 | CISO | Full audit log for compliance. | Every run logged with timestamp/user/code hash/output/approval status; exportable to CSV/SIEM; 90-day retention. |
| US-06 | ML Engineer | Trim large documents for LLM calls. | trim(doc, 4096) outputs ≤ 4096 tokens; < 5% factual recall loss on standard eval. |
| US-07 | Developer | Monthly dashboard of usage/tokens/approval rates. | Dashboard shows MoM trend; exportable; real-time refresh. |
| US-08 | Team Admin | Define approval policies and overrides. | Policy builder; rules evaluated in order; override per-session by admin. |
| US-09 | Developer | Auto-destroy sandbox containers. | Created on request; destroyed within 60s of run completion unless snapshot requested. |
| US-10 | Enterprise Buyer | Deploy sandbox engine on own Kubernetes cluster. | Helm installable; connects to control plane; execution stays on-prem. |

---

## 7. Out of Scope

- ❌ A coding agent itself — infrastructure for agents, not an agent.
- ❌ A general-purpose cloud IDE or full dev environment (not VS Code in a browser).
- ❌ LLM API provider — we call OpenAI/Anthropic/Gemini; we do not host models.
- ❌ Security scanning or SAST/DAST tooling — sandbox isolation is our security model.
- ❌ Data labeling or RLHF annotation pipeline tools.
- ❌ Agent orchestration/workflow automation (no LangChain replacement).
- ❌ Custom LLM fine-tuning or model training infrastructure.
- ❌ Mobile native apps in Phase 1 — web-only approval UI.

---

## 8. Business Model & Revenue Streams

### Pricing Tiers

| Tier | Price | Limits | Target Segment |
|---|---|---|---|
| Free / OSS | $0/mo | 100 sandbox-minutes/mo, 10 approval hooks/day, 1M tokens trimmed/mo | Individual devs, OSS projects |
| Developer | $49/mo per seat | 2,000 sandbox-minutes, unlimited hooks, 20M tokens trimmed, 30-day audit log | Indie devs, small teams |
| Team | $299/mo (up to 10 seats) | 20,000 sandbox-minutes, Slack integration, policy rules, 90-day audit log, priority support | Startup engineering teams |
| Enterprise | Custom ($2K–$20K/mo) | Unlimited, SSO, on-prem sandbox, SOC 2 reports, SLA, dedicated CSM, SIEM export | F500, regulated industries |

---

### Additional Revenue Streams

- Usage overages — $0.08 per sandbox-minute above plan; $0.002 per 1K tokens trimmed above limit.
- Marketplace — third-party context trimmer strategies and policy templates (30% rev share).
- Professional Services — sandbox architecture reviews + policy design ($250/hr, enterprise only).
- Guardrails Certified badge — official integration certification ($5K/yr).

---

### Unit Economics (Month 12 Target)

- CAC: $800
- ACV: $3,600 average across paying tiers
- Payback Period: 2.7 months
- Gross Margin: 72%

---

## 9. Competitive Landscape

| Competitor | Category | What They Do | Guardrails Advantage |
|---|---|---|---|
| E2B | Sandbox infra | Cloud code sandbox for AI agents | Adds HITL hooks + context trimming as unified platform |
| Modal Labs | Serverless compute | Fast GPU/CPU cloud functions | Agent workflow-aware: action interception, approval flows, context management |
| LangSmith | Observability | Tracing/evaluation/debugging for LLM apps | Focus is real-time execution safety and cost control |
| AWS Bedrock Guardrails | LLM safety | Content filtering/topic blocking | Works with any LLM/agent; execution safety + cost control |

---

### Competitive Moat

Guardrails wins on:

1. Unified platform — sandbox + HITL + trimmer in one SDK instead of three tools.
2. Agent-native UX — built for agent workflows.
3. OSS core — open-source SDK + SaaS platform monetization.

---

## 10. Tech Stack Recommendation

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 (App Router) + Tailwind + shadcn/ui |
| Browser Extension | WXT + React |
| Backend API | FastAPI (Python 3.12) |
| Sandbox Orchestrator | Docker + gVisor (runsc) |
| Container Hosting | Cloud Run (sandbox workers) + GKE (control plane) |
| Context Trimmer | Python (tiktoken + sentence-transformers + spaCy) |
| Primary DB | PostgreSQL 16 (via Supabase) |
| Time-series | TimescaleDB |
| Cache/Queue | Redis (Upstash serverless) |
| Auth | Supabase Auth + Auth0 |
| Observability | OpenTelemetry → Grafana Cloud |
| CI/CD | GitHub Actions + Docker Hub + Cloud Run |

---

## 11. Database Schema

Core Tables: organizations, users, api_keys, sandboxes, sandbox_executions, approval_requests, approval_policies, trim_operations, audit_logs.

(Full schema is represented in the source .docx; preserve it in implementation as described.)

---

## 12. API Endpoints

Base URL: https://api.guardrails.dev/v1

Endpoints:
- POST /sandboxes
- GET /sandboxes/:id
- DELETE /sandboxes/:id
- GET /sandboxes
- POST /hooks/intercept
- GET /hooks/pending
- POST /hooks/:id/decide
- POST /trim
- GET /policies
- POST /policies
- PUT /policies/:id
- GET /analytics/usage
- POST /webhooks
- GET /org/api-keys
- POST /org/api-keys

---

## 13. MVP Scope — Phase 1 (Weeks 1–8)

MVP Principle: ship smallest thing developers can use to run agent code safely.

Week 1–2: foundation & sandbox core
- Repo scaffolding (monorepo: api/, sdk-python/, sdk-js/, web/)
- FastAPI skeleton + auth middleware
- Docker + gVisor sandbox runner microservice
- POST /sandboxes endpoint functional
- pip install guardrails-sdk works with sandbox.run()

Week 3–4: sandbox polish + HITL backend
- streaming output via WebSocket
- sandbox timeout + forced teardown
- POST /hooks/intercept blocks and waits
- state machine for approval_requests
- POST /hooks/:id/decide
- webhook delivery for events

Week 5–6: HITL approval UI + trimmer library
- Next.js approval UI
- Approve/Reject end-to-end
- Python guardrails-trimmer package released
- trim() with strategies

Week 7–8: dashboard, billing & private beta
- usage dashboard
- Stripe integration (Developer plan)
- API key management UI
- 10 design partner onboardings

MVP Success Criteria (End of Week 8)

- 10 paying dev teams using platform in prod/staging
- Sandbox spin-up P95 < 3 seconds
- Zero sandbox escapes
- HITL hook latency intercept→UI < 2 seconds
- trim() benchmarks: <5% factual recall loss at 50% compression
- NPS ≥ 40

---

## 14. Roadmap

Phase 1 (Weeks 1–8): MVP core primitives
Phase 2 (Months 3–6): integrations & enterprise
Phase 3 (Months 7–12): scale enterprise & ecosystem

Roadmap Principles:
1. Phase 2+ features validated by ≥ 3 paying customers.
2. Sandbox engine and trimmer library open-source (MIT); SaaS proprietary.
3. Phase 3 only after Phase 2 MRR exceeds $50K/month.

---

## 15. Team Required

Founding Team responsibilities are covered in the document .docx.

---

## 16. Risk Register

Risks covered in the document .docx include:
- Sandbox escape vulnerability
- Competing platform copying positioning
- Approval fatigue
- Cloud compute costs exceeding revenue
- LLM API dependency risk

---

## 17. Go-to-Market Strategy

Phase 1: bottoms-up developer adoption (Months 1–4)
Phase 2: integration-led growth (Months 5–9)
Phase 3: enterprise top-down (Months 10–18)

---

## 18. Success Metrics

Month 3, Month 6, Month 12 targets are covered in the document .docx.

One Metric That Matters (OMTM):
- Weeks 1–4: first agent runs inside a Guardrails sandbox with no host access.
- Months 1–3: weekly active sandbox-running organizations.
- Months 4–12: monthly recurring revenue.

---

END OF DOCUMENT — Guardrails • Project Blueprint v1.0 • June 2026

