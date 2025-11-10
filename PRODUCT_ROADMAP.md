# Absentia Technologies Product Roadmap
## AI-Driven Visual Intelligence for Mission-Critical Operations

**Version**: 2.0
**Last Updated**: November 2025
**Planning Horizon**: November 2025 - December 2027

---

## Executive Summary

Absentia Technologies is building data-driven machine learning systems for real-time vision enhancement, targeting defense, aerospace, security, and commercial sectors where visual clarity is mission-critical. This roadmap outlines our path from current MVP to product-market fit, seed funding, and early revenue generation.

**Strategic Pillars**:
1. **Data-Driven AI**: Grounded in real-world data and optical principles, not synthetic hallucination
2. **Modular Architecture**: Software-first with hardware integration flexibility
3. **Real-Time Capable**: Path to sub-second enhancement for live operational feeds
4. **Multi-Domain Excellence**: Specialized agents for atmospheric, low-light, motion, and temporal degradations
5. **Mission-Critical Focus**: Build for defense first, expand to commercial

**Current State** (November 2025):
- ✅ Working MVP: Cloud-based video enhancement platform (AWS + Modal)
- ✅ Hybrid degradation detection (Classical ML + DVD ensemble)
- ✅ 5 core enhancements (low-light, derain, dehaze, deblur, denoise)
- ✅ Chat-based interface with natural language enhancement requests
- ✅ Basic user authentication and video management
- ❌ No paying customers yet
- ❌ No external funding yet
- ❌ Pre-revenue stage

**12-Month Goals** (November 2026):
- **Seed Round**: Raise $1M-$2M by Q2 2026
- **First Customers**: 10-20 paying customers (mix of commercial + defense POCs)
- **Monthly Revenue**: $5K-$15K MRR
- **Product Validation**: MYSTIC orchestration prototype validated with users
- **Team**: Grow from 3 founders to 8-10 employees

**24-Month Vision** (November 2027):
- **Series A Position**: $500K-$1M ARR, ready for $5M-$10M Series A
- **Defense Traction**: 3-5 defense contracts or SBIR Phase II awards
- **Real-Time Capability**: Streaming enhancement operational (<1s latency)
- **Team**: 20-25 employees
- **Market Validation**: Clear product-market fit in 2-3 verticals

---

## Table of Contents

