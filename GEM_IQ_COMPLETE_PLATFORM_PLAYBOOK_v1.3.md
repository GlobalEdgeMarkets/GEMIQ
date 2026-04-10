# GEM IQ Intelligence Platform — Complete Playbook
## All 8 Assessments · Full Specification · Shareable Knowledge Base

**Organization:** GlobalEdgeMarkets (GEM)
**Owner:** Alex Romanovich · alexr@globaledgemarkets.com
**HubSpot Portal:** 46485313
**Document Version:** 1.3 · April 2026 (Build & Launch Strategy update)
**Status:** 3 Live · 5 Phase 1 Build (Q2 2026) · Central Hub + Dashboard in build

---

## About This Document

This is the complete, authoritative playbook for the GEM IQ Intelligence Platform — a productized ecosystem of AI-powered industry diagnostic assessments. Each assessment converts GEM's consulting expertise into a standardized, scalable digital product that generates qualified leads, benchmark data, and recurring client engagement at scale.

This document is designed to be shared with:
- **Lovable** — for frontend build specifications
- **GitHub** — as repository knowledge and README source
- **HubSpot** — as integration reference for workflow and property setup
- **Central Hub API** — `api.globaledgemarkets.com/v1/iq` — the single submission endpoint that all 8 assessments POST to
- **Central Dashboard** — `dashboard.globaledgemarkets.com` — the unified KPI monitoring interface
- **New team members and partners** — for onboarding and context

**Architecture version note (v1.1):** This version replaces the original per-assessment HubSpot Forms API model with a Central Hub architecture. All 8 assessments now submit to one endpoint. The Hub normalizes, deduplicates, and routes to HubSpot. Any references to direct HubSpot Forms API submission in individual assessment sections are superseded by this architecture.

**v1.2 note:** Infrastructure correction — all references to Vercel replaced with Supabase Edge Functions (Hub API) and Lovable hosting (Dashboard). The canonical stack is Lovable + Supabase + GoDaddy. No Vercel in use.

**v1.3 note:** Build & Launch Strategy formalized. Three parallel tracks defined (see section below). Lovable project naming convention established (`-v2` suffix for Hub-integrated remixes). TariffIQ dimension model decision (8-dim vs. 5-dim consolidation) documented as open pending decision.

---

## Table of Contents

