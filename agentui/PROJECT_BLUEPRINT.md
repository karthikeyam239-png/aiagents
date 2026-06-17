# PROJECT BLUEPRINT: AgentUI
## Specialization UI, Browser Navigation Maps & Low-Code Prompt Engineering for Autonomous AI Agents

**Version:** 1.0  
**Date:** June 17, 2026  
**Status:** Ready for Founding Team  

---

## 1. Executive Summary

AgentUI is a B2B developer tools platform that makes autonomous agents smarter at navigating websites and acting on business rules. We provide two integrated services: Browser Extension Action Maps (maps CSS selectors and click paths of websites like LinkedIn, Salesforce, HubSpot so agents can navigate with precision), and Low-Code Agent Prompt Injectors (visual dashboard where non-technical business owners define company guidelines and automatically generate optimized system prompts). We're targeting the $5B agent customization/operationalization market, where businesses need agents tailored to their specific workflows, websites, and business logic.

---

## 2. Problem Statement & Opportunity

**The Problem:**

- **Agent Navigation Blindness:** Agents trying to navigate websites (booking flights, filling forms, scraping data, managing CRM) often get lost because websites change, CSS selectors break, or layouts shift. Agents have no reliable "map" of website structure. Each website requires manual engineering to teach an agent how to navigate it. Selenium/Playwright are generic; they're not optimized for agent-specific tasks.

- **Prompt Engineering Tribal Knowledge:** Business logic lives in the heads of managers, not in code. How should a sales agent prioritize leads? What's the company's tone? Which data fields are critical? Prompts are manually written by prompt engineers ($150K-$250K/year specialists), brittle, and hard to iterate. Non-technical stakeholders can't customize agent behavior. When business rules change, re-engineering prompts takes weeks.

- **Agent Customization Friction:** Enterprises can't deploy agents to their specific websites/workflows without hiring expensive engineers. Generic agents work for common tasks; bespoke agents for company-specific workflows require domain expertise. No low-code way to customize agent behavior to match business processes.

**Market Tailwinds:**
- Enterprise agent adoption accelerating: companies deploying agents to internal workflows (CRM, ERP, finance systems)
- Website ecosystem fragmentation: enterprises use 50-100 different SaaS platforms, each with unique UI
- Business process customization critical: one company's sales process != another's; agents need tuning
- Low-code/no-code explosion: non-technical stakeholders want to own agent customization

**The Opportunity:**
- $5B+ TAM (similar to low-code platforms like Zapier, Make, Bubble)
- $200M+ TAM for browser automation (Selenium/Playwright competitors)
- $300M+ TAM for prompt engineering tools (ChatGPT plugins, prompt marketplaces)
- First-mover advantage: no incumbent owns "agent UI customization"
- High switching costs: once mapped, website navigation stays within AgentUI
- PLG potential: developers can discover platform via Chrome extension

---

## 3. Target Users & Personas

### Persona 1: Marcus Chen — VP of Sales Operations at Mid-Market SaaS Company
- **Role:** Manages 200+ salespeople, wants to deploy sales agents to automate lead qualification and CRM updates
- **Pain Point:** Tried deploying agents to Salesforce + LinkedIn but agents get confused navigating Salesforce UI, miss fields, create bad data. Brought in a prompt engineer to customize for 3 months (cost $60K). When Salesforce UI updated, agent broke again. Now wants non-technical team to own agent prompts so business rules can update weekly without engineer involvement.
- **Budget:** $50K-$200K annually; reports to CRO
- **Needs:** Visual prompt builder, Salesforce navigation map, easy lead-scoring customization

### Persona 2: Dr. Priya Gupta — Senior Software Engineer at Financial Services Company
- **Role:** Manages infrastructure for internal trading agents
- **Pain Point:** Agents navigate internal trading dashboards and Bloomberg terminals. Each website has unique selectors. Currently maintaining manual Selenium scripts (1000+ lines of code per website). When sites change, scripts break. Spends 20% engineering time debugging selectors instead of improving agent logic. Wants a semantic "action map" that survives UI changes.
- **Budget:** $100K-$500K engineering budget; reports to VP Engineering
- **Needs:** Browser mapping tool, automatic selector detection, failure recovery

### Persona 3: Sarah Rodriguez — Operations Director at Customer Service Center
- **Role:** Runs support center with mix of human agents and AI agents handling customer tickets
- **Pain Point:** Deployed AI agent to internal ticketing system (Zendesk) but agent doesn't follow company guidelines (tone, escalation rules, SLA policies). Customer interactions feel inconsistent. Management guidebook exists (100-page PDF) but no way to encode it into agent prompt automatically. Every guideline change requires manual prompt re-engineering.
- **Budget:** $20K-$100K; reports to VP Operations
- **Needs:** Guideline-to-prompt conversion, easy updates, no-code customization

---

## 4. Product Goals & KPIs

**Product Goals (Year 1-2):**
1. Become the de-facto UI customization layer for autonomous agents (50%+ of enterprise agents use AgentUI)
2. Reduce agent development time by 80% (vs. manual Selenium/prompt engineering)
3. Enable non-technical business owners to customize agent behavior (democratize prompt engineering)
4. Build semantic action maps for 100+ popular websites (CRM, ERP, ticketing, email, etc.)
5. Establish browser automation as a category (Selenium + AgentUI = standard)