1. [Current Reality Check](#current-reality-check)
2. [Vision & Mission](#vision--mission)
3. [Market Opportunity](#market-opportunity)
4. [Product Strategy](#product-strategy)
5. [Detailed Roadmap (Nov 2025 - Dec 2027)](#detailed-roadmap)
6. [Go-to-Market Strategy](#go-to-market-strategy)
7. [Funding Strategy](#funding-strategy)
8. [Team Building Plan](#team-building-plan)
9. [Success Metrics & Milestones](#success-metrics--milestones)
10. [Risk Management](#risk-management)

---

## Current Reality Check

### What We Actually Have (November 2025)

**Technical Foundation**:
- T3 Stack web application (Next.js, tRPC, Prisma, NextAuth)
- AWS S3 integration for video storage
- Modal integration for GPU compute (serverless)
- 5 enhancement algorithms deployed:
  - Low-light enhancement
  - Derain
  - Dehaze
  - Deblur
  - Denoise
- Hybrid degradation detection system:
  - Classical weak learners (brightness, blur, haze, rain/snow) - ~5s processing
  - DVD integration for AI-powered analysis - ~30-60s processing
  - AdaBoost ensemble combining both approaches
- Chat interface with OpenAI integration
- Basic video upload/download workflow

**Team**:
- 3 co-founders (technical background)
- No additional employees
- No advisors or board yet

**Funding**:
- Bootstrapped or minimal friends & family
- Estimated runway: 6-9 months at current burn
- No institutional investors

**Customers**:
- 0 paying customers
- Perhaps 5-10 beta testers (academic contacts, personal network)
- No revenue

**Infrastructure Costs**:
- AWS: ~$200-500/month
- Modal: ~$100-300/month (based on usage)
- OpenAI API: ~$50-200/month
- Total monthly burn: ~$5K-$10K (mostly founder time + minimal infrastructure)

### What We Don't Have (Critical Gaps)

**Product Gaps**:
- ❌ No production-grade API (just internal tRPC)
- ❌ No real-time streaming capability
- ❌ No enterprise features (SSO, RBAC, audit logs)
- ❌ No on-premise deployment option
- ❌ No formal SLA or support structure
- ❌ No MYSTIC orchestration (just hardcoded logic)
- ❌ No billing/payment integration
- ❌ No usage analytics or monitoring dashboard
- ❌ No mobile app or field-ready interface

**Market Gaps**:
- ❌ No validated pricing model
- ❌ No case studies or testimonials
- ❌ No defense industry relationships
- ❌ No certifications (FedRAMP, CMMC, etc.)
- ❌ No partnerships with hardware vendors
- ❌ No brand recognition

**Operational Gaps**:
- ❌ No sales process or pipeline
- ❌ No customer success playbook
- ❌ No legal entity structure optimized for defense
- ❌ No contracts templates or procurement experience
- ❌ No security certifications (SOC 2, etc.)

### Honest Assessment

**Strengths**:
- Strong technical foundation with working MVP
- Unique hybrid approach (classical + AI) provides fast feedback
- Data-driven models reduce hallucination risk
- Modular architecture allows rapid iteration

**Weaknesses**:
- No customers or revenue to validate market need
- Unknown product-market fit
- Limited resources (people, money, time)
- No defense industry connections or experience
- Long sales cycles in target markets (6-18 months)

**Opportunities**:
- Defense budget growth for AI/ISR technologies
- Commercial satellite industry expanding rapidly
- Growing forensic video enhancement market
- Autonomous vehicle companies need robust perception

**Threats**:
- Large defense contractors could build in-house
- Well-funded competitors (Topaz, DxO) could pivot to our space
- Defense procurement complexity and timelines
- Regulatory hurdles (ITAR, FedRAMP)

---

## Vision & Mission

### Vision
**"Eliminate visual uncertainty in mission-critical operations through data-driven AI, enabling perfect clarity in the world's most challenging environments."**

### Mission (Next 24 Months)
Validate and scale a real-time vision enhancement platform that:
- Proves ROI for defense and commercial customers
- Achieves product-market fit in 2-3 core verticals
- Builds sustainable competitive moats through IP and customer relationships
- Generates $500K-$1M ARR by end of 2027

### Core Principles
1. **Customer First**: Build what customers will pay for, not what's technically cool
2. **Data Grounded**: Every enhancement driven by real-world data and measurable improvements
3. **Fast Feedback**: Classical ML gives instant results; AI refines over time
4. **Focus**: Say no to 90% of opportunities; dominate 1-2 verticals first
5. **Lean Operation**: Stay capital efficient; prove revenue before scaling team

---

## Market Opportunity

### Initial Target Markets (Prioritized by Accessibility)

#### 1. **Security & Law Enforcement** (Immediate Focus - Month 1-6)
**Why First**:
- Shorter sales cycles (3-6 months vs. 12-18 for defense)
- Smaller deal sizes = easier to close first customers
- Less regulatory complexity (no ITAR, FedRAMP not required)
- Existing pain point: CCTV footage often unusable as evidence

**Target Customers**:
- Municipal police departments (50K+ population cities)
- Private security firms
- Corporate security teams
- Insurance companies (fraud investigation)

**Initial Use Cases**:
- Enhance low-light CCTV footage for investigations
- Clean up body camera footage for evidence
- Restore archived footage from old systems
- Real-time monitoring enhancement (future)

**Estimated Deal Size**: $500-$5K/month per customer
**Sales Cycle**: 2-4 months
**Realistic First Year Target**: 5-10 customers, $30K-$60K ARR

#### 2. **Film & Media Production** (Month 3-9)
**Why Second**:
- Clear ROI: save money on reshoots due to weather/lighting issues
- Project-based billing (easier to start with one-off projects)
- No regulatory complexity
- Tech-savvy buyers who understand AI value

**Target Customers**:
- Independent VFX studios
- Documentary filmmakers
- Content creators (YouTube, streaming platforms)
- News organizations (archival footage restoration)

**Initial Use Cases**:
- Fix archival footage with rain/haze/low-light issues
- Salvage takes with unexpected weather
- Enhance drone footage
- Restore old film/video content

**Estimated Deal Size**: $1K-$10K per project (one-time) or $500-$2K/month subscription
**Sales Cycle**: 1-3 months
**Realistic First Year Target**: 10-20 projects, $50K-$100K revenue

#### 3. **Defense & Government (Proof-of-Concept Phase)** (Month 6-18)
**Why Third** (despite being long-term focus):
- Extremely long sales cycles (12-24 months)
- Complex procurement requirements
- Requires security certifications
- Need existing customers as proof points

**Initial Approach**:
- Apply for SBIR/STTR grants (non-dilutive funding)
- Seek pilot programs through prime contractors
- Build relationships through conferences (SOFIC, AUSA)
- Target smaller agencies/units first (local National Guard, etc.)

**Target First Engagements**:
- SBIR Phase I: $50K-$150K (6-9 month projects)
- Pilot programs: $25K-$100K
- POC contracts: $50K-$200K

**Realistic 24-Month Target**: 1-2 SBIR awards, 1-2 pilot programs

#### 4. **Commercial Satellite Imagery** (Month 12-24)
**Why Fourth**:
- Requires significant technical maturity (geospatial formats, etc.)
- High-value deals but long sales cycles
- Need proven technology at scale

**Defer Until**: Product stability, initial revenue, technical team growth

### Market Sizing (Realistic TAM/SAM/SOM)

**TAM (Total Addressable Market)**: $10B+
- Defense ISR systems: $5B/year
- Commercial satellite imaging: $3B/year
- Video surveillance market: $2B/year

**SAM (Serviceable Addressable Market)**: $500M
- AI-enhanced video analysis subset
- Customers who need data-driven enhancement solutions

**SOM (Serviceable Obtainable Market - 3 years)**: $10M
- Security & Law Enforcement: $5M
- Media Production: $3M
- Defense POCs & SBIR: $2M

**Year 1 Realistic Target**: $100K-$200K revenue
**Year 2 Realistic Target**: $500K-$1M ARR
**Year 3 Realistic Target**: $2M-$5M ARR

---

## Product Strategy

### Product Tiers (Realistic Timeline)

#### **Phase 1: Absentia Essentials** (Nov 2025 - Jun 2026)
**Status**: MVP exists, needs productization
**Target**: Early adopters, beta customers, design partners
**Pricing**: Free for design partners → $99-$499/month (starting Q2 2026)

**Core Features**:
- Web-based video upload (max 500MB, 10min videos)
- 5 core enhancements with default parameters
- Hybrid degradation detection (classical + DVD)
- Email support (24-48 hour response)
- Basic usage dashboard
- Download enhanced videos

**Development Focus (Next 6 Months)**:
- ✅ Stripe integration for billing
- ✅ Usage limits and quotas
- ✅ Public REST API (v1)
- ✅ Python SDK
- ✅ Comprehensive documentation
- ✅ Basic analytics dashboard
- ✅ Customer onboarding flow

**Success Metric**: 10-20 paying customers by June 2026

#### **Phase 2: Absentia Professional** (Jul 2026 - Dec 2026)
**Target**: Small teams, agencies, production companies
**Pricing**: $499-$1,999/month

**Additional Features**:
- Team collaboration (5-10 users)
- API access with higher limits (1,000 videos/month)
- Priority email + chat support (4-hour response)
- Batch processing (upload 10-50 videos at once)
- Custom parameter tuning
- MYSTIC orchestration (alpha/beta)
- 4K video support
- Webhook integrations

**Development Focus**:
- Multi-tenancy architecture
- MYSTIC prototype (LangGraph + GPT-4o)
- Higher resolution video processing
- Background job queue (BullMQ + Redis)
- Customer success playbook

**Success Metric**: $20K-$50K MRR by December 2026

#### **Phase 3: Absentia Enterprise** (Q1 2027 - Q4 2027)
**Target**: Large organizations, government agencies, defense
**Pricing**: $5K-$25K/month + custom contracts

**Additional Features**:
- SSO/SAML integration
- On-premise deployment option (Docker/K8s)
- Dedicated support + SLA (99.9% uptime)
- Advanced MYSTIC orchestration
- Custom model training
- Audit logs and compliance reports
- Real-time streaming (beta)
- API rate limits: 10K+ requests/day

**Development Focus**:
- Enterprise security features
- SOC 2 Type 1 certification
- Real-time processing architecture
- Edge deployment containers
- Defense compliance groundwork

**Success Metric**: $100K+ MRR by December 2027

---

## Detailed Roadmap

### **Phase 1: Survival & Validation (Nov 2025 - Feb 2026)**
**Goal**: Get first paying customers, validate pricing, extend runway

#### November 2025 (Month 1)
**Focus**: Productize MVP, close first design partners

**Milestones**:
- [ ] Add Stripe payment integration
- [ ] Create pricing page (3 tiers: Starter $99, Pro $499, Enterprise custom)
- [ ] Build basic usage dashboard (videos processed, credits used)
- [ ] Write API documentation (README.md → proper docs site)
- [ ] Create demo videos showing before/after
- [ ] Launch simple landing page with value proposition
- [ ] Reach out to 20 security/police contacts (warm intros if possible)
- [ ] Apply to 2-3 SBIR/STTR programs

**Metrics**:
- 3-5 design partners onboarded (free access for feedback)
- Website traffic: 100-200 visits
- Burn rate: <$8K/month

#### December 2025 (Month 2)
**Focus**: Iterate based on feedback, close first paid customer

**Milestones**:
- [ ] Implement feedback from design partners (top 3 requests)
- [ ] Build email notification system (job complete, quota warnings)
- [ ] Add usage limits enforcement (tier-based)
- [ ] Create sales materials (one-pager, case study template)
- [ ] Launch beta on Product Hunt or HackerNews
- [ ] Attend local law enforcement tech conference (if available)
- [ ] Close first $99-$499/month customer

**Metrics**:
- 1-2 paying customers ($100-$500 MRR)
- 10-15 active beta users
- Net Promoter Score: 40+

#### January 2026 (Month 3)
**Focus**: Build repeatable sales motion, improve product

**Milestones**:
- [ ] Launch public REST API (v1.0)
- [ ] Release Python SDK (pip install absentia)
- [ ] Add batch processing (upload multiple videos)
- [ ] Create customer onboarding checklist
- [ ] Develop simple pitch deck for seed funding
- [ ] Start conversations with 3-5 seed funds
- [ ] Close 2-3 more customers

**Metrics**:
- 3-5 paying customers ($500-$1.5K MRR)
- API usage: 500-1,000 videos/month
- Customer retention: 90%+

#### February 2026 (Month 4)
**Focus**: Seed fundraising, MYSTIC prototype

**Milestones**:
- [ ] Begin MYSTIC orchestration development (LangGraph)
- [ ] Prototype multi-agent system (Analyzer, Planner, Executor)
- [ ] Add 4K video support (tile-based processing)
- [ ] Launch customer referral program
- [ ] Active seed fundraise (target: $1M-$2M)
- [ ] Close 3-5 more customers
- [ ] Start building email nurture sequence

**Metrics**:
- 6-10 paying customers ($1.5K-$3K MRR)
- Seed term sheets in negotiation
- Churn: <10%

---

### **Phase 2: Seed Funding & Product-Market Fit (Mar 2026 - Aug 2026)**
**Goal**: Close seed round, achieve $10K MRR, validate MYSTIC, hire first employees

#### March 2026 (Month 5)
**Focus**: Close seed round, make first hires

**Milestones**:
- [ ] Close seed round ($1M-$2M at $5M-$8M valuation)
- [ ] Hire first engineer (full-stack or ML)
- [ ] Hire first GTM hire (sales/BD or customer success)
- [ ] Move to proper office/co-working space
- [ ] Launch MYSTIC alpha (10 select customers)
- [ ] Double down on working channels (security or media)

**Metrics**:
- 10-15 paying customers ($3K-$5K MRR)
- Runway extended to 18-24 months
- Team: 3 founders + 2 employees

#### April 2026 (Month 6)
**Focus**: Scale what's working, improve core product

**Milestones**:
- [ ] Launch team collaboration features
- [ ] Add webhook support for job notifications
- [ ] MYSTIC beta (all Pro tier customers)
- [ ] Create first case study (successful customer)
- [ ] Start content marketing (blog, technical articles)
- [ ] Close first $1K+ MRR customer

**Metrics**:
- 15-20 paying customers ($5K-$8K MRR)
- MYSTIC adoption: 30-40% of customers trying it
- Support tickets: <20/week

#### May 2026 (Month 7)
**Focus**: SBIR applications, defense pilots

**Milestones**:
- [ ] Submit 3-5 SBIR/STTR proposals
- [ ] Attend SOFIC or regional defense conference
- [ ] Partner with 1-2 prime contractors for pilots
- [ ] Launch Adobe Premiere Pro plugin (alpha)
- [ ] Add advanced parameter tuning UI
- [ ] Hire ML engineer (focus on real-time optimization)

**Metrics**:
- 20-25 paying customers ($8K-$12K MRR)
- Team: 3 founders + 3-4 employees
- First SBIR Phase I award (maybe)

#### June 2026 (Month 8)
**Focus**: Hit $10K MRR milestone, enterprise features

**Milestones**:
- [ ] Reach $10K MRR (major milestone)
- [ ] Launch SSO/SAML integration
- [ ] Build audit log system
- [ ] Begin SOC 2 Type 1 preparation
- [ ] MYSTIC production launch (all customers)
- [ ] Close first enterprise deal ($2K-$5K/month)

**Metrics**:
- 25-30 paying customers ($10K-$15K MRR)
- Enterprise tier: 1-2 customers
- Team: 6-7 people

#### July 2026 (Month 9)
**Focus**: Real-time architecture planning

**Milestones**:
- [ ] Design real-time streaming architecture
- [ ] Prototype WebRTC ingestion
- [ ] Begin TensorRT model optimization
- [ ] Hire DevOps/infrastructure engineer
- [ ] Launch customer success program (monthly check-ins)
- [ ] Expand to second vertical (media or defense)

**Metrics**:
- 30-35 paying customers ($12K-$18K MRR)
- Customer health score: 70%+ "green"
- Team: 7-8 people

#### August 2026 (Month 10)
**Focus**: Operational excellence, prepare for Series A narrative

**Milestones**:
- [ ] Implement comprehensive monitoring (Prometheus + Grafana)
- [ ] Launch status page for transparency
- [ ] Create Series A pitch deck (preliminary)
- [ ] Real-time streaming proof of concept
- [ ] First defense pilot program begins
- [ ] Premiere Pro plugin beta launch

**Metrics**:
- 35-40 paying customers ($15K-$22K MRR)
- Uptime: 99.5%+
- API latency: <5s for batch processing

---

### **Phase 3: Scale & Series A Prep (Sep 2026 - Dec 2027)**
**Goal**: Reach $50K MRR, prove unit economics, position for Series A

#### September 2026 - December 2026 (Months 11-14)
**Focus**: Scale sales, launch enterprise tier, expand team

**Key Milestones**:
- Launch on-premise deployment option (Docker Compose)
- SOC 2 Type 1 certification achieved
- Real-time streaming beta (select customers)
- Hire sales leader (first sales hire)
- Expand to 12-15 employees
- First SBIR Phase II award ($1M-$1.5M)
- Adobe plugin reaches 1,000+ downloads

**Metrics by Dec 2026**:
- 60-80 paying customers
- $30K-$50K MRR
- Team: 12-15 employees
- Burn: $150K-$200K/month (covered by revenue + SBIR)
- NRR (Net Revenue Retention): 110%+

#### Q1 2027 (Months 15-17)
**Focus**: Real-time launch, defense traction

**Key Milestones**:
- Real-time streaming production launch
- First classified defense contract
- Kubernetes/Helm charts for enterprise deployment
- Expand to 18-20 employees
- Begin FedRAMP Moderate process (if defense traction)

**Metrics by Mar 2027**:
- 100-120 customers
- $60K-$80K MRR
- First $10K+ MRR enterprise customer

#### Q2 2027 (Months 18-20)
**Focus**: Series A preparation

**Key Milestones**:
- Cross $100K MRR threshold (annualizing to $1.2M)
- Demonstrate strong unit economics (LTV/CAC > 3)
- 3-5 enterprise contracts
- 2-3 defense contracts or SBIR Phase II
- Begin Series A conversations

**Metrics by Jun 2027**:
- $80K-$120K MRR
- 150+ customers
- Team: 20-22 employees

#### Q3-Q4 2027 (Months 21-26)
**Focus**: Series A close, aggressive growth

**Key Milestones**:
- Close Series A ($8M-$15M)
- Launch MYSTIC 2.0 with advanced orchestration
- Edge deployment (NVIDIA Jetson support)
- Expand to 30-35 employees
- International expansion begins (UK/EU)

**Metrics by Dec 2027**:
- $150K-$200K MRR (annualizing to $1.8M-$2.4M ARR)
- 200-250 customers
- Series A closed, runway to profitability or Series B

---

## Go-to-Market Strategy

### Customer Acquisition (First 12 Months)

#### Channel 1: Direct Outreach (Highest Priority)
**Target**: 50-100 warm/cold outreach per month

**Tactics**:
- LinkedIn outreach to security directors, VFX supervisors
- Email campaigns to municipal police departments
- Warm introductions through advisors/investors
- Conference attendance (local security, film festivals)

**Expected CAC**: $500-$1,500
**Expected Conversion**: 2-5% (1-2 customers per month initially)

#### Channel 2: Content Marketing
**Target**: Establish thought leadership

**Tactics**:
- Technical blog posts (data-driven enhancement approaches, case studies)
- YouTube demos (before/after comparisons)
- GitHub open-source tools (build community)
- Participate in Reddit, HackerNews discussions

**Expected Timeline**: 3-6 months to see traction
**Expected CAC**: $200-$800 (mostly time investment)

#### Channel 3: Product-Led Growth
**Target**: Self-service free trial → paid conversion

**Tactics**:
- 7-day free trial (generous limits)
- In-app education and onboarding
- Email drip campaigns
- Usage-based upgrade prompts

**Expected Conversion**: 10-20% trial → paid
**Expected CAC**: $100-$400

#### Channel 4: Partnerships
**Target**: Leverage existing distribution

**Tactics**:
- Adobe Exchange (Premiere Pro plugin)
- VMS integrations (Genetec, Milestone)
- Prime contractor partnerships (for defense)
- Academic partnerships (research collaborations)

**Expected Timeline**: 6-12 months to bear fruit
**Expected CAC**: Variable, often $0 (revenue share instead)

### Pricing Strategy

#### Tier 1: Starter ($99/month)
- 50 videos/month (up to 5 min each)
- 1 user
- 5 core enhancements
- Email support (48-hour response)
- Web interface only

**Target**: Individual professionals, small agencies

#### Tier 2: Professional ($499/month)
- 250 videos/month (up to 15 min each)
- 5 users
- All enhancements + MYSTIC orchestration
- Priority support (8-hour response)
- API access (500 requests/month)
- 4K video support
- Webhook integrations

**Target**: Small teams, production companies, police departments

#### Tier 3: Enterprise (Custom, starting at $2,500/month)
- Unlimited videos (fair use policy)
- Unlimited users
- Custom parameters + model training
- Dedicated support + SLA
- On-premise deployment option
- SSO/SAML
- Custom integrations
- Real-time streaming (when available)

**Target**: Large organizations, government agencies

#### Usage-Based Add-Ons
- Extra videos: $2 per video
- Higher resolution (8K): +$1 per video
- Expedited processing: +$5 per video
- Archive storage: $0.10/GB/month

### Sales Process

#### Inbound Leads
1. Free trial signup → automated onboarding email
2. Day 3: Check-in email (need help?)
3. Day 6: Upgrade prompt (trial ending soon)
4. Day 10: Win-back campaign (if churned)

#### Outbound Leads
1. Initial outreach (email/LinkedIn)
2. Demo call (30 min, show live enhancement)
3. Free trial for 14 days
4. Follow-up at day 7 and day 12
5. Close or nurture

#### Enterprise Sales
1. Discovery call (understand requirements)
2. Technical deep dive (2-hour workshop)
3. POC/pilot (30-60 days, paid)
4. Contract negotiation
5. Onboarding + training

**Expected Sales Cycle**:
- Starter/Pro: 1-2 weeks
- Enterprise: 2-6 months
- Defense: 6-18 months

---

## Funding Strategy

### Pre-Seed / Bootstrapping (Current - Feb 2026)
**Target**: Extend runway to seed round

**Sources**:
- Founder savings
- Friends & family (if needed): $50K-$150K
- Early customer revenue: $5K-$20K MRR
- SBIR Phase I grants: $50K-$150K (if awarded)

**Goal**: Reach $3K-$5K MRR and 10-15 customers before raising seed

### Seed Round (Mar-Apr 2026)
**Target**: $1M-$2M at $5M-$8M post-money valuation

**Investor Profile**:
- Enterprise SaaS focused funds
- Defense tech investors (if traction)
- AI/ML focused seed funds
- Strategic angels from target industries

**Target Investors**:
- Craft Ventures (enterprise SaaS)
- Contrary Capital (technical founders)
- Haystack (early stage)
- Lux Capital (deep tech, defense)
- Shield Capital (defense focus)
- Two Sigma Ventures (AI/ML)
- Industry angels from Lockheed, Palantir, etc.

**Use of Funds** ($1.5M example):
- Engineering team (3-4 hires): $600K/year
- Sales/GTM (2 hires): $300K/year
- Operations & infrastructure: $200K/year
- Marketing & conferences: $100K/year
- Legal, compliance, admin: $100K/year
- Buffer: $200K
**Runway**: 18-24 months to Series A metrics

**Required Metrics**:
- $3K-$5K MRR
- 10-15 paying customers
- 20-30% MoM growth for 2-3 months
- <10% churn
- Working product used daily

### Series A (Q2-Q3 2027)
**Target**: $8M-$15M at $30M-$50M post-money valuation

**Required Metrics**:
- $100K+ MRR ($1.2M ARR)
- 150-200 customers
- NRR: 110%+
- Gross margin: 70%+
- LTV/CAC: 3-5x
- Clear path to $10M ARR in 12-18 months

**Target Investors**:
- Andreessen Horowitz (enterprise)
- Bessemer (cloud/SaaS)
- Insight Partners (growth equity)
- Scale Venture Partners
- Lux Capital (if defense traction strong)

**Use of Funds** ($12M example):
- Engineering (10-15 hires): $2.5M/year
- Sales & GTM (8-10 hires): $2M/year
- Customer success (3-5 hires): $500K/year
- Marketing: $500K/year
- Infrastructure & security: $500K/year
- Compliance (FedRAMP, etc.): $300K/year
- Admin, legal: $200K/year
- Buffer: $1.5M
**Runway**: 24-30 months to profitability or Series B

---

## Team Building Plan

### Current Team (Nov 2025)
- **Founder 1** (CEO): Vision, fundraising, partnerships
- **Founder 2** (CTO): Architecture, ML engineering
- **Founder 3** (CPO): Product, design, customer success

### Hire 1 (Mar 2026) - Full-Stack Engineer
**Why**: Need to move faster on product development
**Responsibilities**: API development, frontend features, infrastructure
**Compensation**: $120K-$150K + 0.5-1.0% equity

### Hire 2 (Mar 2026) - Sales/BD Lead
**Why**: Founders can't scale outbound sales alone
**Responsibilities**: Outbound prospecting, demos, closing deals
**Compensation**: $80K-$100K base + $40K-$60K commission + 0.5-0.75% equity

### Hire 3 (May 2026) - ML Engineer
**Why**: Need specialized expertise for real-time optimization
**Responsibilities**: Model optimization, TensorRT, MYSTIC development
**Compensation**: $140K-$170K + 0.5-1.0% equity

### Hire 4 (Jun 2026) - Customer Success Manager
**Why**: Need to reduce churn and expand accounts
**Responsibilities**: Onboarding, support, expansion, renewals
**Compensation**: $70K-$90K + 0.25-0.5% equity

### Hire 5 (Jul 2026) - DevOps/Infrastructure Engineer
**Why**: Need reliability and scaling expertise
**Responsibilities**: Monitoring, deployments, on-prem packaging
**Compensation**: $130K-$160K + 0.5-0.75% equity

### Hires 6-10 (Aug-Dec 2026)
- Backend engineer (API scaling)
- Frontend engineer (UI/UX improvements)
- Technical writer / Developer advocate
- Sales development rep (SDR)
- Part-time CFO / Finance lead

### Team Size Targets
- **Jun 2026**: 6-7 people
- **Dec 2026**: 12-15 people
- **Jun 2027**: 18-22 people
- **Dec 2027**: 30-35 people (post Series A)

---

## Success Metrics & Milestones

### North Star Metric
**Annual Recurring Revenue (ARR)**

### Key Milestones

| Milestone | Target Date | Status |
|-----------|-------------|--------|
| First paying customer | Dec 2025 | 🎯 |
| $1K MRR | Jan 2026 | 🎯 |
| $5K MRR | Mar 2026 | 🎯 |
| Seed round closed | Apr 2026 | 🎯 |
| $10K MRR | Jun 2026 | 🎯 |
| $25K MRR | Oct 2026 | 🎯 |
| $50K MRR | Dec 2026 | 🎯 |
| $100K MRR | Jun 2027 | 🎯 |
| Series A closed | Sep 2027 | 🎯 |
| $200K MRR | Dec 2027 | 🎯 |

### Monthly KPIs (Track Religiously)

**Growth Metrics**:
- MRR (Monthly Recurring Revenue)
- New customers (count)
- MoM growth rate (target: 15-25%)
- Customer acquisition cost (CAC)
- Average revenue per account (ARPA)

**Retention Metrics**:
- Gross churn rate (target: <5% monthly)
- Net revenue retention (target: >100%)
- Customer health score (% green, yellow, red)
- Support ticket volume and resolution time

**Product Metrics**:
- Videos processed per day
- Average processing time
- API latency (p50, p95, p99)
- Enhancement quality score (user ratings)
- MYSTIC adoption rate (% of users)
- Uptime (target: 99.5%+)

**Financial Metrics**:
- Gross margin (target: 70%+ by end of Year 1)
- Burn rate
- Runway (months)
- LTV/CAC ratio (target: 3x+ for Series A)

### Quarterly OKRs (Example - Q1 2026)

**Objective 1: Achieve Product-Market Fit**
- KR1: Reach $5K MRR by end of Q1
- KR2: Close 15 paying customers
- KR3: Achieve 90%+ customer retention

**Objective 2: Validate MYSTIC Orchestration**
- KR1: Launch MYSTIC alpha to 10 beta customers
- KR2: 50%+ of beta users prefer MYSTIC over manual
- KR3: Document 3 case studies showing 20%+ quality improvement

**Objective 3: Secure Seed Funding**
- KR1: Pitch 20 seed investors
- KR2: Receive 3-5 term sheets
- KR3: Close $1.5M-$2M round by end of March

---

## Risk Management

### Technical Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| **MVP quality issues** | Medium | High | Extensive beta testing, gradual rollout, fast iteration |
| **Modal/AWS downtime** | Low | High | Multi-cloud backup plan, status page transparency |
| **Real-time latency not achievable** | Medium | Medium | Start with "fast batch" (<10s), defer true real-time to Year 2 |
| **MYSTIC doesn't improve quality** | Medium | Medium | Keep manual mode, make MYSTIC optional, iterate based on data |
| **Security breach** | Low | Critical | Basic security audit, insurance, incident response plan |

### Market Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| **Can't find paying customers** | Medium | Critical | Pivot to different vertical, adjust pricing, improve product |
| **Sales cycles too long** | High | High | Focus on SMB/mid-market first, not enterprise/defense initially |
| **Competitive pressure** | Medium | Medium | Move fast, build customer relationships, differentiate on data-driven approach |
| **Defense procurement too hard** | High | Medium | Use SBIR as wedge, partner with primes, be patient (multi-year) |

### Financial Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| **Can't raise seed** | Medium | Critical | Revenue-first approach, consider revenue-based financing |
| **Burn too high** | Medium | High | Strict budget, delay hires if revenue misses, consider grants |
| **Runway runs out** | Low | Critical | Milestone-based fundraising, always keep 6+ months runway |
| **Customers don't renew** | Medium | High | Obsessive customer success, fix product gaps quickly |

### Operational Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| **Co-founder conflict** | Low | Critical | Clear roles, regular communication, vesting schedules |
| **Key hire quits** | Medium | Medium | Build redundancy, good culture, competitive comp |
| **Regulatory surprise** | Low | High | Legal counsel early, stay informed on ITAR/export controls |

### Mitigation Strategy: De-Risk Quarterly

**Q4 2025 (Nov-Dec)**: Technical risk
- Get 5-10 beta users
- Fix critical bugs
- Validate core value proposition

**Q1 2026 (Jan-Mar)**: Market risk
- Close first 10 paying customers
- Validate pricing
- Prove repeatability

**Q2 2026 (Apr-Jun)**: Financial risk
- Close seed round
- Extend runway to 18-24 months
- Achieve $10K MRR

**Q3-Q4 2026**: Execution risk
- Build team (hire 8-10 people)
- Scale processes
- Maintain quality at volume

---

## Realistic 12-Month Plan Summary

### Nov 2025
- **Focus**: Productize MVP
- **Goal**: 3-5 design partners
- **Spend**: ~$8K

### Dec 2025
- **Focus**: First paying customer
- **Goal**: $100-$500 MRR
- **Spend**: ~$8K

### Jan 2026
- **Focus**: Build sales motion
- **Goal**: $1.5K MRR, launch API
- **Spend**: ~$10K

### Feb 2026
- **Focus**: Fundraise + MYSTIC prototype
- **Goal**: $3K MRR, seed term sheets
- **Spend**: ~$10K

### Mar 2026
- **Focus**: Close seed, first hires
- **Goal**: $5K MRR, 2 employees
- **Spend**: ~$25K (new hires)

### Apr 2026
- **Focus**: MYSTIC beta, case studies
- **Goal**: $8K MRR
- **Spend**: ~$30K

### May 2026
- **Focus**: SBIR submissions, hiring
- **Goal**: $10K MRR, 3-4 employees
- **Spend**: ~$40K

### Jun 2026
- **Focus**: Enterprise features
- **Goal**: $15K MRR
- **Spend**: ~$50K

### Jul-Aug 2026
- **Focus**: Scale operations
- **Goal**: $20K-$25K MRR
- **Spend**: ~$60K/month

### Sep-Oct 2026
- **Focus**: Real-time prototype, defense pilots
- **Goal**: $30K-$40K MRR
- **Spend**: ~$75K/month

### Nov-Dec 2026
- **Focus**: Year-end push, Series A prep
- **Goal**: $50K MRR, 60+ customers
- **Spend**: ~$100K/month

**12-Month Summary**:
- Revenue: $0 → $50K MRR (600K ARR run-rate)
- Customers: 0 → 60-80
- Team: 3 → 12-15
- Funding: $0 → $1.5M-$2M raised
- Burn: $8K/mo → $100K/mo (covered by revenue + raised capital)

---

## Conclusion

This roadmap is grounded in reality: we're a pre-revenue, unfunded startup with a working MVP. The path forward is:

**Short-term (6 months)**:
- Validate market need with 10-15 paying customers
- Prove we can sell and retain customers
- Build minimum viable sales and product processes
- Raise $1.5M-$2M seed round

**Medium-term (12-18 months)**:
- Scale to $50K MRR with repeatable sales motion
- Build core team (12-15 people)
- Launch MYSTIC and enterprise features
- Achieve strong unit economics

**Long-term (24 months)**:
- Position for Series A ($100K+ MRR)
- Expand into defense with real traction
- Prove we can be a category leader

**The key**: Focus relentlessly on customers who will pay, build what they need, and prove unit economics. Everything else is a distraction.

**Success looks like**: $50K MRR, 60-80 happy customers, 15 employees, and a clear path to $1M ARR by end of 2026. That positions us for a strong Series A in 2027.

**Failure looks like**: Chasing too many opportunities, building features nobody wants, running out of money before product-market fit.

We choose success through discipline, focus, and customer obsession.

---

## Appendix: Critical Assumptions

This roadmap assumes:
1. **Customer acquisition works**: We can close 2-5 customers per month starting Q1 2026
2. **Product quality sufficient**: Current MVP is good enough that customers will pay and renew
3. **Fundraising viable**: Seed market conditions allow for defense/AI company raises
4. **Team execution**: Founders can recruit, manage, and retain good people
5. **No catastrophic failures**: No major security breach, legal issue, or co-founder departure
6. **Competition manageable**: No well-funded competitor launches identical product

If any assumption breaks, we adjust:
- **Can't get customers**: Pivot vertical or pricing
- **Can't raise**: Go revenue-funded, slower growth
- **Can't hire**: Stay lean longer, outsource more
- **Competition emerges**: Differentiate harder on data-driven approach, move upmarket, or consolidate

---

**Next Review**: End of each month for first 6 months, then quarterly
**Owner**: CEO (with input from CTO and CPO)
**Distribution**: Investors (when fundraising), team (quarterly), board (when formed)

**Version Control**:
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Nov 2025 | Founders | Initial optimistic roadmap |
| 2.0 | Nov 2025 | Claude Code | Realistic pre-seed roadmap |
