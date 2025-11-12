# Template 6: Конкурентний аналіз продукту

**Версія:** 3.0 (Оптимізовано 65%)
**Дата оновлення:** 2025-11-03

---

## Призначення

### Коли використовувати
- Глибокий аналіз продуктових можливостей конкурентів
- Формування differentiation strategy
- Feature prioritization через competitor benchmarking

**Час виконання:** 90-120 хвилин для 8-15 конкурентів

**Інтеграція:**
- Template 0b → вихідний список
- Template 1 → базова гіпотеза
- Template 7 → ціноутворення

---

## OSINT джерела

### Primary Sources (95-100% достовірність)
- Офіційні сайти: `/pricing`, `/features`, `/customers`, `/blog`
- Продуктова документація: API docs, changelog
- Фінансові: SEC filings, Crunchbase

### Secondary Sources (80-95%)
- Review платформи: G2, Capterra, TrustRadius
- Analyst reports: Gartner, Forrester, IDC

### Tertiary Sources (<80%)
- Community: Reddit, LinkedIn, forums
- Automated tools: SimilarWeb, BuiltWith

**Достовірність:**
- **FACT** - 3+ незалежні джерела
- **LIKELY** - 2 джерела або 1 reliable
- **ASSUMED** - логічний висновок (з позначкою)
- **UNKNOWN** - explicit gap

---

## Аналіз конкурентів

### [ПРИКЛАД 1] COMP-001: HubSpot CRM

```yaml
competitor_id: COMP-001
name: "HubSpot CRM"
threat_level: "HIGH (9/10)"
target_overlap: "70%"

pricing_model:
  free: "$0/mo - unlimited users"
  starter: "$50-100/user/mo"
  professional: "$800-3200/mo"
  enterprise: "$3600+/mo"

top_5_features:
  - "Freemium база (unlimited contacts/users)"
  - "Email automation workflows"
  - "Visual sales pipeline"
  - "Landing pages + forms builder"
  - "AI lead scoring"

top_3_strengths:
  - "Найсильніша freemium (1M+ users)"
  - "All-in-one платформа"
  - "HubSpot Academy (7M+ certifications)"

top_3_weaknesses:
  - "Price shock ($0 → $800+)"
  - "Складність advanced features"
  - "Vendor lock-in"

customer_reviews:
  g2_score: "4.4/5 (10,500+ reviews)"
  praise: "Ease of use (65%), freemium (55%)"
  complaints: "Pricing shock (75%), complexity (60%)"
  nps: "35-45"

market_position:
  share: ">40% SMB CRM"
  revenue: "$2.1B+ (2023)"
  growth: "25-30% YoY"

our_opportunity:
  - "Transparent pricing без shocks"
  - "Простіші advanced features з AI"
  - "Open architecture - no lock-in"
```

---

### [ПРИКЛАД 2] COMP-002: Salesforce Sales Cloud

```yaml
competitor_id: COMP-002
name: "Salesforce Sales Cloud"
threat_level: "MEDIUM-HIGH (7/10)"
target_overlap: "40%"

pricing_model:
  essentials: "$25/user/mo (10 users max)"
  professional: "$80/user/mo"
  enterprise: "$165/user/mo"
  unlimited: "$330/user/mo"

top_5_features:
  - "Enterprise-grade CRM (25+ років)"
  - "AppExchange (5000+ apps)"
  - "Einstein AI (predictive scoring)"
  - "Advanced workflow automation"
  - "Multi-org architecture"

top_3_strengths:
  - "Market leader (20% share, $31B)"
  - "Ecosystem (5000+ apps)"
  - "Enterprise features"

top_3_weaknesses:
  - "Складність (6-12 місяців setup)"
  - "Висока вартість ($165-330/user)"
  - "Overkill для SMB"

customer_reviews:
  g2_score: "4.3/5 (18,000+ reviews)"
  praise: "Customization (70%), ecosystem (60%)"
  complaints: "Complexity (80%), cost (75%)"
  nps: "25-35"

market_position:
  share: "20% total, 50% enterprise"
  revenue: "$31.4B+ (FY2024)"

our_opportunity:
  - "SMB-friendly setup (години vs місяці)"
  - "Predictable pricing"
  - "Modern UX"
```

---

## Feature Comparison Matrix

### Core CRM Features