**KPIs to Track:**
- **Adoption:** # organizations using platform, # agents customized, # websites mapped, MRR
- **Usage:** # browser automations created, # prompt iterations, # agents deployed with custom prompts
- **Efficiency:** time-to-customize (target: <1 day), time-to-value, customer satisfaction (NPS)
- **Product Quality:** agent success rate on mapped websites, selector accuracy (% selectors valid), prompt effectiveness
- **Financial:** revenue from customization, revenue from maps, CAC, LTV

---

## 5. Core Features

### **P0 - MVP CRITICAL (Ship Week 1-4)**

- **Browser Extension - Website Mapper (MVP)**
  - Chrome extension that records user interactions on a website
  - Captures: clicks, text inputs, form submissions, navigation paths
  - Auto-extracts: CSS selectors, XPath, element attributes (id, class, data-*)
  - Creates visual "action map" (flowchart of user journey)
  - Exports as structured JSON (agent-readable format)
  - Simple UI: record → play back → validate → export
  - Supports 10 most popular websites (LinkedIn, Salesforce, Gmail, Slack, Zendesk, HubSpot, etc.)

- **Low-Code Prompt Builder (MVP)**
  - Web dashboard where non-technical users input guidelines
  - Template-based prompts (role, tone, rules, constraints)
  - Form fields: company name, agent role, tone style, 5-10 key rules
  - Auto-generates system prompt from inputs
  - One-click export (copy-paste into agent system prompt)
  - Preview: show how agent will respond to sample inputs

- **Integration with AgentOS/AgentRegistry**
  - Deploy customized agent directly from AgentUI
  - Leverage AgentShield for prompt injection protection
  - Connect to AgentForge for training data

### **P1 - CORE (Ship Week 5-8)**

- **Advanced Action Mapping**
  - Selector persistence (detect UI changes, suggest selector updates)
  - Conditional logic mapping (if X button appears, do Y; else do Z)
  - Multi-step workflows (map entire user journey, not single action)
  - Error handling (what to do if selector fails? retry, wait, alert)
  - Performance optimization (lazy load, batch operations)
  - Accessibility support (map alternative navigation paths)

- **AI-Powered Prompt Generation**
  - LLM-based prompt optimization (GPT-4 refines user guidelines into better prompts)
  - Prompt testing UI (run sample scenarios, see how agent responds)
  - A/B testing prompts (test two versions, measure effectiveness)
  - Tone & style library (formal, casual, technical, friendly - auto-apply)
  - Safety constraints editor (define what agent should NOT do)

- **Action Map Marketplace**
  - Browse public action maps (LinkedIn → profile visit → connect)
  - Publish custom maps for reuse
  - Rating/review system for maps
  - Versioning (map v1.0 → v1.1 when site updates)
  - Collaborative editing (team works on map together)

- **Prompt Library & Templates**
  - Pre-built prompts for common roles (sales agent, support agent, data entry, research)
  - Industry templates (fintech, healthcare, e-commerce, B2B SaaS)
  - Best practices database (proven prompts with performance metrics)
  - One-click customization (select template → customize → deploy)

### **P2 - SCALE (Month 3+)**