### Platform Foundation
- [Platform Overview & Strategy](#platform-overview--strategy)
- [The Productization Thesis](#the-productization-thesis)
- [Universal Architecture Standards](#universal-architecture-standards)
- [Central Hub Architecture](#central-hub-architecture) ⭐ New in v1.1
- [HubSpot Integration Standards](#hubspot-integration-standards)
- [Pricing Architecture](#pricing-architecture)
- [Shared Technology Stack](#shared-technology-stack)
- [Build & Launch Strategy](#build--launch-strategy) ⭐ New in v1.3

### Live Assessments (3)
- [Assessment 1: ReadinessIQ](#assessment-1-readinessiq)
- [Assessment 2: TariffIQ](#assessment-2-tariffiq)
- [Assessment 3: UXReadiness](#assessment-3-uxreadiness)

### Phase 1 Build — Q2 2026 (5)
- [Assessment 4: LogisticsIQ](#assessment-4-logisticsiq)
- [Assessment 5: HealthTechIQ](#assessment-5-healthtechiq)
- [Assessment 6: VentureIQ](#assessment-6-ventureiq)
- [Assessment 7: CommerceIQ](#assessment-7-commerceiq)
- [Assessment 8: TechServicesIQ](#assessment-8-techservicesiq)

### Appendices
- [Complete HubSpot Property Reference](#appendix-a-complete-hubspot-property-reference)
- [Shared Component Library Spec](#appendix-b-shared-component-library-spec)
- [B2B ScoreApp Case Studies Reference](#appendix-c-b2b-scoreapp-case-studies-reference)
- [Phase 1 Launch Checklist](#appendix-d-phase-1-launch-checklist)
- [Combined Revenue Projections](#appendix-e-combined-revenue-projections)
- [Central Hub & Dashboard Specification](#appendix-f-central-hub--dashboard-specification) ⭐ New in v1.1

---

---

## Build & Launch Strategy

**Version 1.3 — Parallel Track Model (April 2026)**

The platform operates on three simultaneous tracks. Existing live tools generate leads and revenue while the Hub architecture is built and integrated.

---

### Track A — Originals Stay Live (Revenue Now)

The three existing assessments continue operating in their current form on their original Lovable projects. HubSpot marketing campaigns activate immediately against the contacts already in the system.

| Assessment | Domain | HubSpot Action |
|---|---|---|
| ReadinessIQ | readinessiq.globaledgemarkets.com | Activate tier-based email sequences for existing contacts |
| TariffIQ | tariffiq.globaledgemarkets.com | Activate workflows · Add $297 Tier 1 premium report upsell |
| UXReadiness | uxreadiness.globaledgemarkets.com | Wire HubSpot form (GUID: `02a2f127-4b8f-4342-bf45-776a48b97ae6`) · Activate workflows |

**These originals are not touched from a code perspective during this phase.** They run independently until the Hub is ready.

---

### Track B — v2 Remixes (Hub-Ready Versions)

Each live assessment is remixed (copied) in Lovable with a `-v2` suffix. The v2 versions are built to integrate with the Central Hub from day one — replacing the direct HubSpot Forms API calls with `submitToCentralHub()`.

| Original Project | v2 Remix Project | Hub Integration |
|---|---|---|
| `readinessiq` | `readinessiq-v2` | `submitToCentralHub()` replacing Forms API |
| `tariffiq` | `tariffiq-v2` | `submitToCentralHub()` replacing Forms API |
| `uxreadiness` | `uxreadiness-v2` | `submitToCentralHub()` — no existing HubSpot code to replace |

**Cutover plan:** Once the Hub is live and v2 versions are QA'd, the GoDaddy CNAME for each subdomain is repointed from the original Lovable project to the v2 project. Originals are then deleted. Zero downtime, no URL changes for users.

---

### Track C — Hub + New Assessments (Build in Parallel)

The Central Hub (`gem-iq-hub`) and Central Dashboard (`gem-iq-dashboard`) are built as new Lovable projects simultaneously with Track B. The 5 Phase 1 assessments (LogisticsIQ, HealthTechIQ, VentureIQ, CommerceIQ, TechServicesIQ) are built as Hub-native from day one — no legacy model, no cutover required.

| Lovable Project | Domain | Notes |
|---|---|---|
| `gem-iq-hub` | api.globaledgemarkets.com | Supabase Edge Function · Hub API · retry queue · metrics endpoint |
| `gem-iq-dashboard` | dashboard.globaledgemarkets.com | React app · polls Hub metrics endpoint · GEM team access only |
| `logisticsiq` | logisticsiq.globaledgemarkets.com | Hub-native from day one |
| `healthtechiq` | healthtechiq.globaledgemarkets.com | Hub-native from day one |
| `ventureiq` | ventureiq.globaledgemarkets.com | Hub-native from day one |
| `commerceiq` | commerceiq.globaledgemarkets.com | Hub-native from day one |
| `techservicesiq` | techservicesiq.globaledgemarkets.com | Hub-native from day one |

---

### Complete Lovable Account Structure (13 Projects)

| # | Project Name | Domain | Track | Status |
|---|---|---|---|---|
| 1 | `readinessiq` | readinessiq.globaledgemarkets.com | A (original — stay live) | ✅ Live |
| 2 | `tariffiq` | tariffiq.globaledgemarkets.com | A (original — stay live) | ✅ Live |
| 3 | `uxreadiness` | uxreadiness.globaledgemarkets.com | A (original — stay live) | ✅ Live |
| 4 | `readinessiq-v2` | — (not yet live) | B (Hub-ready remix) | 🔨 Build |
| 5 | `tariffiq-v2` | — (not yet live) | B (Hub-ready remix) | 🔨 Build |
| 6 | `uxreadiness-v2` | — (not yet live) | B (Hub-ready remix) | 🔨 Build |
| 7 | `gem-iq-hub` | api.globaledgemarkets.com | C (Hub) | 🔨 Build |
| 8 | `gem-iq-dashboard` | dashboard.globaledgemarkets.com | C (Dashboard) | 🔨 Build |
| 9 | `logisticsiq` | logisticsiq.globaledgemarkets.com | C (Hub-native) | 🔨 Phase 1 |
| 10 | `healthtechiq` | healthtechiq.globaledgemarkets.com | C (Hub-native) | 🔨 Phase 1 |
| 11 | `ventureiq` | ventureiq.globaledgemarkets.com | C (Hub-native) | 🔨 Phase 1 |
| 12 | `commerceiq` | commerceiq.globaledgemarkets.com | C (Hub-native) | 🔨 Phase 1 |
| 13 | `techservicesiq` | techservicesiq.globaledgemarkets.com | C (Hub-native) | 🔨 Phase 1 |

**Note:** Projects 1–3 (originals) will be deleted after Track B cutover. Final steady-state is 10 projects.

---

# PLATFORM FOUNDATION

---

## Platform Overview & Strategy

### What Is the GEM IQ Intelligence Platform?

A productized ecosystem of AI-powered industry diagnostic tools that converts GEM's consulting expertise into standardized, scalable, replicable digital products. Each assessment:

1. **Diagnoses** a specific, quantifiable industry problem (like TariffIQ scores duty exposure)
2. **Scores** the respondent across 5 dimensions on a 100-point scale
3. **Segments** them into 3 tiers (At Risk / Developing / Optimized)
4. **Delivers** instant personalized results with specific recommendations
5. **Routes** them through the Central Hub (`api.globaledgemarkets.com/v1/iq/submit`) which normalizes, deduplicates, and fires HubSpot workflows
6. **Converts** them from anonymous visitors to qualified leads to paying clients

### The TariffIQ Formula (Applied to All 8 Assessments)

> **Specific pain** (duty costs = up to 20% of trade spend)
> + **AI-powered instant scoring** (no consultant required)
> + **Clear service follow-on** (tariff engineering → GEM engagement)
> = **Scalable top-of-funnel product**

Every assessment in this ecosystem uses this exact formula. The pain changes. The scoring dimensions change. The follow-on services change. The formula does not.

### Complete Platform Portfolio

| # | Assessment | Domain | Industry | Status |
|---|-----------|--------|----------|--------|
| 1 | ReadinessIQ | readinessiq.globaledgemarkets.com | Market Entry · Nordic & US expansion | ✅ Live |
| 2 | TariffIQ | tariffiq.globaledgemarkets.com | Supply Chain · Tariff & trade optimization | ✅ Live |
| 3 | UXReadiness | uxreadiness.globaledgemarkets.com | Digital & UI/UX maturity | ✅ Live |
| 4 | LogisticsIQ | logisticsiq.globaledgemarkets.com | Logistics · Freight · 3PL · Supply Chain | 🔨 Phase 1 |
| 5 | HealthTechIQ | healthtechiq.globaledgemarkets.com | HealthTech · Medical Devices · Life Sciences | 🔨 Phase 1 |
| 6 | VentureIQ | ventureiq.globaledgemarkets.com | Investors · PE/VC · Startups seeking capital | 🔨 Phase 1 |
| 7 | CommerceIQ | commerceiq.globaledgemarkets.com | Retail · E-Commerce · D2C · Marketplaces | 🔨 Phase 1 |
| 8 | TechServicesIQ | techservicesiq.globaledgemarkets.com | IT Services · Software Dev · MSP · Consulting | 🔨 Phase 1 |

---

## The Productization Thesis

GEM's own productization practice page defines the goal as: *"taking a capability or service used internally or externally and developing it into a standard, tested, likely packaged, and hopefully marketed product."*

The IQ ecosystem is GEM's own productization strategy in practice.

### GEM's 6-Stage Framework vs. The IQ Ecosystem

| Stage | GEM's Framework | IQ Ecosystem Reality |
|-------|----------------|---------------------|
| 1. Identify | Service with market potential | Tariff exposure, market entry readiness, UX maturity — each a known GEM service converted into a scored diagnostic |
| 2. MVP | Prototype testable product | ReadinessIQ, TariffIQ, UXReadiness are live MVPs with real completions |
| 3. Define Features | Customer requirements + competitive analysis | 5 scoring dimensions per tool = the product features |
| 4. Pricing Models | Value-based pricing | Freemium ($0) → Premium Report ($97–$497) → Consulting ($3K–$25K+) → License ($5K–$50K/yr) |
| 5. Marketing | USP, target audience, distribution | Each IQ domain = its own SEO-optimized brand property with standalone traffic |
| 6. Scale Up | Expand distribution, improve features | 8 tools across 10 industry verticals = the scaling plan |

### Supporting Research (from GEM's productization page)

- Companies focused on productization have **3.5× higher revenue growth** (McKinsey)
- **87% of executives** say productization is important to growth strategy (Accenture)
- Successfully monetized digital services achieve **15–20% higher EBITDA margins** (Accenture)
- Assessment scorecards convert at **30–50%** vs. 3–10% for static PDF lead magnets (ScoreApp)

### Three Platform Moats

**1. Data network effect** — Every completion adds to GEM's proprietary benchmark dataset. After 1,000 TariffIQ completions, GEM owns the most comprehensive duty exposure benchmark in existence. No competitor can buy this — they'd have to build the funnel first.

**2. Expertise encapsulation** — Each scoring model encodes GEM's consulting IP. The product gets smarter as the team refines the rubric — without adding headcount.

**3. SEO compounding** — 8 standalone subdomain properties, each targeting specific industry + AI readiness keywords. High-intent, low-competition long-tail terms building organic traffic over 12–18 months.

---

## Universal Architecture Standards

Every assessment in the GEM IQ platform follows these non-negotiable standards.

### Assessment Structure
- **Questions:** 18–24 per assessment (~8–10 minutes to complete)
- **Scoring:** 5 dimensions × 20 points = 100-point total scale
- **Tiers:** At Risk (0–39) · Developing (40–69) · Optimized/Leading (70–100)
- **Conditional logic:** Company/role type routing adapts 4–8 questions per respondent path

### Result Tiers (Universal Naming Convention)

| Score | Tier Name | Tone | Primary CTA |
|-------|-----------|------|-------------|
| 0–39 | At Risk / Exposed / Vulnerable | Urgent, supportive | "Book a 30-minute [X] Review" — free |
| 40–69 | Developing / Building / Transitioning | Constructive, optimistic | "Get your Premium [X] Report" — $197–$247 |
| 70–100 | Optimized / Leading / IP-Led | Affirming, ambitious | "Book a [X] Strategy Session" — calendar link |

### Scoring Dimension Convention
All 5 dimensions score 0–20 each. Never more than 5 dimensions. Never fewer than 4. Each dimension maps directly to at least one GEM product SKU.

---

---

## Central Hub Architecture

**v1.1 Architecture Change:** All 8 assessments now submit to a single Central Hub endpoint instead of posting directly to HubSpot's Forms API. This is the most significant architectural decision in the platform.

### The Problem with 8 Separate Integrations (v1.0)

| v1.0 Problem | Impact |
|---|---|
| 8 assessments × direct HubSpot Forms API | 8 separate form submissions with no coordination |
| 5 workflows × 8 assessments = 40+ workflows | Maintenance nightmare, impossible to manage consistently |
| No contact deduplication | John Smith takes TariffIQ + LogisticsIQ = 2 separate contacts |
| No cross-platform intelligence | No visibility into multi-assessment patterns |
| No unified monitoring | Zero single view of platform performance |
| Single point of failure per assessment | If one assessment breaks, it fails silently |

### The Central Hub Solution (v1.1)

```
Assessment completes
        ↓
POST api.globaledgemarkets.com/v1/iq/submit
{
  assessment_name: "LogisticsIQ",
  email: "john@company.com",
  score: 67,
  tier: "developing",
  dimension_1_score: 14,   // mapped to gem_logistics_route_score
  dimension_2_score: 12,   // mapped to gem_logistics_lastmile_score
  dimension_3_score: 18,   // mapped to gem_logistics_visibility_score
  dimension_4_score: 11,   // mapped to gem_logistics_sustainability_score
  dimension_5_score: 12,   // mapped to gem_logistics_workforce_score
  segment_field_1: "3PL",
  segment_field_2: "50-500",
  utm_source: "linkedin",
  completion_timestamp: "2026-04-15T14:32:00Z"
}
        ↓
Central Hub (Supabase Edge Function — gem-iq-hub Lovable project):
  1. Validate payload schema
  2. Map dimension_1-5 → assessment-specific HubSpot property names
  3. Search HubSpot for existing contact by email (deduplication)
  4. Upsert contact via HubSpot Contacts API (PATCH if exists, POST if new)
  5. Fire HubSpot Custom Event → triggers correct smart workflow
  6. Log to dashboard DB
  7. Return 200 (or queue for retry on failure)
        ↓
HubSpot: One unified contact with all assessment history across tools
Dashboard: Real-time KPI update within 2 minutes
```

### Central Hub Submission Template (replaces HubSpot Forms API)

```javascript
// Used by ALL 8 assessments — submit to Central Hub, not HubSpot directly
const submitToCentralHub = async (formData, scores, assessmentConfig) => {
  const payload = {
    // Contact info
    assessment_name:       assessmentConfig.name,
    email:                 formData.email,
    first_name:            formData.firstName,
    last_name:             formData.lastName,
    company:               formData.company,

    // Universal scoring
    score:                 scores.total,
    tier:                  scores.tier,         // "at_risk" | "developing" | "optimized"
    service_category:      assessmentConfig.serviceCategory,

    // Dimension scores (Hub maps these to assessment-specific HubSpot properties)
    dimension_1_score:     scores.dimensions[0],
    dimension_2_score:     scores.dimensions[1],
    dimension_3_score:     scores.dimensions[2],
    dimension_4_score:     scores.dimensions[3],
    dimension_5_score:     scores.dimensions[4],

    // Assessment-specific segment fields
    segment_field_1:       formData.segmentField1,   // e.g. company type
    segment_field_2:       formData.segmentField2,   // e.g. size band

    // Source tracking
    utm_source:            getUTMParam('utm_source'),
    utm_medium:            getUTMParam('utm_medium'),
    referrer:              document.referrer,
    completion_timestamp:  new Date().toISOString()
  };

  return fetch('https://api.globaledgemarkets.com/v1/iq/submit', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload)
  });
};
```

### Dimension Score Mapping Table (Hub's normalization layer)

| Assessment | dim_1 → | dim_2 → | dim_3 → | dim_4 → | dim_5 → |
|---|---|---|---|---|---|
| ReadinessIQ | gem_readiness_tech_score | gem_readiness_market_score | gem_readiness_ops_score | gem_readiness_regulatory_score | gem_readiness_marketing_score |
| TariffIQ | gem_tariff_hts_score | gem_tariff_duty_score | gem_tariff_structure_score | gem_tariff_compliance_score | gem_tariff_technology_score |
| UXReadiness | gem_ux_design_score | gem_ux_performance_score | gem_ux_experience_score | gem_ux_accessibility_score | gem_ux_conversion_score |
| LogisticsIQ | gem_logistics_route_score | gem_logistics_lastmile_score | gem_logistics_visibility_score | gem_logistics_sustainability_score | gem_logistics_workforce_score |
| HealthTechIQ | gem_healthtech_governance_score | gem_healthtech_data_score | gem_healthtech_compliance_score | gem_healthtech_workflow_score | gem_healthtech_expansion_score |
| VentureIQ | gem_venture_tech_score | gem_venture_revenue_score | gem_venture_team_score | gem_venture_market_score | gem_venture_international_score |
| CommerceIQ | gem_commerce_conversion_score | gem_commerce_personalization_score | gem_commerce_data_score | gem_commerce_omnichannel_score | gem_commerce_international_score |
| TechServicesIQ | gem_techsvc_ai_adoption_score | gem_techsvc_ip_score | gem_techsvc_business_model_score | gem_techsvc_positioning_score | gem_techsvc_international_score |

### Contact Deduplication

On every submission the Hub checks HubSpot for an existing contact with the same email before creating a new one:
- **Contact exists** → PATCH: add new assessment scores alongside existing ones. One person taking TariffIQ + LogisticsIQ = one unified contact with complete cross-assessment history.
- **Contact is new** → POST: create contact with all properties from this submission.

This is only possible through the Central Hub. It cannot be achieved with direct Forms API submissions.

### Retry Queue

If HubSpot returns 429 (rate limit) or 5xx: the Hub stores the payload in a Supabase PostgreSQL retry table (gem-iq-hub project) with exponential backoff (1 min → 5 min → 15 min → 1 hr). A pg_cron job runs every 5 minutes and retries queued rows. No submission is ever lost. All retries are logged to the dashboard sync log.

### Before vs After

| | v1.0 (Direct) | v1.1 (Central Hub) |
|---|---|---|
| HubSpot submission endpoint | Forms API (8 form GUIDs) | Contacts API (via Hub) |
| HubSpot workflows | 40+ (5 per assessment) | 8 smart workflows (1 per assessment) |
| Contact deduplication | None | Full email-based deduplication |
| Cross-assessment intelligence | Impossible | Native (one contact record) |
| Platform monitoring | None | Real-time dashboard |
| Failed submission handling | Silent failure | Retry queue, zero lost |
| Adding a new assessment | 5 new workflows + new form | Add to mapping table, done |

---

## HubSpot Integration Standards

### Universal Contact Properties (All 8 Assessments)

These properties exist on HubSpot portal 46485313 and are used by every assessment. They are written by the Central Hub, not by individual assessment submissions.

| Property Name | Type | Values |
|--------------|------|--------|
| `gem_assessment_tool` | String | ReadinessIQ, TariffIQ, UXReadiness, LogisticsIQ, HealthTechIQ, VentureIQ, CommerceIQ, TechServicesIQ |
| `gem_assessment_score` | Number | 0–100 |
| `gem_score_tier` | Enumeration | at_risk, developing, optimized |
| `gem_service_category` | Enumeration | 13 categories |
| `gem_complexity_tier` | Enumeration | LOW, STD, ADV, STR, FL, HR |
| `gem_ai_enhanced` | Enumeration | Core, Assisted, None |
| `gem_delivery_mode` | Enumeration | Remote, In-Person, Hybrid |
| `gem_assessment_date` | Date | ISO 8601 |

### Consolidated Workflow Structure (8 total — one per assessment)

**⚠️ v1.1 change:** Replaced 40+ individual workflows with 8 smart workflows. Each is triggered by a HubSpot Custom Event fired by the Central Hub — not by form submissions.

**Each smart workflow operates identically across all tiers:**

**Workflow trigger:** Custom Event `gem_assessment_completed` WHERE `gem_assessment_tool = [AssessmentName]`

**Within the workflow, branch by `gem_score_tier`:**

Branch → `at_risk`: Create 48-hour follow-up task · enroll in 12-email educational sequence · set `gem_complexity_tier = STD`

Branch → `developing`: Send premium report offer within 2 hours ($197–$247) · enroll in 6-email sequence · set deal to "Assessment Qualified" if email opened

Branch → `optimized`: Send calendar link within 1 hour · set `lifecyclestage = marketingqualifiedlead` · assign to senior advisor

**Assessment-specific branches (within each workflow):** Add one additional branch for the critical dimension alert (e.g., LogisticsIQ workflow: if `gem_logistics_sustainability_score < 8` → enroll in EU CSRD mini-sequence)

### Universal Email Sequence Structure (unchanged)

**At Risk (12 emails / 45 days)**
- Emails 1–3: What your score means + immediate context
- Emails 4–6: Educational content per weakest dimension
- Emails 7–9: Peer comparison and industry data
- Emails 10–11: Soft CTA and case study
- Email 12: Final offer / re-engagement

**Developing (6 emails / 21 days)**
- Email 1: Score explanation + premium report offer
- Emails 2–4: Dimension-specific resources
- Email 5: Strategy session CTA
- Email 6: Competitive benchmarking summary

**Optimized (3 emails / 7 days)**
- Email 1: Affirm + next frontier
- Email 2: Strategy session CTA (calendar link)
- Email 3: Advanced service introduction

---

## Pricing Architecture

### 4-Tier Monetization Stack

| Tier | Name | Price | What It Is |
|------|------|-------|-----------|
| 0 | Freemium | $0 | Full assessment + scored results + HubSpot lead capture |
| 1 | Premium Report | $97–$497 | AI-generated full report with benchmarks, peer comparison, 90-day plan |
| 2 | Consulting Engagement | $3K–$25K+ | Strategy session, roadmap, implementation |
| 3 | Licensed Platform | $5K–$50K/yr | White-label IQ tools for PE firms, associations, and consulting networks |

### Tier 1 Pricing by Assessment

| Assessment | Premium Report Price |
|-----------|---------------------|
| ReadinessIQ | $197 |
| TariffIQ | $297 |
| UXReadiness | $197 |
| LogisticsIQ | $197 |
| HealthTechIQ | $247 |
| VentureIQ | $197 |
| CommerceIQ | $197 |
| TechServicesIQ | $247 |

---

## Shared Technology Stack

**Account model (v1.2):** All 10 projects (8 assessments + gem-iq-hub + gem-iq-dashboard) live under a single Lovable account. Each project has its own Supabase instance. The gem-iq-hub project's Supabase Edge Functions serve as the platform API layer. No Vercel account is required.

| Layer | Tool | Notes |
|-------|------|-------|
| Frontend build | Lovable (React · Supabase) | All 10 projects under one Lovable account |
| Version control | GitHub | One repo per assessment + shared `gem-iq-core` library |
| **Central Hub API** | **`api.globaledgemarkets.com/v1/iq`** | **Supabase Edge Function inside gem-iq-hub Lovable project** |
| **Central Dashboard** | **`dashboard.globaledgemarkets.com`** | **Separate Lovable project — polls Hub metrics Edge Function** |
| Hub data store | Supabase PostgreSQL (gem-iq-hub project) | `iq_submissions` table · retry queue · pg_cron |
| CRM & marketing automation | HubSpot portal 46485313 | Contacts API + Custom Events API (via Hub) · 8 consolidated workflows |
| Payments | Stripe | One product per Tier 1 report per assessment |
| AI report generation | Claude API (`claude-sonnet-4-20250514`) | Called server-side on Tier 1 purchase |
| Analytics | HubSpot tracking code + Google Analytics 4 | |
| DNS | GoDaddy CNAME per subdomain → each Lovable project CDN URL | |

### Shared Component Library: `gem-iq-core`

```
gem-iq-core/
├── components/
│   ├── ScoreEngine.js           # Universal 5-dimension scoring (0–100)
│   ├── CentralHubConnector.js   # ⭐ v1.1: POSTs to api.globaledgemarkets.com/v1/iq/submit
│   ├── StripeConnector.js       # Tier 1 payment processing
│   ├── ClaudeReportGen.js       # AI report generation with prompt templates
│   ├── ResultsPage.jsx          # Universal results (parameterized by tier + assessment)
│   └── ScoreRadarChart.jsx      # 5-dimension spider chart
├── styles/
│   └── gem-iq-base.css          # Shared base styles + CSS variables
└── utils/
    ├── scoring.js               # Dimension aggregation
    └── hubspot-fields.js        # Property name constants (used by Hub mapping layer)
```

**Note (v1.1):** `HubSpotConnector.js` is replaced by `CentralHubConnector.js`. Assessments POST to the Central Hub — never to HubSpot directly. The Hub handles all HubSpot communication.

### Standard Environment Variables (All Projects)

```
VITE_HUB_ENDPOINT=https://api.globaledgemarkets.com/v1/iq/submit
VITE_ASSESSMENT_NAME=<assessment name>
VITE_ASSESSMENT_PREFIX=<property prefix: logistics, healthtech, venture, commerce, techsvc>
VITE_STRIPE_PUBLISHABLE_KEY=<from Stripe dashboard>
VITE_ANTHROPIC_API_KEY=<for Claude report generation>
VITE_GA4_MEASUREMENT_ID=<from Google Analytics>

# Removed in v1.1 (no longer needed — Hub handles HubSpot):
# VITE_HUBSPOT_PORTAL_ID=46485313
# VITE_HUBSPOT_FORM_GUID=<unique per assessment>
```

---

# LIVE ASSESSMENTS (3)

---

## Assessment 1: ReadinessIQ

**Domain:** `readinessiq.globaledgemarkets.com`
**Status:** ✅ Live
**HubSpot conversion event prefix:** `ReadinessIQ`
**Completions to date:** 7 (4 organic search, 2 offline, 1 direct)

### Overview

ReadinessIQ assesses a company's readiness to enter or expand into the US and Nordic markets. It scores organizations across technology readiness, market preparation, operational maturity, regulatory compliance, and digital marketing capability — then routes qualified prospects into GEM's market entry and growth services.

**The hook:** *"Are you ready to enter the US or Nordic market? Most companies think they are. ReadinessIQ reveals the gaps they don't know they have."*

### Target Audience (ICP)

- **Primary:** CEOs/Founders of EU/Nordic companies ($1M–$100M revenue) planning US market entry; US companies expanding into Nordic/EU markets
- **Secondary:** Heads of International Expansion, VPs of Business Development at mid-market companies
- **Geography:** Nordic countries (Sweden, Finland, Norway, Denmark), EU, US
- **Stage:** Seed through Series C, or bootstrapped with proven product-market fit

### 5 Scoring Dimensions

| Dimension | Max | Description |
|-----------|-----|-------------|
| Technology & Digital Readiness | 20 | Tech stack maturity, digital infrastructure, AI adoption |
| Market & Competitive Readiness | 20 | ICP clarity, competitive differentiation, GTM strategy |
| Operational Readiness | 20 | Team capacity, process maturity, scalability |
| Regulatory & Compliance Readiness | 20 | GDPR, local regulatory compliance, legal entity |
| Digital Marketing & Sales Readiness | 20 | Content strategy, ABM capability, CRM maturity |

### Score Tiers

| Score | Tier | CTA |
|-------|------|-----|
| 0–39 | Not Ready | Book a 30-minute Market Entry Diagnostic |
| 40–69 | Building | Get full ReadinessIQ Report ($197) + 90-day readiness plan |
| 70–100 | Ready | Book a Market Entry Strategy Session |

### GEM Service Follow-On Mapping

| Low Score Area | Service |
|----------------|---------|
| Technology | GEM-TEC-INT-ADV · GEM-DTX-STR-STD |
| Market readiness | GEM-MKT-ENT-FL · GEM-STR-ICP-ADV |
| Operational | GEM-OPS-SAL-STD · GEM-BD-PIL-STD |
| Regulatory | GEM-STR-COMP-ADV · GEM-OPS-DOC-STD |
| Digital marketing | GEM-EML-STR-ADV · GEM-CNT-STR-STD |

### HubSpot Properties

```
gem_assessment_tool = "ReadinessIQ"
gem_readiness_tech_score = [0–20]
gem_readiness_market_score = [0–20]
gem_readiness_ops_score = [0–20]
gem_readiness_regulatory_score = [0–20]
gem_readiness_marketing_score = [0–20]
gem_readiness_target_market = [dropdown: US | Nordic | EU | Other]
gem_readiness_company_stage = [dropdown: Seed | Series A | Series B | Series C+ | Bootstrapped]
```

### Current Live Data (April 2026)

| Contact | Source | Lifecycle | Event |
|---------|--------|-----------|-------|
| Joonas Harjamäki (joonas@maria.io) | Organic Search | SQL | Results |
| Kasey Snyder | Offline | SQL | Market Results |
| Anastasia Shaidiuk | Offline | Evangelist | Market Results |
| Stephanie Anderson | Offline | SQL | Market Results |
| liangmengke@hotmail.com | Organic Search | Lead | Market Results |
| ane4ka.dnepr@gmail.com | Organic Search | Lead | Maturity Report |
| corpcross@gmail.com | Direct | Lead | Maturity Report |

### Immediate Actions Needed
- [ ] Add Tier 1 premium report upsell ($197)
- [ ] Build and activate all 5 HubSpot workflows
- [ ] Create 3 segmented email sequences (21 total emails)
- [ ] Connect dimension scores to HubSpot as individual properties

---

## Assessment 2: TariffIQ

**Domain:** `tariffiq.globaledgemarkets.com`
**Engineering service:** `services.globaledgemarkets.com/en-us/tariff-engineering`
**Status:** ✅ Live (in testing — 4 completions, primarily internal)
**HubSpot conversion event prefix:** `TariffIQ`

### Overview

TariffIQ scores a company's tariff exposure and trade cost optimization potential. It identifies duty classification risks, supply chain trade cost inefficiencies, and compliance gaps — then routes prospects into GEM's tariff engineering and supply chain services.

**The hook:** *"Most importers don't know their actual duty exposure until it hits. TariffIQ calculates it in 8 minutes and shows you exactly where to save 10–20% on trade costs."*

**The formula that works:** TariffIQ is the proof of concept for the entire platform. It solves a specific, quantifiable pain (duty costs), uses AI to score it instantly, and leads to a high-value engagement (tariff engineering retainer). Every other IQ tool replicates this formula in a different industry.

### Target Audience (ICP)

- **Primary:** VP/Director of Supply Chain, Logistics, or Procurement at importers ($10M+ import spend)
- **Secondary:** CFOs of manufacturing or retail companies with significant import activity; Trade compliance officers; Customs brokers and 3PLs
- **Geography:** US, Canada, EU — companies with cross-border trade activity
- **Exposure types:** US tariffs (Section 301, Section 232), EU customs duties, HS classification risk

### 5 Scoring Dimensions

| Dimension | Max | Description |
|-----------|-----|-------------|
| HTS Classification Accuracy | 20 | Classification risk and review frequency |
| Duty Optimization Awareness | 20 | Knowledge of available duty reduction programs |
| Supply Chain Trade Structure | 20 | Trade route optimization and supplier diversification |
| Compliance Posture | 20 | Audit readiness, documentation, broker relationships |
| Technology & Automation | 20 | Trade management systems and AI adoption |

### Score Tiers

| Score | Tier | Label | CTA |
|-------|------|-------|-----|
| 0–39 | At Risk | Reactive | Free Tariff Risk Review + calendar link |
| 40–69 | Developing | Developing | TariffIQ Premium Report ($297) |
| 70–100 | Optimized | Strategic | Tariff Engineering Strategy Session |

### GEM Service Follow-On Mapping

| Low Score Area | Service |
|----------------|---------|
| HTS Classification | GEM-TRF-ENG-ADV (Tariff Engineering) |
| Duty Optimization | GEM-TRF-OPT-STR |
| Trade Structure | GEM-OPS-SC-ADV (Supply Chain Strategy) |
| Compliance | GEM-STR-COMP-ADV |
| Technology | GEM-TEC-INT-STD |

### HubSpot Properties

```
gem_assessment_tool = "TariffIQ"
gem_tariff_hts_score = [0–20]
gem_tariff_duty_score = [0–20]
gem_tariff_structure_score = [0–20]
gem_tariff_compliance_score = [0–20]
gem_tariff_technology_score = [0–20]
gem_tariff_annual_import_spend = [dropdown: <$1M | $1M–$10M | $10M–$50M | $50M+]
gem_tariff_primary_origin = [dropdown: China | EU | Mexico | Canada | Other]
```

### Current Status & Actions Needed

**Live data (April 2026):** 3 internal completions — Anna Zagrebina (66, Defined), Alex Romanovich (52, Developing), Ala Simms (65, Defined). Test contacts removed. Zero external leads.

**⚠️ Known divergence from platform standard:** TariffIQ runs on its original v1.0 architecture predating universal platform conventions:
- **8 scoring dimensions** (not 5) using legacy `tariffiq_dim*` property naming (`tariffiq_dim1_hts` through `tariffiq_dim8_intelligence`)
- **5-tier model** (Reactive → Developing → Defined → Advanced → Optimized) vs. platform-standard 3-tier
- **Decision open:** When migrating to Hub, Option A = consolidate to 5 dims; Option B = extend Hub mapping table to support 8 dims. To be decided before `tariffiq-v2` build begins.

**Track A (original — stay live):**
- [ ] Activate HubSpot tier-based email sequences
- [ ] Add Tier 1 premium report ($297)
- [ ] Promote to GEM supply chain contacts and via LinkedIn

**Track B (v2 remix — build for Hub):**
- [ ] Remix `tariffiq` → `tariffiq-v2` in Lovable
- [ ] Resolve 8-dim vs. 5-dim decision
- [ ] Replace Forms API submission with `submitToCentralHub()`
- [ ] QA against Hub staging before cutover

---

## Assessment 3: UXReadiness

**Domain:** `uxreadiness.globaledgemarkets.com`
**Status:** ✅ Live (0 HubSpot-tracked completions — integration not configured)

### Overview

UXReadiness scores a company's digital experience maturity — design quality, technical performance, mobile optimization, accessibility compliance, and conversion effectiveness. It identifies specific UX gaps costing conversion and retention — then routes prospects into GEM's brand, design, and technical services.

**The hook:** *"Is your digital experience helping or hurting your business? UXReadiness scores your website and digital product across 5 dimensions and shows you exactly what's costing you users and revenue."*

### Target Audience (ICP)

- **Primary:** Marketing Directors, Digital Experience leads, Product Managers at companies with active web/app products
- **Secondary:** CMOs at mid-market B2B and B2C companies; E-commerce managers; Founders of digital-first companies
- **Geography:** US, EU, Nordics
- **Company size:** 25–2,000 employees

### 5 Scoring Dimensions

| Dimension | Max | Description |
|-----------|-----|-------------|
| Visual Design & Brand Consistency | 20 | Design quality, brand alignment, visual hierarchy |
| Technical Performance | 20 | Page speed, Core Web Vitals, mobile responsiveness |
| User Experience & Navigation | 20 | Information architecture, UX flows, friction points |
| Accessibility & Compliance | 20 | WCAG compliance, ADA, EU accessibility directives |
| Conversion & Engagement | 20 | CTA effectiveness, analytics depth, A/B testing maturity |

### Score Tiers

| Score | Tier | CTA |
|-------|------|-----|
| 0–39 | At Risk | Book a Free UX Audit Session |
| 40–69 | Developing | Get UXReadiness Premium Report ($197) |
| 70–100 | Leading | Book a UX Innovation Strategy Session |

### GEM Service Follow-On Mapping

| Low Score Area | Service |
|----------------|---------|
| Visual Design | GEM-BRD-IDN-ADV · GEM-BRD-KIT-STD |
| Technical | GEM-TEC-WEB-ADV · GEM-TEC-MOB-STD |
| UX/Navigation | GEM-UX-DES-ADV · GEM-UX-OPT-STD |
| Accessibility | GEM-TEC-ACC-STD |
| Conversion | GEM-ANL-CRO-ADV · GEM-EML-OPT-STD |

### HubSpot Properties

```
gem_assessment_tool = "UXReadiness"
gem_ux_design_score = [0–20]
gem_ux_performance_score = [0–20]
gem_ux_experience_score = [0–20]
gem_ux_accessibility_score = [0–20]
gem_ux_conversion_score = [0–20]
gem_ux_platform = [dropdown: Website | Web App | Mobile App | E-commerce | All]
gem_ux_primary_goal = [dropdown: Lead Gen | E-commerce | Brand | SaaS Product | Other]
```

### Current Status & Actions Needed

**HubSpot form provisioned (April 3, 2026):** Form GUID `02a2f127-4b8f-4342-bf45-776a48b97ae6` · Portal 46485313. Zero contact data flowing yet — form not yet wired into the assessment.

**Track A (original — stay live):**
- [ ] Wire HubSpot form GUID into existing UXReadiness assessment (temporary — direct Forms API)
- [ ] Activate all 5 workflows and 3 email sequences
- [ ] Add Tier 1 premium report ($197)
- [ ] Test full funnel: complete assessment → verify HubSpot contact creation → verify email delivery

**Track B (v2 remix — build for Hub):**
- [ ] Remix `uxreadiness` → `uxreadiness-v2` in Lovable
- [ ] Skip Forms API entirely — wire directly to `submitToCentralHub()` (no legacy code to replace)
- [ ] UXReadiness is the lowest-risk migration: no existing HubSpot integration to preserve

---

# PHASE 1 BUILD — Q2 2026 (5)

---

## Assessment 4: LogisticsIQ

**Domain:** `logisticsiq.globaledgemarkets.com`
**Status:** 🔨 Build · Target launch: May 2026
**GEM expert:** Ala Simms (Supply Chain & Logistics Optimization)

### Overview

LogisticsIQ scores logistics, freight, transportation, and supply chain operations on operational efficiency, technology adoption, cost optimization, and resilience. It surfaces the gaps preventing companies from achieving AI-optimized logistics performance.

**The hook:** *"Supply chain disruptions cost companies 45% of their annual profits on average. LogisticsIQ tells you your exact disruption exposure score — and where AI can reduce costs by 15–30%."*

**Key stat:** AI-optimized logistics delivers a 15% reduction in transportation costs and 35% improvement in forecast accuracy (Gartner).

### Target Audience (ICP)

- **Primary:** VP/Director of Logistics, Supply Chain, or Operations; COO; Fleet managers and 3PL leads
- **Secondary:** Founders of freight tech startups; CIOs/CTOs at transportation companies; PE managers with logistics investments
- **Company size:** 50–5,000 employees · Revenue: $5M–$500M
- **Geography:** US, Canada, Nordic/EU (especially freight corridors)
- **Segments:** Freight brokerage, 3PL, last-mile delivery, fleet operations, cold chain, port/terminal

### 5 Scoring Dimensions

| Dimension | Max | Key Questions |
|-----------|-----|---------------|
| Route Optimization Maturity | 20 | Manual routing vs. AI-powered dynamic routing |
| Last-Mile Efficiency | 20 | First-attempt delivery rate, last-mile cost % of total |
| Visibility & Real-Time Intelligence | 20 | Shipment tracking coverage, disruption prediction capability |
| Sustainability & Carbon Compliance | 20 | Carbon measurement, EU CSRD/SEC Climate Rule readiness |
| Workforce & Automation Readiness | 20 | Driver turnover, warehouse automation, AI scheduling |

### Sample Questions Per Dimension

**Route Optimization**
- How are your delivery routes currently planned? (Manual / Rule-based TMS / AI-powered / Real-time adaptive AI)
- How quickly can routing respond to a disruption? (Hours/days / Minutes with manual intervention / Automatically)

**Last-Mile**
- What is your current first-attempt delivery success rate? (<75% / 75–88% / >88%)
- What is last-mile cost as % of total logistics cost? (>60% / 40–60% / <40%)

**Visibility**
- What % of shipments have real-time GPS tracking? (<50% / 50–80% / >80%)
- Can you predict a delivery exception before it happens? (No / Reactively / Predictively with AI)

**Sustainability**
- Do you currently measure your logistics carbon footprint? (Not at all / Estimated annually / Real-time)
- Are you subject to EU CSRD, SEC Climate Rule, or similar? (Not yet / Preparing / Already reporting)

**Workforce**
- What is your current driver turnover rate? (>80% / 40–80% / <40%)
- What level of warehouse automation do you have? (Manual / Semi / Fully automated)

### Score Tiers

| Score | Tier | Headline | CTA |
|-------|------|----------|-----|
| 0–39 | Exposed | "Significant vulnerability — here's where to act first" | Book a 30-min Logistics Resilience Review |
| 40–69 | Building | "Specific gaps costing you margin right now" | Get LogisticsIQ Report ($197) |
| 70–100 | Optimized | "Leading — let's find the next frontier" | Book Logistics Innovation Strategy Session |

### GEM Service Follow-On Mapping

| Low Score Dimension | Primary Service | Secondary Service |
|--------------------|-----------------|-------------------|
| Route Optimization | GEM-OPS-SC-ADV | GEM-OPS-SC-STD |
| Last-Mile | GEM-OPS-SC-STR | GEM-OPS-SC-ADV |
| Visibility | GEM-TEC-INT-ADV | GEM-TEC-INT-STD |
| Sustainability | GEM-STR-ESG-STD | GEM-STR-ESG-ADV |
| Workforce/Automation | GEM-TEC-AUT-ADV | GEM-OPS-SAL-STD |

### HubSpot Contact Properties (New — to create)

```
gem_logistics_route_score = [0–20]
gem_logistics_lastmile_score = [0–20]
gem_logistics_visibility_score = [0–20]
gem_logistics_sustainability_score = [0–20]
gem_logistics_workforce_score = [0–20]
gem_logistics_company_type = [3PL | Freight | Last-Mile | Fleet | Cold Chain | Other]
gem_logistics_fleet_size = [<50 | 50–500 | 500–2000 | 2000+]
```

### HubSpot Workflows (5)

1. **Assessment Completed** — Assign to GEM Supply Chain team, send tier sequence
2. **At Risk Alert** — 12-email sequence, 48hr follow-up task
3. **Developing Upsell** — $197 premium report offer within 2 hours
4. **Optimized Fast Track** — Calendar link within 1 hour, MQL, senior advisor
5. **Sustainability Alert** — `gem_logistics_sustainability_score < 8` → EU CSRD mini-sequence

### Email Sequences Summary

**At Risk (12 emails / 45 days)**
Key subjects: Score explained → AI in logistics → Route optimization ROI → Real-time visibility → Carbon compliance → Automation for driver shortage → Peer benchmarking → Soft CTA → Case study → Final offer → Change follow-up

**Developing (6 emails / 21 days)**
Premium report offer → Dimension-specific content → Peer data → Strategy session CTA → Benchmarking summary

**Optimized (3 emails / 7 days)**
Next frontier → Innovation session CTA → Advisory retainer intro

### GitHub Repository Structure

```
logisticsiq/
├── README.md
├── src/
│   ├── components/
│   │   ├── LandingPage.jsx
│   │   ├── AssessmentForm.jsx       # 22 questions
│   │   ├── ScoreCalculator.js
│   │   ├── ResultsPage.jsx
│   │   └── PremiumReport.jsx
│   ├── data/
│   │   ├── questions.json
│   │   ├── scoring.json
│   │   └── recommendations.json
│   ├── integrations/
│   │   ├── hubspot.js
│   │   ├── stripe.js
│   │   └── claude-api.js
│   └── styles/
│       └── logisticsiq.css
└── docs/
    ├── PLAYBOOK.md
    ├── HUBSPOT_SETUP.md
    └── SCORING_MODEL.md
```

### Brand Colors
- Primary: `#BA7517` (Amber-600) — movement, cargo
- Background: `#FAEEDA` (Amber-50)
- Text: `#412402` (Amber-900)

### Landing Page Copy
**Headline:** "Is Your Logistics Operation Leaving Money on the Table?"
**Subheadline:** "Take the 8-minute LogisticsIQ Assessment and find out exactly where AI can reduce your costs by 15–30%."
**CTA:** "Get My Logistics Score — Free"

### 30/60/90-Day Success Targets

| Metric | 30-Day | 60-Day | 90-Day |
|--------|--------|--------|--------|
| Completions | 50 | 150 | 300 |
| Tier 1 reports | 5 | 18 | 40 |
| Strategy sessions | 2 | 8 | 18 |
| Revenue | ~$11K | ~$40K | ~$85K |

---

## Assessment 5: HealthTechIQ

**Domain:** `healthtechiq.globaledgemarkets.com`
**Status:** 🔨 Build · Target launch: May 2026
**Urgency:** Highest — EU AI Act classifies most clinical AI as high-risk. Enforcement began 2025.

### Overview

HealthTechIQ scores HealthTech companies, medical device manufacturers, life sciences organizations, and healthcare providers on AI readiness, regulatory compliance posture, clinical data infrastructure, and digital transformation maturity.

**The hook:** *"The EU AI Act classifies most clinical AI as 'high-risk'. FDA has cleared 950+ AI/ML medical devices and is now auditing real-world performance. HealthTechIQ tells you where your organization is exposed — before regulators do."*

### Target Audience (ICP)

- **Primary:** CTO/CIO at HealthTech companies; VP of Regulatory Affairs at medical device companies; Head of Digital Innovation at health systems; COO at life sciences companies
- **Secondary:** HealthTech startup founders seeking FDA clearance or EU MDR compliance; PE managers with healthcare portfolios; Chief Medical Officers evaluating clinical AI
- **Company size:** 25–10,000 employees · Revenue: $2M–$2B
- **Regulatory exposure:** FDA (US), EMA + EU MDR (EU), HIPAA/HITECH (US), EU AI Act (EU), GDPR (EU)

### 5 Scoring Dimensions

| Dimension | Max | Focus |
|-----------|-----|-------|
| AI Governance & Compliance Posture | 20 | AI governance policy, EU AI Act risk classification, validation protocols |
| Clinical Data Infrastructure | 20 | Data structure, FHIR/HL7 standards, data warehouse maturity |
| HIPAA / GDPR / Privacy Compliance | 20 | Risk assessments, BAAs with AI vendors, breach response |
| Clinical Workflow Integration | 20 | Staff adoption rate, EHR integration, clinical champion programs |
| Market & Regulatory Expansion | 20 | International readiness, FDA/EU MDR pathway, ISO 13485, reimbursement strategy |

### Sample Questions

**AI Governance**
- Do you have a formal AI governance policy? (No / Draft / Approved and enforced)
- Have you classified your AI systems under EU AI Act risk tiers? (Not aware / Aware, not started / Complete)

**Clinical Data**
- What % of clinical data is structured and machine-readable? (<40% / 40–70% / >70%)
- Do you use FHIR or HL7 for data exchange? (No / Partial / Yes, standardized)

**Compliance**
- Have you conducted a HIPAA Risk Assessment in the last 12 months? (No / Over 12 months / Yes, current)
- Do you have BAAs with all AI/SaaS vendors processing PHI? (No / Some / All)

### Score Tiers

| Score | Tier | CTA |
|-------|------|-----|
| 0–39 | Exposed | Book a confidential HealthTech Compliance Review |
| 40–69 | Building | Get HealthTechIQ Report ($247) with regulatory gap analysis |
| 70–100 | Leading | Book a HealthTech Market Expansion Strategy Session |

### GEM Service Follow-On Mapping

| Low Score Dimension | Service |
|--------------------|---------|
| AI Governance | GEM-STR-RISK-ADV (Risk Management) |
| Clinical Data | GEM-TEC-INT-ADV (Data Integration) |
| HIPAA/GDPR | GEM-STR-COMP-ADV (Compliance Strategy) |
| Clinical Workflow | GEM-UX-DES-ADV (UX/Workflow Design) |
| Market Expansion | GEM-MKT-ENT-FL (Market Entry Program) |

### HubSpot Contact Properties (New)

```
gem_healthtech_governance_score = [0–20]
gem_healthtech_data_score = [0–20]
gem_healthtech_compliance_score = [0–20]
gem_healthtech_workflow_score = [0–20]
gem_healthtech_expansion_score = [0–20]
gem_healthtech_segment = [HealthTech | Medical Devices | Life Sciences | Health System | Telehealth | Other]
gem_regulatory_exposure = [FDA only | EU AI Act only | Both | Neither/Unknown]
gem_hipaa_subject = [yes | no | unknown]
```

### Special Build Notes
- **Conditional question routing:** Questions 3–8 adapt based on FDA vs. EU vs. both regulatory exposure (captured in Q2)
- **PHI handling:** Form explicitly scoped to organizational/operational questions only — no patient data collected
- **Privacy notice:** Required on form page

### Brand Colors
- Primary: `#0F6E56` (Teal-600) — clinical trust
- Background: `#E1F5EE` (Teal-50)
- Text: `#04342C` (Teal-900)

### Landing Page Copy
**Headline:** "Is Your Healthcare AI Compliant, Effective, and Ready to Scale?"
**Subheadline:** "The EU AI Act classifies most clinical AI as high-risk. Take the 10-minute HealthTechIQ Assessment and find out exactly where your organization stands."
**CTA:** "Get My HealthTech Score — Free"

### GEM Signal (Why GEM Is Credible Here)
- Healthcare & Life Sciences vertical page on globaledgemarkets.com
- "AI Readiness in Healthcare Without the Hype" podcast episode
- "Your Insulin Pump Wants a Cybersecurity Update" episode
- "Navigating Healthcare Innovation with Agentic AI" episode
- Demigos Health + CaregivingNetwork case studies

### 30/60/90-Day Success Targets

| Metric | 30-Day | 60-Day | 90-Day |
|--------|--------|--------|--------|
| Completions | 40 | 120 | 250 |
| Tier 1 reports | 4 | 15 | 32 |
| Strategy sessions | 2 | 6 | 15 |
| Revenue | ~$10K | ~$37K | ~$78K |

---

## Assessment 6: VentureIQ

**Domain:** `ventureiq.globaledgemarkets.com`
**Status:** 🔨 Build · Target launch: June 2026
**Unique feature:** Dual-audience assessment — one tool, two ICPs, two result tracks

### Overview

VentureIQ serves two audiences simultaneously: **investors** (PE, VC, family offices) who want to assess dealflow quality and portfolio digital maturity, and **startups/growth companies** seeking investment who want to understand what investors see when they evaluate them. One assessment — two entirely different result pages and nurture paths.

**The hook (Investors):** *"How digitally mature is your portfolio — really? VentureIQ gives you a standardized AI and digital maturity score for any company in 10 minutes."*

**The hook (Startups):** *"What does an investor actually see when they look at your company? VentureIQ scores you the same way institutional investors do — so you can fix the gaps before your next pitch."*

### Target Audience

**Audience A — Investors:**
- General Partners and Associates at VC funds (Seed–Growth)
- PE Operating Partners evaluating portfolio company transformation
- Family office investment teams; Corporate Venture Capital teams; Angel syndicates

**Audience B — Startups:**
- Founders (pre-Seed through Series C)
- CEOs of bootstrapped companies preparing for first institutional raise
- PE/VC-backed portfolio leaders preparing for add-ons or exit
- CFOs evaluating fundraising readiness

### Audience Detection
Question 1: "Which best describes your role?"
- Investor / Fund Manager / Family Office → **Investor path**
- Founder / CEO / CFO seeking investment → **Startup path**

Both paths score the same 5 dimensions with different question framing and different result pages.

### 5 Scoring Dimensions (Dual Framing)

| Dimension | Investor Framing | Startup Framing |
|-----------|-----------------|-----------------|
| AI & Technology Maturity (20) | Is the AI defensible and proprietary? | How central is AI to the core product? |
| Revenue & Business Model Quality (20) | How scalable and predictable is ARR? | What is NRR, CAC payback, churn? |
| Team & Organizational Capability (20) | Does the team have relevant tech experience? | Do you have a dedicated AI/data team? |
| Market Position & Competitive Moat (20) | What is the durability of the competitive position? | What category are you creating or dominating? |
| International & US Market Readiness (20) | Are they generating international revenue? | Do you have a US entity, advisors, or clients? |

### Score Tiers — Startup Path

| Score | Tier | CTA |
|-------|------|-----|
| 0–39 | Not Investor-Ready | Book a 30-min Investor Readiness Review |
| 40–69 | Building Readiness | Get VentureIQ Report ($197) — investor vs. self view |
| 70–100 | Investor-Ready | Book an Investor Strategy Session |

### Score Tiers — Investor Path

| Score | Tier | CTA |
|-------|------|-----|
| 0–39 | Early Stage Portfolio | Portfolio Transformation Roadmap session |
| 40–69 | Developing Portfolio | White-label VentureIQ for portfolio assessment |
| 70–100 | Leading Portfolio | Growth capital / exit premium positioning session |

### GEM Service Follow-On Mapping

**For Investors:** Portfolio advisory · Digital transformation for portfolio companies · Exit readiness services

| Startup Score Gap | Service |
|------------------|---------|
| AI/Tech Maturity | GEM-TEC-INT-ADV |
| Revenue Model | GEM-STR-BIZ-ADV |
| Team Capability | GEM-OPS-SAL-STD |
| Market Position | GEM-BD-PIL-STD |
| International | GEM-MKT-ENT-FL |

### HubSpot Contact Properties (New)

```
gem_venture_respondent_type = [investor | startup]
gem_venture_tech_score = [0–20]
gem_venture_revenue_score = [0–20]
gem_venture_team_score = [0–20]
gem_venture_market_score = [0–20]
gem_venture_international_score = [0–20]
gem_venture_stage = [Pre-Seed | Seed | Series A | Series B | Series C+ | PE-backed | Bootstrapped]
gem_venture_vertical = [HealthTech | FinTech | B2B SaaS | Deep Tech | CleanTech | Logistics | Other]
gem_investor_fund_type = [VC | PE | Family Office | CVC | Angel | N/A]
```

### Special Build Notes
- **Landing page:** Two distinct hero sections with toggle: "I'm an Investor" | "I'm a Startup"
- **Question routing:** `gem_venture_respondent_type` set at Q1, routes to appropriate question set
- **Separate results pages:** `ResultsPage_Investor.jsx` and `ResultsPage_Startup.jsx` with completely different framing, CTAs, and HubSpot submissions
- **Investor path has additional white-label offer:** "License VentureIQ for your entire portfolio" CTA on investor results page

### Brand Colors
- Primary: `#534AB7` (Purple-600) — ambition, capital
- Background: `#EEEDFE` (Purple-50)
- Text: `#26215C` (Purple-900)

### Landing Page Copy
**Investor headline:** "What's the digital maturity score of your portfolio — really?"
**Startup headline:** "What do investors actually see when they evaluate your company?"
**Shared CTA:** "Get My VentureIQ Score — Free (10 minutes)"

### 30/60/90-Day Success Targets

| Metric | 30-Day | 60-Day | 90-Day |
|--------|--------|--------|--------|
| Completions | 60 | 180 | 400 |
| Investor completions | 15 | 45 | 100 |
| Startup completions | 45 | 135 | 300 |
| Tier 1 reports | 6 | 20 | 45 |
| Strategy sessions | 3 | 10 | 22 |
| Revenue | ~$13K | ~$45K | ~$95K |

---

## Assessment 7: CommerceIQ

**Domain:** `commerceiq.globaledgemarkets.com`
**Status:** 🔨 Build · Target launch: May 2026

### Overview

CommerceIQ scores retailers, e-commerce operators, D2C brands, and marketplace businesses on digital commerce maturity, AI personalization capability, omnichannel readiness, and customer experience quality.

**The hook:** *"95% of your online visitors leave without buying. Do you know why — for each segment? CommerceIQ scores your commerce operation across 5 dimensions and tells you exactly where AI can recover that revenue."*

**Key stat:** The average e-commerce conversion rate is 1–5%, meaning 95–99% of visitors leave without buying.

### Target Audience (ICP)

- **Primary:** VP/Director of E-Commerce or Digital at mid-market retailers ($10M–$500M GMV); D2C brand founders ($1M–$50M); Head of Omnichannel
- **Secondary:** CMO/CDO at consumer brands evaluating AI personalization; Platform/marketplace operators; PE portfolio managers with retail assets
- **Company size:** 10–2,000 employees · Revenue/GMV: $1M–$500M

### 5 Scoring Dimensions

| Dimension | Max | Key Questions |
|-----------|-----|---------------|
| Conversion & Customer Experience | 20 | Conversion rate, CRO program, cart abandonment recovery |
| AI Personalization Maturity | 20 | Email segmentation, homepage personalization, next-purchase prediction |
| Data & First-Party Infrastructure | 20 | Unified customer identity, CDP, email/SMS opt-in rate, cookieless readiness |
| Omnichannel & Inventory Operations | 20 | Channel count, real-time inventory sync, buy online/return in-store |
| International & Market Expansion | 20 | Countries active, localization, DDP logistics, GDPR compliance |

### Sample Questions

**Conversion**
- What is your website's overall conversion rate? (<1% / 1–2% / 2–4% / >4%)
- Do you have a structured CRO program? (No / Ad hoc tests / Systematic program)
- How do you handle abandoned carts? (No recovery / Basic email / Segmented flow with incentive logic)

**AI Personalization**
- How do you segment your email list? (Not at all / By purchase history / By behavior + demographics / AI micro-segments)
- Can you predict what a specific customer will buy next? (No / Category-based / AI-predictive)

**Data**
- Do you have unified customer identity across all channels? (No / Partial / Yes, CDP)
- Are you prepared for a cookieless world? (Not at all / Partially / Yes, first-party strategy)

### Score Tiers

| Score | Tier | CTA |
|-------|------|-----|
| 0–39 | Leaking | Book a 30-min Commerce Revenue Review |
| 40–69 | Scaling | Get CommerceIQ Intelligence Report ($197) |
| 70–100 | Leading | Book a Commerce Growth Strategy Session |

### GEM Service Follow-On Mapping

| Low Score Dimension | Service |
|--------------------|---------|
| Conversion/CX | GEM-UX-OPT-ADV (E-commerce UX Optimization) |
| AI Personalization | GEM-EML-PER-ADV (AI Email Personalization) |
| Data Infrastructure | GEM-TEC-INT-ADV (CDP Integration) |
| Omnichannel Ops | GEM-OPS-SAL-ADV |
| International | GEM-MKT-ENT-FL |

### HubSpot Contact Properties (New)

```
gem_commerce_conversion_score = [0–20]
gem_commerce_personalization_score = [0–20]
gem_commerce_data_score = [0–20]
gem_commerce_omnichannel_score = [0–20]
gem_commerce_international_score = [0–20]
gem_commerce_type = [D2C | Marketplace | Traditional Retail | Branded Manufacturer | B2B Commerce | Other]
gem_commerce_gmv_range = [<$1M | $1M–$10M | $10M–$50M | $50M–$250M | $250M+]
gem_commerce_channels = [multiselect: Own Website | Amazon | Shopify | Wholesale | Retail | App | Other]
```

### Special Build Notes
- **Commerce type branching:** Q2 captures type (D2C / Marketplace / Retail), adapts 4–6 questions
- **Benchmark integration:** Results page shows respondent's conversion rate vs. category benchmarks
- **Visual results:** Radar chart showing all 5 dimension scores on results page

### Brand Colors
- Primary: `#993C1D` (Coral-600) — energy, conversion
- Background: `#FAECE7` (Coral-50)
- Text: `#4A1B0C` (Coral-900)

### Landing Page Copy
**Headline:** "Why Are 95% of Your Visitors Leaving Without Buying?"
**Subheadline:** "CommerceIQ scores your e-commerce operation across 5 AI-powered dimensions and shows you exactly where revenue is escaping."
**CTA:** "Get My Commerce Score — Free (8 minutes)"

### 30/60/90-Day Success Targets

| Metric | 30-Day | 60-Day | 90-Day |
|--------|--------|--------|--------|
| Completions | 70 | 200 | 450 |
| Tier 1 reports | 7 | 22 | 50 |
| Strategy sessions | 3 | 10 | 25 |
| Revenue | ~$15K | ~$48K | ~$105K |

---

## Assessment 8: TechServicesIQ

**Domain:** `techservicesiq.globaledgemarkets.com`
**Status:** 🔨 Build · Target launch: June 2026

### Overview

TechServicesIQ scores IT services companies, software development firms, MSPs, and technology consulting organizations on AI adoption maturity, service delivery innovation, business model evolution, and market positioning competitiveness.

**The hook:** *"AI just made your core service cheaper to deliver. That's either your biggest opportunity or your biggest problem — depending on what you do next. TechServicesIQ tells you where your business stands and what to build before your clients realize they have other options."*

**The core tension:** AI coding tools, automated testing, and AI-driven infrastructure management are eroding the pricing power of traditional software development labor arbitrage. Companies that don't evolve toward IP, productized services, AI-augmented delivery, and outcome-based pricing risk a race to the bottom.

### Target Audience (ICP)

- **Primary:** CEO/Founder of IT services companies (25–2,000 employees); VP of Sales at tech services firms evaluating positioning; COO/CTO evaluating AI adoption
- **Secondary:** Managing Directors at staff aug firms pivoting to managed services; Founders of nearshore/offshore dev companies; PE managers with IT services investments
- **Revenue:** $2M–$200M · **Geography:** US, EU, India, LATAM, Eastern Europe (companies serving US/EU)
- **Models:** Staff augmentation, project-based, managed services, product studios, consulting

### 5 Scoring Dimensions

| Dimension | Max | What It Measures |
|-----------|-----|-----------------|
| AI Adoption & Delivery Modernization | 20 | AI coding tools adoption, productivity gain, quality automation |
| IP & Proprietary Asset Development | 20 | Reusable frameworks, platforms, trained models, productized assets |
| Business Model & Pricing Evolution | 20 | Fixed-fee %, subscription revenue, productized service launches |
| Market Positioning & Differentiation | 20 | Vertical niche, thought leadership, outcome-based case studies |
| International & US Market Readiness | 20 | US/EU clients, legal presence, SOC 2/ISO 27001, BD capability |

### Sample Questions

**AI Adoption**
- What AI coding/dev tools does your team actively use? (None / GitHub Copilot / Multiple AI tools / Custom AI-augmented workflows)
- Estimated productivity gain from AI tooling? (0% / 10–20% / 20–40% / >40%)

**IP Development**
- Do you have proprietary frameworks or accelerators from client work? (No / Informal / Documented / Productized)
- Have you productized a service or internal tool into sellable product? (No / Considered / Yes, generating revenue)

**Business Model**
- What % of revenue is fixed-price or outcome-based? (<10% / 10–30% / 30–60% / >60%)
- Do you have recurring/subscription revenue streams? (None / <10% / 10–30% / >30%)

**Market Positioning**
- Do you have a clearly defined industry vertical niche? (Generalist / 2–3 verticals / 1 focused / Deep specialist)
- Case studies demonstrating measurable outcomes (not just deliverables)? (No / 1–2 / 3–5 / 5+)

### Score Tiers

| Score | Tier | CTA |
|-------|------|-----|
| 0–39 | Vulnerable | Book a Tech Services Transformation Review |
| 40–69 | Transitioning | Get TechServicesIQ Intelligence Report ($247) |
| 70–100 | IP-Led | Book a Growth Acceleration Strategy Session |

### GEM Service Follow-On Mapping

| Low Score Dimension | Service |
|--------------------|---------|
| AI Adoption | GEM-DTX-AI-ADV (AI Strategy & Adoption) |
| IP Development | GEM-PRD-STR-ADV (Product Strategy) |
| Business Model | GEM-STR-MON-ADV (Monetization Strategy) |
| Market Positioning | GEM-BRD-MSG-ADV (Brand Messaging) |
| International | GEM-MKT-ENT-FL (US/EU Market Entry) |

### HubSpot Contact Properties (New)

```
gem_techsvc_ai_adoption_score = [0–20]
gem_techsvc_ip_score = [0–20]
gem_techsvc_business_model_score = [0–20]
gem_techsvc_positioning_score = [0–20]
gem_techsvc_international_score = [0–20]
gem_techsvc_company_type = [Software Dev | MSP | IT Consulting | Staff Aug | DevOps | QA | Cloud | Security | Other]
gem_techsvc_revenue_model = [T&M only | Mixed | Mostly fixed | Productized | Subscription]
gem_techsvc_primary_market = [US | EU | India | LATAM | Eastern Europe | APAC | Other]
gem_techsvc_has_us_clients = [yes | no | in progress]
```

### Special Build Notes
- **Company type branching:** Q2 captures type (Software Dev / MSP / IT Consulting / Staff Aug), adapts 6–8 questions
- **Radar chart results:** Spider chart of 5 dimensions vs. industry average for company type
- **Transformation roadmap:** Visual 3-stage path (Services → IP-Augmented → IP-Led) on results page
- **Benchmark data:** Pre-loaded average scores by company type and size band

### Claude API Report Generation Prompt

```
You are a technology services industry strategist analyzing a TechServicesIQ assessment.
Generate a detailed intelligence report for a [company_type] company with [employee_count] 
employees primarily serving [primary_market] markets.

Scores: AI Adoption [X]/20 · IP Development [X]/20 · Business Model [X]/20 · 
Market Positioning [X]/20 · International Readiness [X]/20 · Total [X]/100

Include:
1. Executive summary of competitive position
2. Dimension-by-dimension gap analysis with specific recommendations
3. Three-stage 90-day transformation roadmap
4. Competitive benchmarking vs. peers in their segment
5. Three highest-priority actions this month
6. Introduction to relevant GEM services

Be specific and tactical. Avoid generic consulting language.
```

### Brand Colors
- Primary: `#185FA5` (Blue-600) — technology, precision
- Background: `#E6F1FB` (Blue-50)
- Text: `#042C53` (Blue-900)

### Landing Page Copy
**Headline:** "Is Your IT Services Business Built to Survive AI?"
**Subheadline:** "AI is commoditizing basic software development. TechServicesIQ scores your business model across 5 dimensions and shows you what to build before the window closes."
**Supporting stat:** "73% of IT services companies have not productized a single reusable asset from their client work."
**CTA:** "Get My TechServices Score — Free (10 minutes)"

### GEM's Unique Credibility
1. Alex Romanovich's IBM background — enterprise technology services and digital transformation
2. GEM's Productization & Monetization services — directly what this assessment leads to
3. Nordic tech ecosystem connections (TechArena 2025, Slush 2024, Wolves Summit 2025)
4. NICE Systems and IT company market expansion case studies

### 30/60/90-Day Success Targets

| Metric | 30-Day | 60-Day | 90-Day |
|--------|--------|--------|--------|
| Completions | 50 | 160 | 350 |
| Tier 1 reports | 5 | 18 | 40 |
| Strategy sessions | 2 | 8 | 20 |
| Revenue | ~$12K | ~$42K | ~$92K |

---

# APPENDICES

---

## Appendix A: Complete HubSpot Property Reference

### Universal Properties (Already Created)

| Property | Type | Notes |
|----------|------|-------|
| `gem_assessment_tool` | String | Name of the assessment that generated the contact |
| `gem_assessment_score` | Number | Total score 0–100 |
| `gem_score_tier` | Enumeration | at_risk, developing, optimized |
| `gem_service_category` | Enumeration | 13 options matching GEM product catalog |
| `gem_complexity_tier` | Enumeration | LOW, STD, ADV, STR, FL, HR |
| `gem_ai_enhanced` | Enumeration | Core, Assisted, None |
| `gem_delivery_mode` | Enumeration | Remote, In-Person, Hybrid |
| `gem_estimated_hours` | String | Free text |
| `gem_design_hours` | String | Free text |
| `gem_assessment_date` | Date | ISO 8601 |

### Phase 1 Dimension Properties (To Create — 40 new properties)

**LogisticsIQ (7 properties)**
`gem_logistics_route_score` · `gem_logistics_lastmile_score` · `gem_logistics_visibility_score` · `gem_logistics_sustainability_score` · `gem_logistics_workforce_score` · `gem_logistics_company_type` · `gem_logistics_fleet_size`

**HealthTechIQ (8 properties)**
`gem_healthtech_governance_score` · `gem_healthtech_data_score` · `gem_healthtech_compliance_score` · `gem_healthtech_workflow_score` · `gem_healthtech_expansion_score` · `gem_healthtech_segment` · `gem_regulatory_exposure` · `gem_hipaa_subject`

**VentureIQ (9 properties)**
`gem_venture_respondent_type` · `gem_venture_tech_score` · `gem_venture_revenue_score` · `gem_venture_team_score` · `gem_venture_market_score` · `gem_venture_international_score` · `gem_venture_stage` · `gem_venture_vertical` · `gem_investor_fund_type`

**CommerceIQ (8 properties)**
`gem_commerce_conversion_score` · `gem_commerce_personalization_score` · `gem_commerce_data_score` · `gem_commerce_omnichannel_score` · `gem_commerce_international_score` · `gem_commerce_type` · `gem_commerce_gmv_range` · `gem_commerce_channels`

**TechServicesIQ (9 properties)**
`gem_techsvc_ai_adoption_score` · `gem_techsvc_ip_score` · `gem_techsvc_business_model_score` · `gem_techsvc_positioning_score` · `gem_techsvc_international_score` · `gem_techsvc_company_type` · `gem_techsvc_revenue_model` · `gem_techsvc_primary_market` · `gem_techsvc_has_us_clients`

---

## Appendix B: Shared Component Library Spec

### Repository: `gem-iq-core`

All 8 assessments import shared components from this library. Build `gem-iq-core` first before individual assessment repos. **v1.1 change:** `HubSpotConnector.js` is replaced by `CentralHubConnector.js`.

```
gem-iq-core/
├── components/
│   ├── ScoreEngine.js
│   │   # Input: questions[], answers[], dimensionWeights[]
│   │   # Output: { total: 0-100, tier: string, dimensions: [0-20 x5] }
│   │
│   ├── CentralHubConnector.js              ⭐ v1.1 (replaces HubSpotConnector.js)
│   │   # Input: formData, scores, assessmentConfig
│   │   # Posts to: https://api.globaledgemarkets.com/v1/iq/submit
│   │   # Hub handles: normalization, deduplication, HubSpot upsert, workflow trigger
│   │   # Includes: retry logic (returns success/pending/failed)
│   │
│   ├── StripeConnector.js
│   │   # Input: priceId, customerEmail, assessmentName
│   │   # Returns: Stripe checkout session URL
│   │
│   ├── ClaudeReportGen.js
│   │   # Input: scores, formData, assessmentConfig, promptTemplate
│   │   # Calls: https://api.anthropic.com/v1/messages (claude-sonnet-4-20250514)
│   │   # Returns: AI-generated premium report text (markdown)
│   │
│   ├── ResultsPage.jsx
│   │   # Props: scores, tier, assessmentConfig, formData
│   │   # Renders: Score display, dimension breakdown, tier-appropriate CTA, premium report upsell
│   │
│   └── ScoreRadarChart.jsx
│       # Props: dimensions[5], benchmarks[5], labels[5]
│       # Renders: D3.js or Chart.js radar chart (5-axis spider)
│
├── styles/
│   └── gem-iq-base.css
│       # CSS variables: --gem-primary, --gem-secondary, --gem-accent, --gem-bg, --gem-text
│       # GEM Navy: #0A1628
│       # GEM Teal: #5DCAA5
│       # Each assessment overrides --gem-primary and --gem-bg
│
└── utils/
    ├── scoring.js               # Tier logic: 0-39 at_risk, 40-69 developing, 70-100 optimized
    └── hubspot-fields.js        # Property name constants (dimension mapping table for Hub)
```

---

## Appendix C: B2B ScoreApp Case Studies Reference

Seven verified case studies of assessment-to-engagement conversion, all sourced from ScoreApp's published case studies and the book *Scorecard Marketing* by Daniel Priestley and Glen Carlson.

**Key benchmark:** Assessment scorecards convert at 30–50% vs. 3–10% for static PDF lead magnets.

| Company | Founder | Assessment | Key Result | GEM Parallel |
|---------|---------|-----------|-----------|--------------|
| Robot Mascot | James Church | PitchReady Scorecard | 500% YoY growth, 180 leads/month, 80% completion rate | InvestorIQ / VentureIQ |
| Scale Academy | Carolin Soldo | Scale-Up & Exit Business Assessment™ | Six figures/year direct from scorecard | ReadinessIQ |
| Carly Meyers | Carly Meyers | AI Readiness Scorecard | Leads arrive 80% pre-sold, eliminated freebie seekers | EmailIQ / CommerceIQ |
| Phil Calvert | Phil Calvert | LinkedIn Health Check | ~100 qualified leads in 10 minutes from one webinar | Any GEM assessment at live events |
| Kuldip Singh Sahota | Kuldip Sahota | Business Readiness Assessment | 117 prospects, $0 ad spend | Organic LinkedIn strategy for all tools |
| RNT Fitness | — | Body Transformation Quiz | 5,877 completions, 209 leads/month, 13.6% conversion rate | ReadinessIQ architecture model |
| Matt Essam | Matt Essam | Design Business Assessment | Zero unqualified calls, cohort pre-qualification | Workshop qualification |

**The common conversion pattern:**
1. Prospect finds assessment (social, email, or organic search)
2. Takes 5–15 question quiz → receives instant personalized score
3. Score segmented into tiers → automated email fires based on tier
4. Email recommends specific services aligned to weakest dimension
5. CTA = calendar link — "book a call to discuss your results"
6. Sales call opens with prospect's own data — not a cold pitch

---

## Appendix D: Phase 1 Launch Checklist

### Domain & Infrastructure (Do First)
- [ ] Register: `logisticsiq.globaledgemarkets.com`
- [ ] Register: `healthtechiq.globaledgemarkets.com`
- [ ] Register: `ventureiq.globaledgemarkets.com`
- [ ] Register: `commerceiq.globaledgemarkets.com`
- [ ] Register: `techservicesiq.globaledgemarkets.com`
- [ ] Create GitHub repo: `gem-iq-core` (shared library)
- [ ] Create GitHub repos: one per assessment (5 repos)
- [ ] Create Lovable projects: one per assessment (5 projects)

### Central Hub & Dashboard (Build First — Before Assessments)
- [ ] Create gem-iq-hub Lovable project and configure Supabase Edge Function: `iq-submit`
- [ ] Build dimension score mapping table (all 8 assessments → HubSpot property names)
- [ ] Implement contact deduplication logic (HubSpot email search before upsert)
- [ ] Build retry queue: Supabase PostgreSQL `retry_queue` table + pg_cron job (every 5 min)
- [ ] Deploy Central Dashboard at `dashboard.globaledgemarkets.com`
- [ ] Build `/api/v1/iq/metrics` endpoint for dashboard
- [ ] Set up basic auth for dashboard (internal team only)

### HubSpot Setup (Simplified in v1.1)
- [ ] Create 40 new contact properties (dimension scores + segment fields per assessment)
- [ ] ~~Create 5 HubSpot forms (no longer needed — Hub submits via Contacts API)~~
- [ ] Build 8 consolidated smart workflows (one per assessment, triggered by Custom Events)
- [ ] Create 15 email sequences (3 per assessment · 5 assessments)
- [ ] Create 5 Stripe products (Tier 1 reports, one per assessment)
- [ ] Configure HubSpot Custom Events API for `gem_assessment_completed` event

### Also Fix 3 Live Tools
- [ ] Migrate ReadinessIQ submission to Central Hub (update endpoint from Forms API)
- [ ] Migrate TariffIQ submission to Central Hub
- [ ] Wire UXReadiness → Central Hub (was previously unconnected to HubSpot)
- [ ] Add Tier 1 premium report upsell to ReadinessIQ ($197)
- [ ] Add Tier 1 premium report upsell to TariffIQ ($297)
- [ ] Add Tier 1 premium report upsell to UXReadiness ($197)
- [ ] Delete TariffIQ test contacts (test@example.com, test2@, test3@)
- [ ] Rebuild 3 live tool workflows as smart workflows (using new 8-workflow model)

### Build Sprint (April–May 2026)
- [ ] Build shared `gem-iq-core` with `CentralHubConnector.js` (replaces HubSpotConnector.js)
- [ ] Deploy LogisticsIQ to Lovable + wire Central Hub + Stripe
- [ ] Deploy CommerceIQ to Lovable + wire Central Hub + Stripe
- [ ] Deploy HealthTechIQ to Lovable + wire Central Hub + Stripe (conditional routing)
- [ ] Deploy VentureIQ to Lovable + wire Central Hub + Stripe (dual-path)
- [ ] Deploy TechServicesIQ to Lovable + wire Central Hub + Stripe (company type routing)

### QA & Launch (May–June 2026)
- [ ] Central Hub QA: submit test payload for each of 8 assessments → verify HubSpot contact correct
- [ ] Deduplication QA: submit same email twice → verify merged into one contact
- [ ] Retry queue QA: force HubSpot timeout → verify retry queue activates
- [ ] Dashboard QA: verify metrics update within 2 minutes of submission
- [ ] Internal QA: complete each assessment end-to-end
- [ ] Verify 8 consolidated workflows fire correctly for each assessment + tier
- [ ] Verify Stripe payment → Claude API report generation → email delivery
- [ ] Add all 8 assessments to `globaledgemarkets.com/iq-platform` hub page
- [ ] Soft launch to GEM team (week before public)
- [ ] Announce on Alex's LinkedIn (staged: May = 3 tools, June = 2 tools)

---

## Appendix E: Combined Revenue Projections

### 8-Tool Platform — Year 1 Projection (Conservative)

| Assessment | Status | 90-Day Completions | 90-Day Revenue |
|-----------|--------|-------------------|----|
| ReadinessIQ | Live | 300 | ~$55K |
| TariffIQ | Live | 200 | ~$45K |
| UXReadiness | Live (integration needed) | 150 | ~$28K |
| LogisticsIQ | Phase 1 | 300 | ~$85K |
| HealthTechIQ | Phase 1 | 250 | ~$78K |
| VentureIQ | Phase 1 | 400 | ~$95K |
| CommerceIQ | Phase 1 | 450 | ~$105K |
| TechServicesIQ | Phase 1 | 350 | ~$92K |
| **8-Tool Total** | | **2,400** | **~$583K** |

### Key Conversion Assumptions
- Tier 0 → Tier 1 conversion rate: 8–12%
- Tier 1 → Tier 2 conversion rate: 4–8%
- Average Tier 1 report price: $220 (blended)
- Average Tier 2 engagement value: $7,500
- Year 2 multiplier (all tools optimized + licensing): 3–4×

### The Fastest Money (Do Immediately)
Adding Tier 1 premium report upsells to the 3 live tools requires no new builds and could generate $60–90K in the next 6 months based on current completion rates — before any Phase 1 tools are launched.

**Additional upside from Central Hub (v1.1):** Contact deduplication unlocks cross-assessment intelligence. A contact who takes TariffIQ (score: 41) and LogisticsIQ (score: 38) becomes one record flagged as "supply chain strategic overhaul" — enabling an upsell conversation worth $15K–$25K that would have been invisible with two separate contacts.

---

## Appendix F: Central Hub & Dashboard Specification

### Central Hub API

**Endpoint:** `api.globaledgemarkets.com/v1/iq/submit`
**Runtime:** Supabase Edge Function (gem-iq-hub Lovable project)
**Owner:** Alex Romanovich

#### Hub Processing Steps

1. **Validate payload** — schema validation, required fields check
2. **Map dimensions** — `dimension_1_score` → `gem_[assessment]_[dim]_score` using mapping table
3. **Search HubSpot** — `GET /crm/v3/objects/contacts/search?email={email}`
4. **Upsert contact** — `PATCH` if exists, `POST` if new (Contacts API, not Forms API)
5. **Fire Custom Event** — `POST /events/v3/send` → event: `gem_assessment_completed` → triggers correct smart workflow in HubSpot
6. **Log to dashboard DB** — record event, tool, score, tier, sync status
7. **Return response** — `200 OK` or queue for retry

#### Metrics Endpoint

`GET api.globaledgemarkets.com/v1/iq/metrics`

Returns (cached 60 seconds):
```json
{
  "total_completions": 2400,
  "completions_by_tool": { "ReadinessIQ": 300, "TariffIQ": 200, ... },
  "tier_distribution": { "at_risk": 37, "developing": 42, "optimized": 21 },
  "avg_score_by_tool": { "ReadinessIQ": 54, "TariffIQ": 48, ... },
  "t1_conversion_rate": 10.5,
  "revenue_estimated": 583000,
  "hubspot_sync_rate": 99.8,
  "contacts_deduplicated": 48,
  "last_sync_events": [ ... last 50 events ... ]
}
```

#### Retry Queue

- Storage: Supabase PostgreSQL table (`retry_queue` in gem-iq-hub project)
- Backoff: 1 min → 5 min → 15 min → 1 hr → 4 hr → dead letter queue
- Cron: pg_cron job runs every 5 minutes inside Supabase
- Alert: Slack/email if dead letter queue accumulates > 5 items

### Central Dashboard

**URL:** `dashboard.globaledgemarkets.com`
**Access:** Basic auth (GEM team only — not public)
**Stack:** Lovable (React) + `/api/v1/iq/metrics` endpoint
**Refresh rate:** Polls metrics endpoint every 2 minutes

#### Dashboard Panels

| Panel | Content |
|-------|---------|
| KPI Cards | Total completions · Platform revenue · Total MQLs · Hub sync rate |
| Completions by Tool | Horizontal bar chart — all 8 assessments |
| Score Tier Distribution | Donut chart — At Risk / Developing / Optimized |
| Revenue by Tool | Stacked bar — Tier 1 reports + Tier 2 engagements |
| Conversion Funnel | Completions → Tier 1 purchases → Sessions booked → Tier 2 engagements |
| Per-Assessment Table | All KPIs per row: status, completions, avg score, tier split, T1 rate, revenue, sync status |
| Hub Sync Log | Last 50 events: timestamp, tool, tier, sync result, dedup flag |

### HubSpot Consolidated Workflow Model

**8 smart workflows** (one per assessment, replacing 40+ individual workflows):

Each workflow:
- Trigger: Custom Event `gem_assessment_completed` WHERE `gem_assessment_tool = [name]`
- Branch 1 (at_risk): 12-email sequence enroll + 48-hr task + `gem_complexity_tier = STD`
- Branch 2 (developing): $197–$247 report upsell within 2hrs + 6-email sequence
- Branch 3 (optimized): Calendar link within 1hr + set MQL + assign senior advisor
- Branch 4 (assessment-specific): Critical dimension alert (varies per tool)

### Cross-Platform HubSpot Lists (enabled by deduplication)

| List Name | Criteria | Use |
|---|---|---|
| Multi-Assessment Contacts | Contacts with 2+ `gem_assessment_*` scores populated | Highest-priority prospects — engaged across the platform |
| Cross-Platform At Risk | at_risk on 2+ different tools | High-urgency, multi-service opportunity |
| Platform MQLs | gem_score_tier = optimized on any tool | Fast-track to senior advisor |
| High-Value Supply Chain | at_risk on TariffIQ AND LogisticsIQ | Supply chain overhaul opportunity ($15K–$25K) |

---

## Document Metadata

| Field | Value |
|-------|-------|
| Organization | GlobalEdgeMarkets (GEM) |
| Owner | Alex Romanovich · alexr@globaledgemarkets.com |
| HubSpot Portal | 46485313 |
| Document created | April 2026 |
| Last updated | April 9, 2026 |
| Version | 1.3 (Build & Launch Strategy · Parallel Track Model) |
| Total assessments covered | 8 (3 live + 5 Phase 1) |
| Central Hub endpoint | api.globaledgemarkets.com/v1/iq/submit |
| Central Dashboard | dashboard.globaledgemarkets.com |
| Intended for | Lovable (GitHub Knowledge) · HubSpot · Central Hub · Team onboarding |

---

*GEM IQ Intelligence Platform — Complete Playbook v1.3 · GlobalEdgeMarkets · April 2026*
