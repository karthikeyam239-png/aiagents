# AgentCompute: AI GPU Rental Broker Platform
## Complete Project Blueprint

---

## 1. Executive Summary

AgentCompute is a peer-to-peer GPU rental marketplace that aggregates idle computing capacity from data centers, enterprises, and high-performance computing clusters to serve real-time compute demands from AI agent operators. We tokenize underutilized GPU resources and match them to distributed AI workloads, creating a unified compute marketplace where supply meets demand instantly—reducing agent execution costs by 40-60% while generating new revenue for compute owners.

---

## 2. Problem Statement & Opportunity

### Problem
- **High AI Agent Compute Costs**: Organizations running distributed AI agents pay 2-3x cloud compute rates (AWS/GCP/Azure) with long provisioning times and rigid capacity models
- **GPU Underutilization**: Data centers, enterprises, and research institutions have 40-60% idle GPU capacity during off-peak hours (nighttime in other timezones, seasonal dips)
- **Fragmented Supply**: No unified marketplace to mobilize this idle capacity; companies either waste it or resort to manual broker relationships
- **Energy Waste**: Idle GPUs consume power without generating revenue, contradicting corporate sustainability goals
- **Agent Scalability Bottleneck**: AI agent platforms (like Open Interpreter, AutoGPT derivatives) can't scale rapidly due to compute constraints

### Opportunity
- **$50B+ TAM**: Global GPU compute market ($25B) + emerging AI agent compute demand ($25B+) by 2026
- **First-Mover Advantage**: No existing peer-to-peer GPU marketplace at scale; market is ripe
- **Margin Stack**: Take 15-25% commission on each transaction; both supplier and consumer benefit vs. centralized cloud
- **Strategic Assets**: Accumulated data on compute patterns, pricing, workload optimization = moat for future services

---

## 3. Target Users & Personas

### Persona 1: **Alex Chen | AI Agent Operations Manager**
- **Role**: Manages autonomous agent deployments for a mid-market e-commerce company
- **Pain Point**: Agent inference costs consume 40% of AI operations budget; scaling new agent types requires 2-week cloud infrastructure setup
- **Motivation**: Deploy agents faster, reduce costs, maintain SLA predictability
- **Usage Pattern**: Burst demands (1-5 GPU requests weekly), willing to reserve capacity for 15-20% discount

### Persona 2: **Jordan Smith | Data Center Operations Director**
- **Role**: Manages 500+ GPU cluster at enterprise HQ; sees 50% idle capacity 12-8pm
- **Pain Point**: Idle GPUs cost $50K/month in power/cooling but generate $0 revenue; executives question ROI
- **Motivation**: Monetize idle capacity without operational overhead; generate $200K+/month supplemental revenue
- **Usage Pattern**: Wants to list 50-100 GPUs on marketplace; prefers automated revenue settlement monthly

### Persona 3: **Sam Patel | ML Researcher | Academic Institution**
- **Role**: Runs GPU-intensive training jobs at university with limited budget
- **Pain Point**: Research compute budget exhausted; can't run experiments; competitors at well-funded labs have unlimited resources
- **Motivation**: Access affordable GPU capacity on-demand for time-sensitive experiments
- **Usage Pattern**: Sporadic needs (5-20 GPU-hours weekly), price-sensitive, runs off-peak jobs

---

## 4. Product Goals & KPIs

### Year 1 Goals
1. **Marketplace Liquidity**: 1,000+ GPU nodes listed; 10,000+ monthly compute requests matched
2. **Revenue**: $2M GMV (gross merchandise volume); $300K+ revenue (15% take rate)
3. **User Growth**: 500 suppliers, 2,000 consumers by end of year
4. **Reliability**: 99.5% compute delivery SLA; <5min average job start time

### Key Performance Indicators (KPIs)
| Metric | Target (Y1) | Target (Y2) |
|--------|-------------|------------|
| Monthly Active Suppliers | 500 | 5,000 |
| Monthly Active Consumers | 2,000 | 25,000 |
| GMV (Gross Merchandise Volume) | $2M | $25M |
| Platform Revenue (take rate) | $300K | $3.75M |
| Avg. Utilization Rate (suppliers) | 65% | 78% |
| Avg. Cost Savings (consumers) | 45% | 50% |
| Job Completion Rate | 96% | 99.2% |
| Customer Retention (12-month) | 60% | 75% |
| NPS Score | 40 | 55 |

---

## 5. Core Features