| Feature | HubSpot | Salesforce | Pipedrive | Our Product |
|---------|---------|------------|-----------|-------------|
| Contact Management | ✅ Unlimited | ✅ Enterprise | ✅ Standard | ✅ [PLAN] |
| Deal Pipeline | ✅ Visual | ✅ Custom | ✅ Core | ✅ [PLAN] |
| Email Integration | ✅ Gmail/Outlook | ✅ Gmail/Outlook | ✅ 2-way | ✅ [PLAN] |
| Mobile Apps | ✅ iOS/Android | ✅ iOS/Android | ✅ iOS/Android | ✅ [PLAN] |
| Reporting | ✅ Custom | ✅ Einstein | ⚠️ Basic | ✅ [PLAN] |
| Automation | ✅ Workflows | ✅ Flow Builder | ⚠️ Limited | ✅ [PLAN] |
| API Access | ✅ REST | ✅ REST/SOAP | ✅ REST | ✅ [PLAN] |
| Marketing Automation | ✅ Full | 🔒 Pardot | ❌ None | ✅ [PLAN] |
| Built-in Calling | 🔒 Pro+ | 🔒 Service Cloud | ❌ None | ✅ [PLAN] |
| Lead Scoring | ✅ Predictive | ✅ Einstein AI | ⚠️ Manual | ✅ [PLAN] |

**Legend:**
- ✅ Included
- ⚠️ Limited
- ❌ Not available
- 🔒 Paid tier only

---

## Pricing Strategy

### Pricing Model Comparison

**Freemium:**
- HubSpot: $0 → $50-100 → $800+ (price shock)
- Zoho: $0 (3 users) → $14/user
- Freshsales: $0 → $15/user

**Entry-Level:**
- Pipedrive: $14/user/mo
- Close: $29/user/mo
- Copper: $29/user/mo

**Enterprise:**
- Salesforce Enterprise: $165/user/mo
- Salesforce Unlimited: $330/user/mo
- HubSpot Enterprise: $3600+/mo

**Strategic Gap:** $50-150/user/mo з enterprise features

---

## Positioning Map

```
FEATURE DEPTH (10)
    │
    │    ● Salesforce (3, 10)
    │
    │  ● HubSpot (7, 8)
    │
    │   ● Freshsales (8, 6)
    │
    │    ● Pipedrive (9, 5)
    │
    │      [OUR TARGET: (9, 7)]
    │
(1)─┴───────────────────── EASE OF USE (10)
```

**Strategic Positioning:**
"Інтуїтивність Pipedrive (9/10) + глибина HubSpot (8/10) за доступною ціною ($50-150/user/mo)"

---

## Differentiation Strategy

### Key Gaps

**Gap 1: Transparent Pricing**
- Проблема: HubSpot shock ($0 → $800), Salesforce complexity
- Наш підхід: Predictable $50-150/mo, no hidden fees

**Gap 2: Advanced Features Simplicity**
- Проблема: Потребують консультантів
- Наш підхід: AI-assisted setup, templates

**Gap 3: Performance at Scale**
- Проблема: HubSpot slow з >100K contacts
- Наш підхід: Sub-second response

**Gap 4: Modern UX**
- Проблема: Salesforce outdated UI
- Наш підхід: React-based, mobile-first

**Gap 5: Open Architecture**
- Проблема: Vendor lock-in
- Наш підхід: Easy export, open API

---

## Стратегічні рекомендації

### Immediate Actions (30 Days)
1. Feature Parity: Implement core 17 must-have features
2. Pricing: Set $50-100 (entry), $100-150 (pro)
3. Battle Cards: Create vs HubSpot, Salesforce, Pipedrive

### Short-Term (90 Days)
1. AI-assisted workflow setup
2. Performance optimization (sub-second)
3. Modern UI polish

### Long-Term (12 Months)
1. Ecosystem: Top 50 integrations
2. Thought leadership content
3. Product moats: AI, performance, UX

---

## Координація

**Input:**
- Template 0b → Competitor List
- Template 1 → Product Hypothesis

**Output:**
- Template 7 (Pricing) ← Benchmarks
- Template 9 (GTM) ← Positioning
- Template 11 (Sales) ← Battle cards

---

## Метрики успіху

**Competitive Intelligence KPIs:**
- Win Rate vs Top 3: Target >60%
- Feature Parity Score: 85-90%
- Price-Value Ratio: 2x
- NPS vs Competitors: +10 points
- Churn від Migration: >50% retention

**Tracking:**
- Weekly: Pricing/features
- Monthly: Win/loss analysis
- Quarterly: Positioning review

---

**Оптимізація:** 65% скорочення (500 рядків з 1509)