- **Semantic Action Mapping (AI-Powered)**
  - LLM understands website structure (doesn't require manual mapping)
  - Auto-detects interaction paths from screenshots
  - Handles dynamic content (React, Vue, Angular SPAs)
  - Learns from failures (agent fails on selector → system suggests fix)

- **Universal Action Language**
  - Define agent tasks in plain language (not code/selectors)
  - "Click the 'Send Message' button" → automatically finds it on any website
  - "Fill the form with company data" → automatically maps form fields to data schema

- **Advanced Customization**
  - Workflow builder (visual drag-and-drop for agent logic)
  - Decision trees (if lead score > 80, do X; else do Y)
  - Integration with business systems (Salesforce, HubSpot data → agent context)
  - Audit trails (see exactly what each agent decided and why)

- **Prompt Analytics & Optimization**
  - Track prompt effectiveness (what prompts succeed vs. fail?)
  - Suggest prompt improvements based on failures
  - Cost tracking (which prompts are cheapest to run?)
  - Performance benchmarking (compare your prompts to industry standard)

- **Enterprise Features**
  - SSO + RBAC (role-based access to prompts/maps)
  - Version control & approval workflows (changes require review)
  - Compliance modes (HIPAA, GDPR-compliant prompts)
  - Custom branding (embed AgentUI in customer dashboard)

---

## 6. User Stories

1. **As a** sales manager **I want to** record a LinkedIn/Salesforce workflow once **so that** our sales agents can replicate it with 100% accuracy without manual engineering

2. **As a** non-technical business owner **I want to** paste my company guidelines (tone, rules, constraints) into a dashboard **so that** agents automatically follow our processes without hiring prompt engineers

3. **As a** software engineer **I want to** auto-detect CSS selectors on a website **so that** I don't manually write Selenium code for every page element

4. **As a** customer service director **I want to** update agent behavior (escalation rules, tone, response time SLA) in a UI **so that** changes take effect immediately without code deployment

5. **As a** DevOps engineer **I want to** version-control action maps just like code **so that** I can track what changed when websites update

6. **As a** non-technical person **I want to** use a low-code prompt builder to customize what our agents do **so that** I don't need to hire expensive prompt engineers

7. **As a** compliance officer **I want to** audit exactly what prompts our agents are using **so that** I can verify they comply with regulations

8. **As an** agent **I want to** receive semantic instructions (e.g., "send email to lead") **so that** I can adapt if UI changes (Outlook → Gmail → Slack)

9. **As a** team **I want to** collaborate on action maps (see edits, comment, approve changes) **so that** multiple people can improve the map together

10. **As a** business analyst **I want to** measure which prompts drive better agent performance **so that** I can optimize agent behavior based on data

---

## 7. Out of Scope

- **Not a website builder:** We don't help clients build websites. We help agents navigate existing websites.
- **Not an agent builder:** We don't teach people how to write agents. That's frameworks (LangChain, AutoGen) and courses.
- **Not a full RPA platform:** We focus on agent customization + navigation. Complex workflow orchestration is other tools.
- **Not a training platform:** We don't train models. We customize prompts for existing models (ChatGPT, Claude, etc.).
- **Not general automation:** We're agent-specific. General automation/zapier-style rules are out of scope.
- **Version 1: No mobile app:** Web-only for MVP. Mobile comes Phase 2.
- **Version 1: No video/audio:** Text-based only. Multimodal interactions come Phase 2.

---

## 8. Business Model & Revenue Streams

### **Primary Revenue (70%): Software Licensing & Usage**

1. **Browser Extension / Action Mapping License**
   - Per-website map: $99-$999 one-time (popular sites pre-built, custom sites higher)
   - Monthly subscription for custom maps: $199-$999/month (unlimited updates, collaboration)
   - Enterprise unlimited: $5K-$50K/month (all maps, all updates, custom training)
   - Example: 100 organizations × $299/month = $2.99M/year
   - **Volume estimate:** $2-5M revenue Year 1

2. **Low-Code Prompt Builder License**
   - Per-agent customization: $99-$499/month (1-10 agents with custom prompts)
   - Team license: $999-$4,999/month (unlimited agents, unlimited customization)
   - Enterprise: Custom pricing ($10K-$100K/month)
   - Example: 500 organizations × $299/month = $1.8M/year
   - **Volume estimate:** $1-3M revenue Year 1

3. **Prompt Testing & Analytics**
   - Premium analytics: $499-$1,999/month (track prompt performance, A/B testing)
   - API access (integrate prompt builder into customer app): $299-$999/month
   - **Volume estimate:** $500K-$1M revenue Year 1

### **Secondary Revenue (20%): Marketplace & Professional Services**

4. **Action Map Marketplace**
   - Commission on sold maps: 20-30%
   - Premium map listings: $99-$499/month
   - Sponsored maps (featured position): $2K-$10K/month
   - **Volume estimate:** $200-500K revenue Year 1

5. **Professional Services**
   - Custom map building: $2K-$10K per complex website
   - Prompt optimization services: $1K-$5K per engagement
   - Training & onboarding: $5K-$20K per organization
   - **Volume estimate:** $500K-$1M revenue Year 1

### **Tertiary Revenue (10%): Enterprise & Data**

6. **Enterprise SaaS Features**
   - Compliance audit trails: $1K-$5K/month
   - Custom integrations (Salesforce, HubSpot): $1K-$10K/month
   - Dedicated support: $2K-$10K/month

### **Pricing Table (Year 1)**

| Tier | Monthly Cost | Features | Target Customer |
|---|---|---|---|
| Starter | $199-499 | 1-2 websites, basic prompt builder | Solo devs, small teams |
| Growth | $999-2,999 | 10+ websites, advanced analytics, collaboration | Mid-market (50-500 employees) |
| Enterprise | $10K-50K+ | Unlimited, custom integrations, dedicated support | Fortune 500 |

### **Unit Economics (Target Year 2)**
- **Gross Margin Target: 80%** (software + services)
  - COGS (hosting, support): 15% of revenue
  - Payment processing: 3% of revenue
  - Pro services: variable (30-40% COGS)
  - Total COGS: 20%, Gross margin: 80%

- **CAC & LTV**
  - Target CAC: $5K (PLG from extension + enterprise sales)
  - Target LTV: $150K+ (3-year customer lifetime, $50K/year ACV)
  - Magic number: >1.5

---

## 9. Competitive Landscape

| Competitor | Offering | Weakness |
|-----------|----------|----------|
| **Selenium / Playwright** | Web automation framework | Generic; requires coding; not agent-optimized; brittle selectors; hard to maintain |
| **Zapier / Make** | No-code workflow automation | General automation, not agent-specific; requires integrations; not for complex workflows |
| **ChatGPT Plugins** | Prompt customization | Limited to ChatGPT; no website mapping; no UI; no collaboration |
| **Copy.ai / Jasper** | Prompt templates for content | Content-focused, not action-focused; no website navigation; not for agents |

**Our Advantage:** Only platform combining semantic browser automation (maps) + low-code prompt customization specifically for autonomous agents.

---

## 10. Tech Stack Recommendation

### **Frontend**
- **Framework:** React 18 + TypeScript
- **State:** TanStack Query, Zustand
- **Browser Extension:** Manifest V3 (Chrome, Edge, Brave)
- **UI Components:** Shadcn/ui + Tailwind CSS
- **Visualization:** Mermaid (flowchart diagrams), D3.js (analytics)
- **Code Editor:** Monaco Editor (for advanced users to edit selectors/prompts)
- **Hosting:** Vercel

### **Backend**
- **Runtime:** Node.js + Fastify
- **Language:** TypeScript
- **API:** REST + WebSockets (real-time collaboration)
- **Authentication:** OAuth 2.0 (GitHub, Google, Microsoft)
- **Logging:** Winston (structured logs)

### **Database**
- **Primary:** PostgreSQL 15 (organizations, maps, prompts, versions)
- **Cache:** Redis 7 (action maps cache, user sessions)
- **Search:** Elasticsearch 8 (searchable map library, prompt templates)
- **File Storage:** S3 (map files, recordings, exports)
- **Document Store:** MongoDB (flexible prompt configurations)

### **Browser Extension Stack**
- **Framework:** React + Manifest V3
- **DOM Inspection:** Puppeteer (analyze page structure)
- **Selector Generation:** Custom algorithm (XPath + CSS selectors)
- **Recording:** DOM event listeners (capture clicks, inputs, navigation)
- **Messaging:** Chrome Extension API (extension ↔ background ↔ dashboard)

### **AI & LLM Integration**
- **Model:** OpenAI GPT-4 (prompt optimization), Claude (alternative)
- **Embedding:** OpenAI Embeddings (search similar prompts)
- **Vector DB:** Pinecone (store prompt embeddings for similarity search)
- **Prompt Optimization:** LangChain (framework for prompt engineering)

### **Infrastructure**
- **Containerization:** Docker + Kubernetes (EKS on AWS)
- **Message Queue:** Kafka (record extension events, process async)
- **Job Queue:** Bull (background jobs for selector validation, prompt testing)
- **CDN:** CloudFront (distribute extension, assets)
- **IaC:** Terraform

### **Observability**
- **APM:** Datadog (track performance)
- **Error Tracking:** Sentry (extension crashes, API errors)
- **Analytics:** Mixpanel (feature usage, user behavior)
- **Monitoring:** Prometheus + Grafana

### **Third-Party Integrations**
- **LLM APIs:** OpenAI, Anthropic, Cohere
- **Vector Search:** Pinecone, Weaviate
- **Payment:** Stripe
- **Email:** SendGrid
- **Analytics:** Amplitude
- **Git:** GitHub API (version control for maps/prompts)

---

## 11. Database Schema

### **Core Entities**

```sql
-- Organizations & Users
CREATE TABLE organizations (
  id UUID PRIMARY KEY,
  name VARCHAR(255),
  tier VARCHAR(50), -- 'starter', 'growth', 'enterprise'
  website_quota INT, -- max # of websites they can map
  prompt_quota INT, -- max # of custom prompts
  created_at TIMESTAMP
);

CREATE TABLE users (
  id UUID PRIMARY KEY,
  org_id UUID REFERENCES organizations,
  email VARCHAR(255) UNIQUE,
  role VARCHAR(50), -- 'admin', 'editor', 'viewer'
  created_at TIMESTAMP
);

-- Action Maps (Browser Automation)
CREATE TABLE action_maps (
  id UUID PRIMARY KEY,
  org_id UUID REFERENCES organizations,
  website_url VARCHAR(500), -- www.linkedin.com, app.salesforce.com
  map_name VARCHAR(255), -- 'LinkedIn Profile Visit'
  description TEXT,
  version VARCHAR(50), -- semantic versioning
  is_public BOOLEAN, -- can others see/use?
  created_by UUID REFERENCES users,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE TABLE map_actions (
  id UUID PRIMARY KEY,
  action_map_id UUID REFERENCES action_maps,
  sequence INT, -- order of actions
  action_type VARCHAR(50), -- 'click', 'fill_text', 'wait', 'navigate', 'extract_text', 'submit'
  selector VARCHAR(500), -- CSS or XPath selector
  selector_type VARCHAR(50), -- 'css', 'xpath', 'id', 'classname'
  selector_confidence DECIMAL(3, 2), -- 0.0-1.0 (how confident are we this selector is stable?)
  expected_result VARCHAR(255), -- what should happen (e.g., 'page_loads', 'button_enabled')
  fallback_selector VARCHAR(500), -- alternative selector if primary fails
  parameters JSONB, -- action-specific params (text to fill, wait time, etc.)
  created_at TIMESTAMP
);

CREATE TABLE map_recordings (
  id UUID PRIMARY KEY,
  action_map_id UUID REFERENCES action_maps,
  recording_url VARCHAR(500), -- S3 path to video/DOM trace
  duration_seconds INT,
  success BOOLEAN, -- did replay work?
  created_at TIMESTAMP
);

-- Prompts & Customization
CREATE TABLE custom_prompts (
  id UUID PRIMARY KEY,
  org_id UUID REFERENCES organizations,
  prompt_name VARCHAR(255),
  prompt_type VARCHAR(50), -- 'system', 'instruction', 'constraint', 'tone'
  version VARCHAR(50),
  base_template VARCHAR(100), -- which template was this based on?
  system_prompt TEXT, -- actual prompt text sent to agent
  company_guidelines TEXT, -- source guidelines user provided
  tone VARCHAR(50), -- 'formal', 'casual', 'technical', 'friendly'
  role_description VARCHAR(255), -- what does the agent do?
  constraints JSONB, -- things agent should NOT do
  variables JSONB, -- dynamic fields (company_name, department, etc.)
  created_by UUID REFERENCES users,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE TABLE prompt_versions (
  id UUID PRIMARY KEY,
  custom_prompt_id UUID REFERENCES custom_prompts,
  version_number INT,
  system_prompt TEXT,
  created_at TIMESTAMP,
  created_by UUID REFERENCES users
);

-- Prompt Testing & Performance
CREATE TABLE prompt_tests (
  id UUID PRIMARY KEY,
  custom_prompt_id UUID REFERENCES custom_prompts,
  test_input TEXT, -- sample user input
  test_scenario VARCHAR(100), -- scenario name
  agent_response TEXT, -- what agent returned
  test_passed BOOLEAN, -- did response meet expectations?
  feedback TEXT, -- human feedback
  created_at TIMESTAMP
);

CREATE TABLE prompt_performance (
  id UUID PRIMARY KEY,
  custom_prompt_id UUID REFERENCES custom_prompts,
  metric_date DATE,
  success_rate DECIMAL(5, 2), -- % of times agent succeeded
  average_response_time_ms INT,
  cost_per_call DECIMAL(10, 6), -- LLM cost
  user_satisfaction_score DECIMAL(3, 1), -- 1-5 stars
  improvement_suggestions TEXT,
  created_at TIMESTAMP
);

-- Marketplace
CREATE TABLE marketplace_listings (
  id UUID PRIMARY KEY,
  map_id UUID REFERENCES action_maps,
  prompt_id UUID REFERENCES custom_prompts,
  listing_type VARCHAR(50), -- 'map', 'prompt', 'template'
  listing_name VARCHAR(255),
  description TEXT,
  price DECIMAL(10, 2),
  rating DECIMAL(3, 1), -- 0-5 stars
  download_count INT,
  created_at TIMESTAMP
);

-- Collaboration & Versioning
CREATE TABLE map_comments (
  id UUID PRIMARY KEY,
  action_map_id UUID REFERENCES action_maps,
  user_id UUID REFERENCES users,
  comment_text TEXT,
  action_id UUID REFERENCES map_actions, -- comment on specific action
  created_at TIMESTAMP
);

CREATE TABLE prompt_approvals (
  id UUID PRIMARY KEY,
  custom_prompt_id UUID REFERENCES custom_prompts,
  requested_by UUID REFERENCES users,
  approved_by UUID REFERENCES users,
  approval_status VARCHAR(50), -- 'pending', 'approved', 'rejected'
  reason TEXT,
  created_at TIMESTAMP,
  approved_at TIMESTAMP
);

-- Usage & Billing
CREATE TABLE usage_logs (
  id UUID PRIMARY KEY,
  org_id UUID REFERENCES organizations,
  usage_type VARCHAR(50), -- 'map_created', 'prompt_tested', 'agent_deployed'
  resource_id UUID,
  quantity INT,
  cost DECIMAL(12, 6),
  created_at TIMESTAMP
);

-- Analytics & Performance
CREATE TABLE selector_failures (
  id UUID PRIMARY KEY,
  action_map_id UUID REFERENCES action_maps,
  map_action_id UUID REFERENCES map_actions,
  failure_reason VARCHAR(100), -- 'selector_not_found', 'timeout', 'element_not_visible'
  suggested_fix TEXT,
  frequency INT, -- # times this failed
  last_occurrence TIMESTAMP,
  created_at TIMESTAMP
);

CREATE TABLE audit_logs (
  id UUID PRIMARY KEY,
  org_id UUID REFERENCES organizations,
  action VARCHAR(100), -- 'map_created', 'prompt_updated', 'map_deployed'
  resource_type VARCHAR(50),
  resource_id UUID,
  actor_id UUID REFERENCES users,
  changes JSONB,
  created_at TIMESTAMP
);
```

---

## 12. API Endpoints

### **Action Maps**
```
POST /maps
  - Create new action map
  - Body: { map_name, website_url, description }
  - Response: { map_id, status: 'created' }

GET /maps/:map_id
  - Get map details
  - Response: { map_id, website_url, actions: [...], version, status }

POST /maps/:map_id/record
  - Start recording user interaction
  - Body: { tab_id, start_url }
  - Response: { recording_session_id, status: 'recording' }

POST /maps/:map_id/actions
  - Add action to map
  - Body: { action_type, selector, selector_type, fallback_selector, parameters }
  - Response: { action_id, sequence }

POST /maps/:map_id/playback
  - Test map by replaying recorded actions
  - Body: { test_url }
  - Response: { playback_id, status: 'running', progress: 0.5 }

GET /maps/:map_id/playback/:playback_id
  - Get playback results
  - Response: { status: 'completed', actions_succeeded, actions_failed, errors: [] }

PUT /maps/:map_id/actions/:action_id
  - Update action (edit selector, parameters)
  - Body: { selector, parameters }

DELETE /maps/:map_id/actions/:action_id
  - Delete action from map

GET /maps/:map_id/history
  - Get version history
  - Response: [ { version, created_at, created_by, changes } ]

POST /maps/:map_id/publish
  - Publish map to marketplace
  - Body: { is_public, price }

GET /maps?website_url=X
  - Search maps by website
  - Query: website_url, public_only
```

### **Prompts & Customization**
```
POST /prompts
  - Create custom prompt
  - Body: { prompt_name, base_template, company_guidelines, tone, role_description, constraints }
  - Response: { prompt_id, system_prompt, status: 'created' }

GET /prompts/:prompt_id
  - Get prompt details
  - Response: { prompt_id, prompt_name, system_prompt, tone, variables }

PUT /prompts/:prompt_id
  - Update prompt
  - Body: { system_prompt, constraints, tone }

POST /prompts/:prompt_id/test
  - Test prompt with sample input
  - Body: { test_input, test_scenario }
  - Response: { test_id, agent_response, passed: true|false }

GET /prompts/:prompt_id/tests
  - Get test history
  - Response: [ { test_input, agent_response, passed, feedback } ]

GET /prompts/:prompt_id/performance
  - Get prompt performance metrics
  - Query: metric_type (success_rate, response_time, cost), period (daily, weekly)
  - Response: { success_rate, avg_response_time, cost_per_call, trend }

POST /prompts/:prompt_id/version
  - Create new version of prompt
  - Body: { system_prompt, reason }
  - Response: { version_number, status: 'created' }

GET /prompts/:prompt_id/versions
  - Get version history
  - Response: [ { version_number, created_at, created_by, diff } ]

POST /prompts/:prompt_id/request-approval
  - Request approval for prompt changes
  - Body: { approver_id, reason }
  - Response: { approval_id, status: 'pending' }

POST /prompts/:prompt_id/approve
  - Approve prompt changes (admin endpoint)
  - Body: { approval_id }

GET /prompts/templates
  - Browse prompt templates
  - Query: industry, role_type
  - Response: [ { template_id, name, description, tone, role } ]

POST /prompts/templates/:template_id/clone
  - Clone template to create custom prompt
  - Body: { prompt_name, customizations: {...} }
```

### **Marketplace**
```
GET /marketplace/maps
  - Browse action map marketplace
  - Query: website_url, rating_min, price_max
  - Response: [ { map_id, name, website_url, rating, price, downloads } ]

GET /marketplace/prompts
  - Browse prompt templates
  - Query: industry, tone, role_type

POST /marketplace/maps/:map_id/purchase
  - Purchase map license
  - Body: { license_type: 'one_time'|'monthly' }
  - Response: { purchase_id, access_granted: true }

POST /marketplace/maps/:map_id/review
  - Rate and review map
  - Body: { rating: 5, review_text }
```

### **Admin & Compliance**
```
GET /audit-logs
  - Get audit trail
  - Query: action_type, resource_type, actor_id, date_range

POST /prompts/:prompt_id/compliance-check
  - Check if prompt meets compliance requirements
  - Body: { compliance_type: 'HIPAA'|'GDPR'|'SOC2' }
  - Response: { compliant: true|false, violations: [] }
```

---

## 13. MVP Scope (Phase 1: Weeks 1-8)

### **Week 1-2: Chrome Extension Foundation**
- [ ] Manifest V3 setup
- [ ] DOM inspector (highlight elements)
- [ ] Selector generator (auto-extract CSS + XPath)
- [ ] User interaction recording (clicks, text input, navigation)
- [ ] Basic UI (popup showing recorded actions)

### **Week 2-3: Action Map Building**
- [ ] Create action maps from recordings
- [ ] Sequence actions (step 1, step 2, etc.)
- [ ] Assign selectors to actions
- [ ] Simple playback (replay recorded actions)
- [ ] Basic dashboard (view maps, edit actions)

### **Week 4-5: Low-Code Prompt Builder**
- [ ] Form-based prompt builder (role, tone, rules)
- [ ] Pre-built prompt templates (5 common roles)
- [ ] System prompt generation
- [ ] Simple testing UI (paste input, see agent response)
- [ ] Export prompt (copy/paste to agent)

### **Week 6-7: Integration & Database**
- [ ] PostgreSQL setup for maps/prompts
- [ ] Action map versioning
- [ ] Prompt versioning
- [ ] Basic collaboration (comments on maps)
- [ ] User authentication (Google OAuth)

### **Week 8: Polish & Launch**
- [ ] E2E testing (record → map → test → deploy)
- [ ] Performance: selector detection <100ms
- [ ] Security: input validation, CORS
- [ ] Documentation (how to use extension, prompt builder)
- [ ] Launch to 3 beta customers (sales ops, engineer, ops)

### **MVP Feature Gate: What Ships**
- ✅ Chrome extension with recording + selector extraction
- ✅ Action map builder (add/edit/delete actions)
- ✅ Simple playback testing
- ✅ Low-code prompt builder (form-based)
- ✅ Prompt templates (5 roles)
- ✅ Basic versioning (maps + prompts)
- ✅ User authentication
- ❌ Marketplace (Phase 2)
- ❌ AI-powered prompt optimization (Phase 2)
- ❌ Advanced analytics (Phase 2)
- ❌ Collaboration features (Phase 2)
- ❌ Multi-browser support (Phase 2)

---

## 14. Roadmap

### **Phase 1 (Weeks 1-8): MVP - Record & Customize**
**Goal:** Prove extension + prompt builder can save time

- Week 1-2: Extension recording
- Week 2-3: Action map builder
- Week 4-5: Prompt builder (template-based)
- Week 6-7: Database + versioning
- Week 8: Testing, launch to beta

**Metrics:** 100+ maps created, 50+ prompts customized, users report 50% time savings

---

### **Phase 2 (Weeks 9-16): Collaboration & Marketplace**
**Goal:** Enable teams to share, discover, improve maps/prompts

**Features:**
- Collaborative editing (real-time map/prompt editing)
- Marketplace (publish/buy maps and prompts)
- Advanced analytics (track selector failures, prompt performance)
- AI-powered selector validation (detect broken selectors, suggest fixes)
- Prompt A/B testing (test two prompts, measure effectiveness)
- Workflow builder (visual drag-and-drop for complex sequences)
- Integration with AgentOS/Registry/Shield (deploy customized agents directly)

**Business:**
- 500+ maps created
- 200+ prompts published
- Marketplace generating revenue
- 20+ enterprise customers

**Metrics:** 500+ maps, $50K+ MRR

---

### **Phase 3 (Months 5-12): AI-Powered Customization**
**Goal:** Auto-generate maps/prompts, dominance

**Features:**
- Semantic action mapping (LLM understands website + generates map)
- Universal action language (write tasks in English, auto-adapt to any website)
- Prompt optimization engine (auto-improve prompts based on failures)
- Smart selector validation (auto-detect broken selectors, suggest replacements)
- Cross-website workflow (define workflow once, run on any variant)
- Advanced compliance (HIPAA, GDPR compliance checks built-in)
- Multi-browser support (Chrome, Firefox, Safari, Edge)
- API for non-extension browser automation

**Business:**
- 5000+ maps in marketplace
- 1000+ prompts shared
- $2M+ revenue
- Series A fundraising ($15-20M)

**Metrics:** 5000+ maps, $2M+ MRR, industry standard

---

## 15. Team Required

### **Founding Team (Month 1-3: 7 people)**

| Role | Seniority | Primary Responsibilities |
|---|---|---|
| **CEO / Founder** | Founder | Vision, fundraising, customer relationships |
| **VP Engineering / CTO** | Senior (12+ yrs) | Architecture, extension development, backend |
| **Chrome Extension Engineer** | Mid-Level (7+ yrs) | Manifest V3, DOM manipulation, recording |
| **Full-Stack Engineer** | Mid-Level (5+ yrs) | Backend APIs, database, dashboard |
| **Frontend Engineer** | Mid-Level (5+ yrs) | React dashboard, prompt builder UI, UX |
| **Product Manager** | Mid-Level (5+ yrs) | Roadmap, customer feedback, feature prioritization |
| **ML/AI Engineer** | Mid-Level (5+ yrs) | Prompt optimization, selector validation |

### **Growth Hires (Month 4-8: +5 people)**
- **Sales/BD Lead:** Enterprise customer acquisition
- **Customer Success Manager:** Onboarding, retention
- **QA Engineer:** Testing, quality assurance
- **DevOps Engineer:** Infrastructure, CI/CD
- **Support Engineer:** Customer support

### **Series A Hires (Month 9-12: +10 people)**
- VP Sales + Sales engineers
- VP Product
- 2-3 Extension engineers (multi-browser support)
- Backend engineers (scale APIs)
- Data scientist (analytics, prompt optimization)
- Compliance specialist (HIPAA, GDPR)
- Marketing + content

### **Hiring Timeline**
| Time | Headcount | Focus |
|---|---|---|
| Month 1-3 (MVP) | 7 | Extension, backend, UI |
| Month 4-6 (Scale) | 12 | Sales, support, QA |
| Month 7-9 (Growth) | 21 | Product, engineering, ops |
| Month 10-12 (Series A) | 31+ | Full org build-out |

---

## 16. Risk Register

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| **1. Chrome extension broken by website UI changes** | MEDIUM-HIGH | HIGH | Build selector validation (detect failures), suggest fixes; maintain fallback selectors; auto-test selectors weekly; educate users on maintenance |
| **2. Prompt customization too complex for non-technical users** | MEDIUM | MEDIUM | Extensive user testing; simplify UI; provide templates + examples; documentation videos; customer support for complex cases |
| **3. Competitor (Selenium + tooling, or new entrant) erodes market** | MEDIUM | MEDIUM | Focus on agent-specific value prop; build network effects (marketplace); move fast to AI features; consider strategic partnerships |
| **4. LLM hallucinations in auto-generated prompts cause issues** | LOW-MEDIUM | MEDIUM | Extensive testing of prompt generation; human review option; fallback to templates; liability disclaimers; version control |
| **5. Adoption slow (developers prefer manual Selenium)** | MEDIUM | MEDIUM | Demonstrate significant time/cost savings (case studies); partner with agent frameworks; freemium model (free extension, paid dashboard) |

### **Additional Risk Mitigations**
- **Technical:** Hire experienced browser automation engineers; extensive testing (cross-browser, cross-site); monitoring for broken selectors
- **Market:** Validate market demand in first 2 weeks (not build full product first); survey 50 prospects on willingness to pay
- **Competition:** Move fast to AI features (harder to copy than basic tool)

---

## 17. Go-to-Market Strategy

### **Phase 1 (Months 1-2): Developer-First, PMF Validation**

**Tactics:**
1. **PLG via Chrome Extension**
   - Launch extension for free (recording + basic mapping)
   - Marketing: ProductHunt, Chrome Web Store, HackerNews, Reddit
   - Target: developers already using Selenium
   - Virality: easy sharing of maps (embed link, install from Chrome Web Store)

2. **Content & Community**
   - Blog: "10x Faster Web Automation with AgentUI" (SEO, drive traffic)
   - GitHub: Open-source selector detection library (attract devs)
   - Twitter: Daily tips on CSS selectors, prompt engineering
   - Discord: Community channel for map sharing, help

3. **Direct Outreach to Developers**
   - Target: 100 developers building agents (via ProductHunt, GitHub)
   - Offer: Free year of pro tier in exchange for feedback
   - Goal: 50+ beta users, validate product-market fit

### **Phase 2 (Months 3-6): Enterprise Sales Motion**

**Tactics:**
1. **Sales Approach**
   - Hire VP Sales (enterprise SaaS background)
   - Target: VP Sales Ops, VP Operations (non-technical buyers)
   - Messaging: "Reduce training time by 80%, enable non-technical customization"
   - ROI calculator: show $ savings (engineer time, prompt customization)

2. **Partnerships**
   - Partner with Salesforce, HubSpot, Zendesk (pre-built maps for their platforms)
   - Partner with agent frameworks (LangChain, AutoGen) for native integration
   - Partner with professional services firms (implement agents for clients)

3. **Content Marketing**
   - Case studies: "How SalesForce Company cut training time from 6 weeks to 1 week"
   - Webinars: "Low-Code Prompt Engineering for Non-Technical Teams"
   - Whitepapers: "Best Practices for AI Agent Customization"

### **Phase 3 (Months 7-12): Market Dominance**

**Tactics:**
1. **Event Marketing**
   - Sponsor developer conferences (AgentConf, ICML, industry conferences)
   - Host webinar series: "Agent Customization Best Practices"
   - Thought leadership: speak at major conferences

2. **Ecosystem Development**
   - Certify partners (agencies, consultants) who build maps/prompts professionally
   - Build marketplace (sellers can monetize maps/prompts)
   - Establish as industry standard for agent UI customization

---

## 18. Success Metrics

### **Quarterly OKRs (Year 1)**

**Q1 (Months 1-3):**
- O: Achieve product-market fit
  - KR1: 1000+ extension installs
  - KR2: 500+ maps created
  - KR3: 300+ prompts customized
  - KR4: NPS >40 from beta users

- O: Launch marketplace
  - KR1: 50+ maps listed
  - KR2: First 5 paid map licenses sold

**Q2 (Months 4-6):**
- O: Enterprise customer acquisition
  - KR1: 10+ paying enterprise customers
  - KR2: $50K+ MRR
  - KR3: NPS >50

- O: Scale platform adoption
  - KR1: 5000+ maps created
  - KR2: 2000+ prompts customized
  - KR3: 10K extension installs

**Q3 (Months 7-9):**
- O: Market leadership
  - KR1: 20K extension installs
  - KR2: 500+ maps in marketplace
  - KR3: $200K+ MRR

- O: Series A readiness
  - KR1: 30+ enterprise customers
  - KR2: $500K+ MRR run-rate
  - KR3: CAC <$8K, LTV >$200K

**Q4 (Months 10-12):**
- O: Dominant market position
  - KR1: 50K extension installs
  - KR2: 50+ maps generating revenue
  - KR3: $1M+ MRR run-rate
  - KR4: Series A funding ($15-20M)

---

### **Primary Success Metrics (Dashboards)**

**Extension & Adoption:**
- Chrome extension installs (# and growth)
- Active users (DAU, WAU, MAU)
- Maps created (total, by week)
- Prompts customized (total, by week)
- Marketplace listing count

**Quality & Performance:**
- Selector accuracy (% of recorded selectors still valid after recording)
- Playback success rate (% of maps replay successfully)
- Prompt test pass rate (% of tests pass)
- User satisfaction (NPS, CSAT)

**Business Metrics:**
- MRR (monthly recurring revenue)
- ARR (annual recurring revenue, target: $1M+ by Year 1)
- CAC (cost per customer)
- LTV (lifetime value)
- Churn rate (monthly)
- Gross margin %

**Marketplace Metrics:**
- # of paid map licenses sold
- # of paid prompt templates sold
- Marketplace revenue ($)
- Top-selling maps/prompts

**Engagement:**
- Maps per user (how many does average user create?)
- Prompts per org (average customization activity)
- Replay frequency (how often do users test maps?)
- Collaboration metrics (# of comments, reviews)

---

### **How We Know It Worked (Annual Review Criteria)**

**Successful Year 1:**
- ✅ 50K+ extension installs globally
- ✅ 20K+ maps created and in use
- ✅ 10K+ custom prompts deployed
- ✅ $1M+ MRR run-rate ($12M ARR equivalent)
- ✅ 30+ enterprise customers paying $5K-$50K/month each
- ✅ NPS >50 (customers willing to recommend)
- ✅ Marketplace generating revenue ($50K+/month)
- ✅ Series A funding secured ($15-20M)
- ✅ Industry recognition (analyst reports, TechCrunch)

**Unsuccessful / Pivot Indicators:**
- ❌ <10K extension installs
- ❌ MRR <$150K or churn >5% monthly
- ❌ < 2000 maps created
- ❌ Selector failure rate >20% (product not reliable)
- ❌ NPS <30 (users not satisfied)
- ❌ No Series A interest despite strong extension adoption

---

## Appendix: The Complete Agent Economy Platform (All 5 Projects)

**Integrated Suite of Products:**

| Product | Function | TAM | Revenue Model |
|---|---|---|---|
| **AgentForge** | Training data, real-time APIs, fact-checking | $2.4B | Consumption (API calls, scenarios, fact-checks) |
| **AgentRegistry** | Identity, legal entity, finance settlement | $500M | Licensing + insurance premiums + settlement fees |
| **AgentShield** | Security, diagnostics, insurance | $8B | Insurance premiums + firewall licensing + audits |
| **AgentOS** | Operating system, simulation, robotics | $15B | Compute licensing + robot hourly rental |
| **AgentUI** | Browser automation, prompt customization | $5B | Licensing (maps + prompts) + marketplace |

**Complete Ecosystem TAM: $31B+**

**Network Effects:**
1. **AgentUI** (maps, prompts) → easier to customize agents
2. Customized agents → need **AgentForge** (data, training)
3. Agents need **AgentOS** (runtime, simulation)
4. Agents need **AgentRegistry** (identity, payments)
5. Agents need **AgentShield** (security, insurance)
6. Reinforces AgentUI (more maps needed for different workflows)

**Go-to-Market Synergies:**
- **Single sales team** selling all 5 products as integrated stack
- **Bundled pricing:** agents get better rates buying full stack
- **Cross-sell motion:** customer starts with AgentUI → expand to AgentOS → add AgentShield insurance
- **Network effect:** marketplace in AgentUI drives adoption of other products

**Competitive Moat:**
- **Data network effects:** every map, prompt, agent execution improves entire platform
- **Switching costs:** migrating all 5 services = massive switching cost
- **Defensible:** hard for competitors to replicate entire stack
- **Sticky:** agents on platform depend on all 5 services working together

---

**Document Version:** 1.0  
**Last Updated:** June 17, 2026  
**Author:** Founding Team  
**Status:** Ready for Execution