### P0 (Must-Have MVP)
- [ ] **GPU Inventory Management**: Suppliers list GPU types, quantity, availability windows, pricing (per-minute, hourly, reserved)
- [ ] **Job Matching Engine**: Consumers submit compute requests (GPU type, duration, region, budget); ML-powered matching to available supply
- [ ] **Job Orchestration & Scheduler**: Automatically provision, configure, and monitor containers/VMs; handle job lifecycle (queue → run → complete)
- [ ] **Real-Time Pricing Dashboard**: Dynamic pricing based on supply/demand; consumers see live rates before committing
- [ ] **Account & Wallet System**: Stripe-based payments; supplier payout system; credit system for consumers
- [ ] **Admin Audit Logs**: Track all transactions, resource usage, disputes for compliance

### P1 (Phase 1, Weeks 3-8)
- [ ] **Fractional GPU Sharing**: Multiple jobs on same GPU with isolation (via containerization)
- [ ] **Reserved Capacity**: Suppliers can offer "reserved" GPUs at 20% discount (guaranteed availability)
- [ ] **Geo-Distribution**: Multi-region matching; latency-aware routing
- [ ] **Usage Analytics Dashboard**: Per-consumer and per-supplier metrics (hours used, revenue, ROI)
- [ ] **SLA Guarantees**: Platform-backed compute SLAs; auto-credit on failures
- [ ] **Spot/On-Demand Pricing Tiers**: "Spot" (interruptible, 60% cheaper); "On-Demand" (guaranteed)

### P2 (Phase 2, Post-Launch)
- [ ] **Auto-Scaling Agent Brokers**: Partners like Modal, Runwayml integrate AgentCompute as backend
- [ ] **Energy/Sustainability Badges**: Show renewable energy %, carbon offset metrics
- [ ] **Liquid Cooling Partner Integration**: Link to specialized cooling service providers; premium for hyper-scale workloads
- [ ] **RI Futures Market**: Consumers buy GPU capacity 3-6 months ahead at locked rates
- [ ] **Workload Optimization AI**: ML model suggests optimal GPU types, regions, timing to minimize cost
- [ ] **API-First Compute Layer**: Direct container runtime access; custom workload support

---

## 6. User Stories

### Consumer (Buyer) Stories
1. **As a** distributed AI agent platform founder, **I want to** submit my agent compute needs (8xH100 for 2 hours) and receive an instant quote from available suppliers, **so that** I can scale my agent fleet without 2-week infrastructure setup.

2. **As a** cost-conscious ML researcher, **I want to** browse available GPU options filtered by price, region, and availability, **so that** I can find the cheapest capacity that fits my experiment timeline.

3. **As a** AI operations manager, **I want to** set up recurring GPU reservations for predictable workloads and get a 20% discount, **so that** I can reduce compute variance and forecast costs accurately.

4. **As a** remote developer, **I want to** monitor my running job's status, resource usage, and cost in real-time via dashboard, **so that** I can optimize mid-run and control spending.

5. **As a** compliance officer at a regulated company, **I want to** ensure compute jobs only run in GDPR/SOC2-compliant data centers with audit trails, **so that** I don't violate data residency requirements.

### Supplier (Seller) Stories
6. **As a** data center operator, **I want to** list my 100 idle H100 GPUs with dynamic pricing rules, **so that** I can monetize underutilized capacity without manual intervention.

7. **As a** enterprise IT director, **I want to** monitor how my listed GPUs are being used, see real-time revenue, and set guardrails (max 12-hour jobs, max 5 concurrent users), **so that** I maintain control while generating revenue.

8. **As a** GPU supplier, **I want to** receive automated payouts weekly to my bank account, and see detailed tax/revenue reports, **so that** I can treat this as a sustainable revenue stream without accounting overhead.

---

## 7. Out of Scope

**Phase 1 will NOT include:**
- Custom CUDA kernel development or optimization services
- AI model hosting or fine-tuning as a managed service (compute only)
- Hardware procurement or supply chain services
- Consumer GPU marketplace (gaming rigs, old hardware)
- Proprietary workload optimization algorithms (Phase 2+)
- Spot market futures trading or derivatives
- Energy generation/production (partner only)
- Liquid cooling installation services (partner-referred only)
- Compliance certification (rely on supplier self-reporting and third-party audits)

---

## 8. Business Model & Revenue Streams

### Primary: Transaction Commission (80% of revenue)
- **Take Rate**: 15% of compute cost (e.g., consumer pays $1000, supplier receives $850, platform keeps $150)
- **Rationale**: Competitive vs. cloud (~2-3% but with 2-3x cost premium); win-win for both sides
- **Formula**: `Platform Revenue = (Consumer Cost) × 0.15`

### Secondary: Premium Subscription Tier (15% of revenue)
- **AgentCompute Pro**: $299/month for enterprises
  - Priority matching (queue jumping)
  - 20% volume discount on all transactions
  - Dedicated support + SLA guarantees
  - Custom integrations with internal orchestration
  - Estimated: 100-200 subscribers by Y1 end = $30K-60K MRR

### Tertiary: Data & Intelligence (5% of revenue)
- **Compute Insights Reports**: Benchmarking reports for CIOs/CTOs ($10K-50K annual subscriptions)
  - GPU pricing trends by region
  - Market utilization patterns
  - Cost optimization playbooks
- **Estimated**: 50-100 subscribers by Y1 = $500K-1M ARR (Y2+)

### Unit Economics
- **Gross Margin**: ~85% (minimal COGS; mostly software/support)
- **CAC (Consumer)**: $200-500 (content marketing, partnerships)
- **CAC (Supplier)**: $100-300 (direct sales to data centers)
- **LTV (Consumer)**: ~$8,000-15,000 (12-month avg spend $1,000-2,000/mo @ 45% gross margin)
- **Payback Period**: 1-2 months (low CAC, recurring spend)

---

## 9. Competitive Landscape

| Competitor | Model | Weakness | Our Advantage |
|---|---|---|---|
| **AWS Lambda + EC2** | Centralized cloud compute | 2-3x cost premium; rigid min commitments; vendor lock-in | 40-60% cheaper; instant scaling; exit flexibility |
| **Lambda Labs** | Bare-metal GPU rental (fixed supply) | Limited inventory; fixed pricing; no dynamic marketplace; manual provisioning | 10x more suppliers (peer-to-peer); live pricing; instant matching; auto-orchestration |
| **Crusoe Energy** | On-demand compute (private fleet) | Proprietary hardware; limited supplier network; enterprise-only | Open marketplace; multi-vendor interoperability; democratized access |
| **Paperspace/Gradient** | Managed notebooks + training | Primarily ML researcher focus; not agent-optimized; manual job management | AI agent-native orchestration; autonomous job handling; enterprise-grade SLAs |

---

## 10. Tech Stack Recommendation

### Frontend
- **Framework**: Next.js 15 (React Server Components for real-time dashboards)
- **Styling**: TailwindCSS + shadcn/ui (professional, fast iteration)
- **Real-Time Updates**: WebSocket (Vercel's use of Socket.io alternative) for live pricing/job status
- **Charting**: Recharts + TipTap (dashboards, usage analytics)
- **Hosting**: Vercel (auto-scaling, edge functions for real-time pricing)

### Backend & Core Services
- **API Server**: Node.js + Express.js (TypeScript) — fast iteration, strong ecosystem for async jobs
- **Job Orchestration**: Kubernetes (GKE, self-managed, or EKS) — container scheduling, auto-scaling
- **Message Queue**: Apache Kafka or RabbitMQ (job queuing, event streaming, supplier availability updates)
- **Real-Time Engine**: Socket.io (live pricing, job status, notifications)
- **Hosting**: AWS EC2 + RDS (managed PostgreSQL) or GCP Cloud Run for API layer

### Databases
- **Primary (OLTP)**: PostgreSQL (15+) on RDS — users, transactions, inventory
- **Analytics (OLAP)**: BigQuery or Snowflake — historical queries, KPI reporting (eventual consistency)
- **Cache Layer**: Redis (Upstash or ElastiCache) — pricing engine, session management, rate limiting
- **Job Store**: PostgreSQL (with Apache Airflow-style task tracking) or Firestore for real-time job status

### Third-Party Integrations
- **Payments**: Stripe Connect (splits, supplier payouts, invoice reconciliation)
- **Authentication**: Auth0 or Clerk (OAuth, SSO for enterprise buyers)
- **Monitoring/Logging**: Datadog or New Relic (system health, error tracking, cost attribution)
- **Email/Notifications**: SendGrid (transactional emails) + Twilio (SMS alerts)
- **GPU Provisioning**: Ansible/Terraform (IaC for spinning up compute; integrate with suppliers' infrastructure APIs)

### Infrastructure Architecture
```
┌─────────────────────────────────────────────────────────┐
│                  Vercel Frontend                          │
│         (Next.js, TailwindCSS, real-time UI)            │
└────────────────────┬────────────────────────────────────┘
                     │ HTTPS/WebSocket
┌────────────────────▼────────────────────────────────────┐
│           AWS API Gateway + Lambda / Node.js             │
│      (REST endpoints + real-time job orchestration)      │
└────────────────────┬────────────────────────────────────┘
                     │
     ┌───────────────┼───────────────┐
     │               │               │
┌────▼────┐    ┌─────▼─────┐  ┌─────▼──────┐
│PostgreSQL│    │  Redis    │  │   Kafka    │
│   (OLTP) │    │  (Cache)  │  │  (Queues)  │
└──────────┘    └───────────┘  └────────────┘
     │
     ├─→ BigQuery (Analytics/Reporting)
     ├─→ Stripe Connect (Payments)
     └─→ Kubernetes Cluster (Job Execution on Supplier Hardware)
```

---

## 11. Database Schema

### Core Tables

```sql
-- Users (Consumers & Suppliers)
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(255),
  role ENUM('consumer', 'supplier', 'admin') NOT NULL,
  wallet_balance DECIMAL(15,2) DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- GPU Suppliers & Inventory
CREATE TABLE gpu_suppliers (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  name VARCHAR(255),
  region VARCHAR(50), -- 'us-east-1', 'eu-west-1', etc.
  max_available_gpus INT,
  pricing_model ENUM('hourly', 'per_minute', 'reserved') DEFAULT 'hourly',
  base_rate_usd DECIMAL(10,2), -- per hour or per minute
  created_at TIMESTAMP DEFAULT NOW()
);

-- Available GPU Resources
CREATE TABLE gpu_inventory (
  id UUID PRIMARY KEY,
  supplier_id UUID REFERENCES gpu_suppliers(id),
  gpu_type VARCHAR(50), -- 'H100', 'A100', 'RTX4090', etc.
  quantity INT,
  available_from TIMESTAMP,
  available_until TIMESTAMP,
  status ENUM('available', 'reserved', 'offline') DEFAULT 'available',
  utilization_rate DECIMAL(3,2) DEFAULT 0, -- 0.0 - 1.0
  created_at TIMESTAMP DEFAULT NOW()
);

-- Consumer Compute Jobs (Requests)
CREATE TABLE compute_jobs (
  id UUID PRIMARY KEY,
  consumer_id UUID REFERENCES users(id),
  gpu_type_requested VARCHAR(50),
  quantity INT,
  duration_minutes INT,
  region_preferred VARCHAR(50),
  max_budget_usd DECIMAL(10,2),
  status ENUM('pending', 'queued', 'matched', 'running', 'completed', 'failed', 'cancelled') DEFAULT 'pending',
  priority ENUM('spot', 'on_demand', 'reserved') DEFAULT 'on_demand',
  created_at TIMESTAMP DEFAULT NOW(),
  started_at TIMESTAMP,
  completed_at TIMESTAMP
);

-- Job Matches (which supplier's GPU is matched to which job)
CREATE TABLE job_matches (
  id UUID PRIMARY KEY,
  job_id UUID REFERENCES compute_jobs(id),
  supplier_id UUID REFERENCES gpu_suppliers(id),
  inventory_id UUID REFERENCES gpu_inventory(id),
  actual_cost_usd DECIMAL(10,2),
  status ENUM('matched', 'provisioning', 'running', 'completed', 'failed') DEFAULT 'matched',
  provisioned_at TIMESTAMP,
  completed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Transactions & Payments
CREATE TABLE transactions (
  id UUID PRIMARY KEY,
  match_id UUID REFERENCES job_matches(id),
  consumer_id UUID REFERENCES users(id),
  supplier_id UUID REFERENCES users(id),
  amount_usd DECIMAL(10,2),
  platform_fee_usd DECIMAL(10,2), -- 15% of amount
  supplier_payout_usd DECIMAL(10,2),
  stripe_payment_id VARCHAR(255),
  status ENUM('pending', 'completed', 'failed', 'refunded') DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT NOW(),
  completed_at TIMESTAMP
);

-- Real-Time Pricing (for dynamic pricing engine)
CREATE TABLE pricing_history (
  id UUID PRIMARY KEY,
  gpu_type VARCHAR(50),
  region VARCHAR(50),
  price_usd_per_hour DECIMAL(10,2),
  supply_available INT,
  demand_pending INT,
  recorded_at TIMESTAMP DEFAULT NOW()
);

-- SLA & Guarantees
CREATE TABLE sla_agreements (
  id UUID PRIMARY KEY,
  supplier_id UUID REFERENCES gpu_suppliers(id),
  uptime_percentage DECIMAL(5,2), -- e.g., 99.5
  max_job_duration_hours INT,
  max_concurrent_jobs INT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

## 12. API Endpoints

### Consumer (Buyer) Endpoints

```
GET    /api/v1/inventory/search
  Query: gpu_type, region, duration_minutes, max_price
  Response: { jobs: [{ id, supplier, price, availability }] }

POST   /api/v1/jobs/create
  Body: { gpu_type, quantity, duration_minutes, region, budget }
  Response: { job_id, estimated_cost, matched_supplier_id }

GET    /api/v1/jobs/:job_id
  Response: { job_id, status, supplier, cost, start_time, progress }

POST   /api/v1/jobs/:job_id/cancel
  Response: { success, refund_amount }

GET    /api/v1/consumer/analytics
  Response: { total_spend, avg_cost_per_hour, gpu_hours_used, cost_trend }

GET    /api/v1/pricing/realtime
  Response: { gpu_type, region, current_price, 24h_avg, trend }
```

### Supplier (Seller) Endpoints

```
POST   /api/v1/supplier/inventory
  Body: { gpu_type, quantity, available_from, available_until, price_per_hour }
  Response: { inventory_id, listed_at }

GET    /api/v1/supplier/inventory
  Response: [ { id, gpu_type, quantity, status, utilization_rate } ]

PATCH  /api/v1/supplier/inventory/:id
  Body: { price_per_hour, quantity, status }
  Response: { updated_at, new_price }

GET    /api/v1/supplier/earnings
  Query: start_date, end_date
  Response: { total_earnings, jobs_completed, hours_served, payout_schedule }

POST   /api/v1/supplier/payout
  Body: { amount, bank_account_id }
  Response: { payout_id, status, estimated_arrival }

GET    /api/v1/supplier/analytics
  Response: { utilization_rate, revenue_by_gpu_type, top_regions, demand_forecast }
```

### Admin Endpoints

```
GET    /api/v1/admin/metrics
  Response: { gmv, platform_revenue, active_suppliers, active_consumers, job_completion_rate }

GET    /api/v1/admin/transactions
  Query: start_date, end_date, filter_by_user
  Response: [ { id, amount, status, timestamp } ]

POST   /api/v1/admin/disputes/:job_id
  Body: { reason, resolution }
  Response: { dispute_id, refund_amount, resolved_at }
```

---

## 13. MVP Scope (Phase 1: Weeks 1-8)

### Week 1-2: Foundation
- [ ] PostgreSQL schema + Redis setup
- [ ] Auth system (Auth0 integration)
- [ ] Basic API scaffolding (Express.js skeleton)
- [ ] Frontend boilerplate (Next.js + auth flow)

### Week 3-4: Core Marketplace
- [ ] GPU Inventory listing (suppliers can post GPUs)
- [ ] Job creation & matching engine (rule-based matching)
- [ ] Real-time pricing dashboard (basic dynamic pricing)
- [ ] Wallet system + Stripe Connect integration

### Week 5-6: Job Orchestration
- [ ] Container provisioning (Ansible scripts to spin up jobs on supplier hardware)
- [ ] Job monitoring & status tracking
- [ ] Cost calculation & transaction settlement
- [ ] Basic analytics dashboards

### Week 7-8: Quality & Launch
- [ ] SLA guarantees & auto-credit system
- [ ] Admin audit logs & dispute resolution
- [ ] Security hardening (rate limiting, input validation)
- [ ] Load testing & performance optimization
- [ ] **Soft Launch**: 20-50 friendly beta users (data center partners)

### MVP Success Criteria
- ✅ 50+ GPU nodes listed
- ✅ 100+ completed jobs
- ✅ 99%+ job completion rate
- ✅ $50K+ GMV
- ✅ Zero security incidents
- ✅ NPS > 30

---

## 14. Roadmap

### Phase 1: MVP Launch (Weeks 1-8) — "Proof of Concept"
**Goal**: Validate demand, build core infrastructure, achieve product-market fit signals
- Core marketplace (inventory, matching, payments)
- Kubernetes-based job orchestration
- Basic analytics
- 50-100 beta testers
- **Success Metric**: $50K GMV, 96%+ job completion

### Phase 2: Growth & Optimization (Months 3-6) — "Scale Liquidity"
**Goal**: Increase supplier/consumer network, improve unit economics
- Fractional GPU sharing (multiple jobs per GPU)
- Reserved capacity program (long-term contracts)
- Geo-distributed multi-region matching
- AI-powered pricing engine (demand forecasting)
- Partner integrations (Modal, Runwayml, etc.)
- Enterprise SLA tier ($299/mo)
- **Target**: $1M GMV, 500 suppliers, 2,000 active consumers

### Phase 3: Differentiation (Months 6-12) — "Platform Expansion"
**Goal**: Build moat, diversify revenue, enter adjacent markets
- Liquid cooling service partner integration
- Energy/sustainability badges & carbon offset marketplace
- RI (Reserved Instance) futures market
- Custom workload optimization AI
- API-first compute runtime
- Developer SDK for seamless agent integration
- **Target**: $5M GMV, 2,000 suppliers, 10,000 active consumers

### Phase 4+: Expansion (Year 2) — "Vertical & Horizontal"
- **Vertical**: Storage as a Service (S3-like object store), Model serving layer
- **Horizontal**: TPU marketplace, ASIC rental (mining hardware), CPU-only tiers
- **Geographic**: Expand to APAC, LATAM data center operators

---

## 15. Team Required (Founding & MVP)

### Core Team (Weeks 1-8)
| Role | FTE | Responsibilities | Seniority |
|---|---|---|---|
| **Founder/CEO** | 1 | Vision, fundraising, partnerships, go-to-market | N/A |
| **VP Engineering** | 1 | Architecture, code quality, hiring, infra decisions | Sr (10+ yrs) |
| **Full-Stack Engineer** | 2 | Backend API, frontend, database schema | Sr/Mid (5+ yrs) |
| **Infra/DevOps Engineer** | 1 | Kubernetes, CI/CD, monitoring, security | Sr (5+ yrs) |
| **Product Manager** | 0.5 | Roadmap, user research, metrics | Mid (3+ yrs) |

### Extended Team (Post-MVP, Months 2-6)
| Role | Timing | Responsibilities |
|---|---|---|
| **Sales/BD** | Month 2 | Enterprise partnerships, supplier recruitment |
| **Data/Analytics** | Month 3 | Pricing optimization, KPI dashboards, reporting |
| **Customer Support** | Month 2 | Dispute resolution, onboarding, feedback |
| **Legal/Compliance** | Month 1 | Terms of service, liability, compliance |

### Advisory Roles
- **Industry Advisors** (0.5 hours/week): Former data center CTOs, AI infrastructure experts
- **Finance Advisor**: Stripe/payments expert for payout mechanics
- **Security Advisor**: Cloud security specialist for SOC2 compliance roadmap

### Total Burn (MVP Phase)
- **Payroll**: ~$400K/month (5 FTE at market rates)
- **Infrastructure**: ~$30K/month (AWS, GCP, monitoring)
- **Other** (legal, misc): ~$15K/month
- **Total**: ~$445K/month × 2 months = **$890K for MVP**

---

## 16. Risk Register

### Risk 1: Supplier Hardware Heterogeneity & Reliability
**Severity**: HIGH | **Probability**: 70%
- **Description**: Supplier infrastructure varies wildly (NVIDIA drivers, OS versions, network latency); jobs fail unexpectedly due to misconfiguration
- **Impact**: Low job completion rates; consumer refunds; platform reputation damage
- **Mitigation**:
  - Standardize supplier setup via Terraform/Ansible playbooks + strict validation checklist
  - Implement 99.5% SLA guarantees with automatic credit system (covers consumer, deducted from supplier payout if fault is theirs)
  - Partner only with mature data centers (SOC2 certified, proven uptime >99.5%)
  - Canary deployments (test job on supplier hardware before sending real traffic)

### Risk 2: Supplier Churn & Capacity Instability
**Severity**: HIGH | **Probability**: 60%
- **Description**: Initial suppliers (data center partners) may deprioritize AgentCompute after launch; leave platform; or remove capacity without notice
- **Impact**: Reduced liquidity; job rejection rates; consumer experience degradation
- **Mitigation**:
  - Lock in first 20-50 suppliers with **revenue guarantee contracts** ($50K-500K commitments for 3-6 months)
  - Build automated re-matching logic (if supplier goes offline mid-job, reassign to alternative)
  - Offer "Preferred Supplier" tiers with priority customer support + marketing co-op fund
  - Minimum viable capacity thresholds (require 5+ GPU nodes to remain listed)

### Risk 3: Undercutting by Cloud Giants (AWS, GCP, Azure)
**Severity**: MEDIUM | **Probability**: 50%
- **Description**: After seeing AgentCompute traction, cloud providers lower GPU pricing below our marketplace rates, or launch their own peer-to-peer GPU rental
- **Impact**: Price erosion; competitive pressure; margin compression
- **Mitigation**:
  - Build defensibility via unique supplier network (exclusive data center partnerships)
  - Optimize unit economics aggressively (reduce commission to 10% if margins under pressure)
  - Expand to non-commodity offerings (specialized cooling, energy tracking, bespoke SLAs)
  - Develop industry-specific verticals (AI agent companies, research universities) with sticky products

### Risk 4: Regulatory & Compliance Uncertainty
**Severity**: MEDIUM | **Probability**: 40%
- **Description**: Unclear liability if consumer job is hosted in data center that breaches data residency laws (GDPR, CCPA); or supplier is unknowingly used for illicit ML training
- **Impact**: Legal exposure; fines; forced platform shutdown
- **Mitigation**:
  - Implement mandatory **compliance audit** for all suppliers (SOC2 Type II, data residency mapping)
  - Built-in geo-fencing (restrict jobs to approved regions per compliance profile)
  - Consumer workload attestation (optional: consumers declare if workload is sensitive data)
  - Insurance policy (E&O, cyber liability) from day one ($1M+ coverage)
  - Legal review of T&Cs by IP specialist before launch

### Risk 5: Payment & Fraud Risk
**Severity**: MEDIUM | **Probability**: 35%
- **Description**: Chargebacks from consumers; supplier fraudulently listing capacity they don't own; credit card fraud; AML concerns
- **Impact**: Platform liability; Stripe account suspension; financial loss
- **Mitigation**:
  - Stripe Connect best practices (verified bank accounts, tax ID verification)
  - Fraud detection: Monitor for suspicious patterns (sudden large payouts, rapid job cancellations post-completion)
  - Hold supplier payouts for 7 days (buffer for chargeback window)
  - Require ID verification for suppliers claiming >$10K/month earnings
  - AML screening on high-value transactions (integrate Stripe's fraud tools)

---

## 17. Go-to-Market Strategy

### Phase 1: Partner-Led Launch (Weeks 1-4)
**Target**: Data center operators, enterprise IT teams
- **Approach**:
  - Direct outreach to 50+ mid-market data centers (via LinkedIn, industry events)
  - Case study: "Monetize idle GPUs, generate $500K/year with zero operational overhead"
  - **Pilot Program**: Free platform access + revenue guarantee for first 20 suppliers (e.g., "$50K guaranteed revenue over 3 months")
  - Negotiate exclusive regional partnerships (lock in suppliers in key regions: us-east-1, us-west-2, eu-west-1)

### Phase 2: Community & Content (Weeks 3-8)
**Target**: AI agent developers, ML researchers, startups
- **Channels**:
  - Twitter/LinkedIn: "We're 60% cheaper than AWS for GPU compute" + technical deep dives
  - Product Hunt launch (Month 1)
  - Discord community for early adopters (feedback loop, feature requests)
  - Blog: "Compute cost benchmarks", "How to optimize agent inference costs"
  - Hacker News posts (tasteful, organic)
- **Outcome**: 500+ consumer signups, viral word-of-mouth

### Phase 3: Strategic Partnerships (Month 2-3)
**Target**: AI agent platforms, orchestration tools
- **Partners**:
  - Modal, Runwayml, Replicate: Integrate AgentCompute as alternative backend
  - OpenAI API resellers: Bundle AgentCompute for cost optimization
  - Enterprise AI vendors: White-label or revenue-share integrations
- **Contract**: 3-5% revenue share or flat monthly retainer

### Phase 4: Sales & Outreach (Month 2+)
**Target**: Enterprises, scale-up AI teams
- **SDR Outreach**:
  - Prospect lists: Companies using Modal, Replicate, AWS Lambda (> $10K/mo GPU spend)
  - Personalized pitch: "We saved [similar company] $50K/month on compute"
  - Free $5K compute credit (trial)
- **Events**: AI/ML conferences, data center operator associations

### Phase 5: Product-Driven Growth (Post-MVP)
- **Referral Program**: Consumer refers supplier → $100 credit; Supplier refers consumer → $100 payout
- **API-First Expansion**: Embed pricing widget in agent platforms' marketplaces
- **ROI Calculator**: Interactive tool for consumers to calculate savings vs. cloud providers

### GTM Metrics
| Milestone | Timeline | Target |
|---|---|---|
| 50 suppliers onboarded | Week 4 | 50 listings |
| 500 consumer signups | Week 8 | 500 free accounts |
| $50K GMV | Week 8 | $50K GMV |
| 1,000 Monthly Active Users | Month 3 | 1,000 MAU |
| $500K GMV | Month 3 | $500K GMV |

---

## 18. Success Metrics (How We Know This Worked)

### Business Metrics (True North KPIs)
| Metric | Month 1 | Month 3 | Month 6 |
|---|---|---|---|
| **GMV** (Gross Merchandise Volume) | $50K | $500K | $2.5M |
| **Platform Revenue** (15% take) | $7.5K | $75K | $375K |
| **Active Suppliers** | 50 | 300 | 1,000 |
| **Active Consumers** | 500 | 2,000 | 8,000 |
| **Monthly Recurring Revenue (MRR)** | $7.5K | $75K | $375K |

### User Experience Metrics
| Metric | Target |
|---|---|
| **Job Completion Rate** | >95% (Month 1); >98% (Month 6) |
| **Avg Time to Start Job** | <5 minutes |
| **Supplier Uptime SLA** | 99.5% |
| **Customer Satisfaction (NPS)** | >40 (Month 1); >55 (Month 6) |
| **Repeat Purchase Rate** | >60% (consumers return) |

### Unit Economics
| Metric | Target |
|---|---|
| **CAC Payback Period** | <2 months |
| **LTV / CAC Ratio** | >5:1 |
| **Gross Margin** | >85% |
| **Rule of 40** | Net Revenue Growth Rate (%) + Profitability (%) > 40 |

### Market Fit Signals
- ✅ **Organic Signups**: 30%+ of consumers come via referral (not paid ads)
- ✅ **Supplier Retention**: 80%+ of suppliers remain active month 2 (vs. month 1)
- ✅ **Repeat Transactions**: 60%+ of consumers complete 2+ jobs
- ✅ **Word of Mouth**: >60% of new suppliers cite "heard from peer" as source
- ✅ **NPS > 50**: Indicates strong word-of-mouth potential
- ✅ **Founder Mode Traction**: CEO can sell into enterprise deals without salesperson

### Strategic Metrics
| Metric | Indicator |
|---|---|
| **Market Penetration** | Supplier % of addressable data center market in target regions |
| **Price Advantage** | % cost savings consumers report vs. cloud (target: 45-60%) |
| **Revenue Diversification** | % of revenue from subscriptions vs. transaction fees (target: 20%+ by Month 6) |
| **Retention Cohort Health** | Month N retention rate (target: 60-70% at 12 months) |

### Success = Product-Market Fit Signals:
1. **$2M+ GMV** in Year 1 (shows real demand)
2. **500+ suppliers, 5,000+ consumers** (network effects building)
3. **60%+ NPS** (customers actively recommend)
4. **70%+ month-over-month growth** (MRR doubling every ~3 months)
5. **Organic word-of-mouth > paid channels** (viral loop emerging)
6. **98%+ job completion** (operational excellence)
7. **Enterprise customers > 50% of revenue** (sticky, strategic deals)

---

## Appendices

### A. Competitive Feature Matrix

| Feature | AgentCompute | AWS | Lambda Labs | Crusoe | Paperspace |
|---|---|---|---|---|---|
| Peer-to-peer marketplace | ✅ | ❌ | ❌ | ❌ | ❌ |
| Dynamic pricing | ✅ | ❌ | ❌ | Partial | ❌ |
| Spot/On-demand tiers | ✅ | ✅ | ❌ | ✅ | ❌ |
| Multi-region | ✅ | ✅ | Limited | Limited | ✅ |
| SLA guarantees | ✅ | ✅ | ❌ | ✅ | ✅ |
| Agent-native features | ✅ | ❌ | ❌ | ❌ | ❌ |
| Sustainability tracking | ✅ (roadmap) | Partial | ❌ | ✅ | ❌ |
| Cost vs. AWS | -45% | Baseline | -20% | -30% | -25% |

### B. Sample Supplier Onboarding Checklist
- [ ] Data center IT certifications (SOC2, ISO 27001)
- [ ] GPU hardware inventory audit (model, quantity, VRAM)
- [ ] Network bandwidth test (1Gbps+ recommended)
- [ ] Ansible playbook installation (auto-provisioning setup)
- [ ] Initial 5-GPU node listing + pricing
- [ ] Integration test (run canary job)
- [ ] Revenue share agreement signed
- [ ] Bank account linked via Stripe
- [ ] Welcome email + support channel access

### C. Sample Consumer Onboarding Checklist
- [ ] Email verification
- [ ] Credit card added to Stripe wallet ($10 minimum)
- [ ] Compute requirement template (GPU type, duration, region, budget)
- [ ] First $5 credit for trial job
- [ ] Demo job (0.5 GPU-hour, free, for testing)
- [ ] API key generation + documentation
- [ ] Slack community invite
- [ ] First job success = "Welcome" email + tips for cost optimization

### D. 90-Day Roadmap Detail (MVP Timeline)
```
Week 1  | Architecture design, auth setup, DB schema
Week 2  | API foundation, frontend boilerplate, Stripe integration  
Week 3  | GPU inventory listing, basic matching engine
Week 4  | Real-time pricing, wallet system, analytics foundation
Week 5  | Container provisioning, Kubernetes integration
Week 6  | Job monitoring, cost settlement, SLA system
Week 7  | Security hardening, load testing, bug fixes
Week 8  | Soft launch (20-50 beta users), monitoring

Post-Launch: Daily standups, rapid iteration on feedback, scaling capacity
```

---

**Document Version**: 1.0  
**Last Updated**: June 17, 2026  
**Status**: Ready for Founding Team Review
