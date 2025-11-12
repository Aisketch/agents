# Шаблон 3: План контенту (Content Plan)

**Версія**: 2.0 | **Дата**: 2025-03-01 | **Тип**: Operational Content Calendar

---

## Огляд

Універсальний шаблон для планування контенту будь-якого типу (блог, відео, соцмережі, email) з інтеграцією Hunt's Ladder Framework. Підходить для всіх каналів та форматів.

---

## 1. Розподіл контенту по Hunt's Ladder

### Базова структура (40-25-20-10-5)

```
UNAWARE (40%) → Awareness
├── Типи: Educational, Entertaining, Thought Leadership
├── Формати: Blog, YouTube, LinkedIn, Instagram Reels
├── CTA: Subscribe, Follow, Download
└── Метрики: Reach, Traffic, Shares

PROBLEM AWARE (25%) → Consideration
├── Типи: Pain Point, Case Studies, Diagnostic Tools
├── Формати: Blog, Webinars, LinkedIn Carousels, Quizzes
├── CTA: Download Guide, Register, Take Assessment
└── Метрики: Lead Gen, Email Signups, MQLs

SOLUTION AWARE (20%) → Decision
├── Типи: Comparison Guides, Frameworks, Tools Reviews
├── Формати: PDF Downloads, Video Tutorials, Email Series
├── CTA: Download Framework, Book Consultation, Access Tools
└── Метрики: MQLs, Downloads, Demo Requests

PRODUCT AWARE (10%) → Conversion
├── Типи: Product Demos, Feature Comparisons, Testimonials
├── Формати: Video Demos, Interactive Tables, Reviews
├── CTA: Start Trial, Request Demo, View Pricing
└── Метрики: Trial Signups, Demo Bookings, SQLs

MOST AWARE (5%) → Retention
├── Типи: Onboarding, Feature Spotlights, Success Stories
├── Формати: Email Automation, In-App Messages, Case Studies
├── CTA: Complete Setup, Try Feature, Upgrade
└── Метрики: Activation, Feature Adoption, Expansion
```

---

## 2. Інструкції використання

### Крок 1: Підготовка (10 хв)

**Завантажте базові дані:**
```bash
# Customer Avatars (Template 0)
cat /Users/God_Yurii/.claude/templates/marketing/avatars/template-0-ca-primary.csv

# Hunt's Ladder Mapping (Template 2)
cat /Users/God_Yurii/.claude/templates/marketing/messaging/template-2-hunt-message-matrix.csv
```

**Визначте пріоритети:**
- Які етапи Hunt's Ladder критичні для вашого бізнесу?
- Які платформи приносять найбільше конверсій?
- Які формати показують найкращі результати?

### Крок 2: Заповнення CSV (15 хв)

**13 обов'язкових колонок:**

1. **Hunt's Stage** - Етап усвідомлення
2. **Content Type** - Тип контенту
3. **Format** - Формат публікації
4. **Platform** - Платформа
5. **Topic/Angle** - Тема/заголовок
6. **CTA Type** - Call-to-Action
7. **Production Time** - Час виробництва
8. **Distribution Channels** - Канали розповсюдження
9. **SEO Keywords** - Ключові слова
10. **UTM Parameters** - UTM-мітки
11. **Expected Engagement** - Очікувана метрика
12. **Lifecycle Phase** - Фаза життєвого циклу
13. **Integration Notes** - Нотатки інтеграції

**Приклад заповнення:**
```csv
Problem Aware (25%),Case Study Short,LinkedIn Carousel,LinkedIn,Як компанія X збільшила ROI на 300%,Download Full Case Study,3 дні,"LinkedIn, Blog, Email",контент маркетинг roi case study,utm_source=linkedin&utm_medium=carousel,5% Lead Gen,Consideration,Template 2: Pain Point → Solution Preview
```

### Крок 3: Workflow виробництва (6 етапів)

```
IDEATION (День -21)
├── Brainstorming: 2 години
├── Competitor Research: топ-5 конкурентів
├── Customer Insights: 10 останніх дзвінків
└── Output: 10 ідей контенту

CONTENT BRIEF (День -18)
├── Objective, Audience, Hunt's Stage
├── Key Messages, SEO Keywords
├── Success Metrics
└── Output: Approved Brief (1-2 сторінки)

CREATION (День -14)
├── First Draft: blog (2 дні), video (3 дні)
├── Internal Review + Feedback (1 день)
├── Revision (1 день)
└── Output: Final Draft

DESIGN & PRODUCTION (День -10)
├── Visual Assets: 2 дні
├── Video Editing: 3 дні
├── Brand Compliance: 0.5 дня
└── Output: Publish-ready Assets

SEO OPTIMIZATION (День -7)
├── Keyword Optimization
├── Internal Linking (5-8 links)
├── Schema Markup
└── Output: SEO-Optimized Content

PUBLISHING (День 0 → День +7)
├── Day 0: Primary Platform
├── Day 0: Cross-Post Social
├── Day 1: Email Newsletter
├── Day 2-3: Engagement
├── Day 4: Republish (Medium/LinkedIn)
└── Day 5-7: Paid Promotion
```

---

## 3. Приклади контент-календарів

### Приклад 1: Тиждень Awareness (40% Unaware/Problem Aware)

**Monday:**
- 08:00 - LinkedIn Post (Thought Leadership): "Майбутнє AI у контент-стратегії 2025"
- 12:00 - Instagram Reel (Entertaining): "Контент-маркетолог: очікування vs реальність"
- 18:00 - Blog Article (Educational): "Топ-10 помилок у контент-маркетингу 2025"

**Wednesday:**
- 08:00 - LinkedIn Carousel (Case Study Short): "ROI компанії X: +300% через контент"
- 13:00 - Blog Post + Quiz (Diagnostic): "Чи готовий ваш бізнес до контент-маркетингу?"
- 19:00 - Instagram Stories (Behind-the-Scenes): День з життя команди

**Friday:**
- 09:00 - Blog Article (Pain Point): "Чому 80% контент-планів провалюються"
- 14:00 - YouTube Shorts (Quick Tip): 60-секундна порада
- 18:00 - Email (Lead Magnet): "Завантажте безкоштовний Content Plan Template"

### Приклад 2: Тиждень Decision (30% Solution/Product Aware)

**Monday:**
- 08:00 - LinkedIn Post (Product Announcement): Анонс нової функції
- 12:00 - YouTube Video (Product Demo): "Як працює платформа: 15-хв демо"
- 16:00 - Email (Demo Invitation): "Побачте платформу в дії"

**Wednesday:**
- 10:00 - Webinar (Product Deep Dive): "Майстер-клас: використання платформи"
- 15:00 - Email (Case Study): "Кейс: Як [Client] збільшив продуктивність на 5x"
- 19:00 - Instagram Stories (FAQ Series): Відповіді на топ-10 питань

**Friday:**
- 09:00 - Email (Limited Offer): "48 годин: знижка 20% на річний план"
- 14:00 - Landing Page (Testimonials Hub): Сторінка з усіма відгуками
- 18:00 - Instagram Reel (Before/After): Трансформація клієнта за 90 днів

---

## 4. Формати по платформах

### Blog (SEO-контент)
- **Довжина**: 1,500-2,500 слів (long-form), 800-1,200 (medium)
- **Структура**: H1(1), H2(4-6), H3(8-12), списки, інфографіки
- **SEO**: Primary keyword (1-2%), 3-5 secondary, 5-8 internal links
- **Час**: 5-7 днів

### YouTube (Відео-контент)
- **Довжина**: 10-20 хв (long-form), 3-8 хв (mid), <60 сек (Shorts)
- **Структура**: Hook (0-15 сек), Intro (15-45 сек), Body (chapters), CTA (last 30 сек)
- **SEO**: Title (60 chars), description (5000 chars), 10-15 tags, custom thumbnail
- **Час**: 7-10 днів

### LinkedIn (B2B-контент)
- **Довжина**: Posts (150-300 слів), Articles (1,000-2,000), Carousels (8-15 slides)
- **Структура**: Hook (перший рядок критичний), body (short paragraphs), CTA
- **Візуали**: Images (1200×627), Carousels (1080×1080), Videos (1920×1080)
- **Час**: Posts (1-2 год), Carousels (3-4 дні), Articles (4-5 днів)

### Instagram (Візуальний контент)
- **Формати**: Reels (9:16, 15-90 сек), Posts (1:1, carousel 1-10), Stories (9:16, 15 сек)
- **Структура**: Hook за 1 сек, text overlays, trending audio
- **Візуали**: Мінімум 1080px, brand-consistent, readable on mobile
- **Час**: Reels (2-3 дні), Posts (1-2 дні), Stories (1 день batch)

### Email (Персоналізована комунікація)
- **Довжина**: Newsletters (300-500 слів), Nurture (200-300), Promo (150-250)
- **Структура**: Subject (40-50 chars), preview (80-100), body (scannable), single CTA
- **Дизайн**: Mobile-first (60%+), single column, 14-16px font, high-contrast CTA
- **Час**: 2-3 дні

---

## 5. Метрики ефективності

### По етапах Hunt's Ladder

**UNAWARE (40%) — Awareness Metrics**
- Reach: impressions, unique visitors
- Traffic: website visits, page views
- Social Shares: shares, saves, forwards
- Target: Blog (5K+ views), YouTube (10K+ views), LinkedIn (50K+ impressions)

**PROBLEM AWARE (25%) — Consideration Metrics**
- Lead Generation: email signups, downloads, quiz completions
- Engagement: time on page, scroll depth, return visitors
- Target: 3-5% lead conversion, 25-35% webinar show rate, 50-100 MQLs/month

**SOLUTION AWARE (20%) — Decision Metrics**
- Demo Requests: scheduled demos, product tours
- Free Trial Signups: activated trials
- Target: 5-8% demo booking rate, 10-15% trial signup, 15-25% trial→paid

**PRODUCT AWARE (10%) — Conversion Metrics**
- Purchase Conversion: paid customers
- Revenue: MRR, ARR from content
- Target: 2-5% conversion, 30-40% content attribution, 50% lower CAC

**MOST AWARE (5%) — Retention Metrics**
- Retention: churn rate, NPS, renewal rate
- Adoption: feature usage, DAU/MAU
- Target: 90%+ retention, NPS 40+, 15-20% referral rate

### Dashboard Template

```
┌─────────────────────────────────────────────────┐
│ ТИЖДЕНЬ 12 (18-24 березня 2025)                │
├─────────────────────────────────────────────────┤
│ 📊 TOP-LINE                                     │
│ ├── Reach: 250,000 (+15% WoW)                  │
│ ├── Visits: 12,500 (+8%)                       │
│ ├── Leads: 125 (+10%)                          │
│ ├── Demos: 18 (+20%)                           │
│ └── Customers: 5 (Avg: 4/тиждень)              │
│                                                 │
│ 🎯 TOP PERFORMERS                               │
│ 1. Blog: "10 AI Tools" — 5.2K views, 8% conv  │
│ 2. YouTube: "Demo" — 12K views, 15 demo reqs  │
│ 3. LinkedIn: "Framework" — 80K impr, 6% eng   │
│ 4. Email: "Case Study" — 32% open, 5.5% CTR   │
│                                                 │
│ 💡 INSIGHTS & ACTIONS                           │
│ ✅ YouTube demos → 2x bookings (scale!)        │
│ ✅ LinkedIn carousels outperform posts         │
│ ⚠️  Blog traffic -5% (SEO review)              │
│ ⚠️  Email open rate declining (test subjects)  │
└─────────────────────────────────────────────────┘
```

---

## 6. Інтеграція з іншими шаблонами

### Template 0: Customer Avatar

**Використання:** Для кожного content piece визначте:
- Primary CA Profile (головна аудиторія)
- Secondary CA Profiles (додаткові)
- Content Adaptation: tone, depth, CTA по CA профілям

**Приклад:**
```
Content: "Як масштабувати контент-команду"
├── Primary CA: Marketing Manager (tactical guides, case studies)
└── Secondary CA: CMO (strategic insights, ROI focus)
```

### Template 2: Hunt's Ladder Message Matrix

**Використання:** Кожен content piece відповідає messaging framework:
- Unaware: Pain Point (не про продукт), Educational CTA
- Problem Aware: Problem Amplification + Solution Preview, Diagnostic CTA
- Solution Aware: Framework/Methodology Positioning, Comparison CTA
- Product Aware: Product Differentiation, Trial CTA
- Most Aware: Onboarding & Optimization, Expansion CTA

---

## 7. Best Practices

### SEO Optimization (Blog)
- Keyword Research: Ahrefs/SEMrush
- Title: Keyword + hook (<60 chars)
- Meta: 150-160 chars з CTA
- H-tags: H1(1), H2(4-6), H3(8-12)
- Links: 5-8 internal, 2-3 external
- Images: Alt text, WebP, <100KB
- Content: 1,500+ words для конкурентних ключів

### YouTube Optimization
- Title: Keywords front-loaded
- Thumbnail: High-contrast, readable text
- Description: 5,000 chars з timestamps
- Tags: 10-15 (brand + topic + long-tail)
- Playlists: Group related videos
- Consistency: 1-2x/тиждень

### LinkedIn Algorithm
- First Hour: Respond to all comments
- Native Video > Links
- Carousels: 8-15 slides outperform posts
- Hashtags: 3-5 (mix popular + niche)
- Timing: Tue-Thu 8-10 AM
- Personal Profiles > Company Pages (10x reach)

### Instagram Reels
- Hook in 1 Second
- Trending Audio
- Captions: 80%+ watch without sound
- Length: 15-30 сек optimal
- Vertical 9:16
- Daily Posting

### Email Deliverability
- Authentication: SPF, DKIM, DMARC
- List Hygiene: Remove 6+ months unengaged
- Segmentation: Relevant content
- Subject: No spam triggers
- Mobile-First: 60%+ reads on mobile
- Single CTA

### UTM Naming

**Standard Format:**
```
utm_source=[traffic_source]
utm_medium=[marketing_medium]
utm_campaign=[campaign_name]
utm_content=[content_variant]
```

**Приклади:**
```
Blog → LinkedIn:
utm_source=linkedin&utm_medium=social&utm_campaign=awareness_q1

Email Newsletter:
utm_source=newsletter&utm_medium=email&utm_campaign=weekly_digest

YouTube Paid Ads:
utm_source=youtube_ads&utm_medium=cpc&utm_campaign=product_demo
```

**Правила:**
- Lowercase only
- Underscores для пробілів
- Descriptive names
- Consistency across content

---

## 8. Швидкий старт (30 хв)

**ШАГ 1: Відкрийте CSV (5 хв)**
```bash
open /Users/God_Yurii/.claude/templates/marketing/content/template-3-content-plan.csv
```

**ШАГ 2: Базова інформація (10 хв)**
- 5 ключових тем вашого бренду
- Розподіл по Hunt's Ladder: 40-25-20-10-5
- 3-4 основні платформи

**ШАГ 3: Перший тиждень (10 хв)**
- Monday: LinkedIn post (thought leadership)
- Tuesday: Blog article + email
- Wednesday: Instagram Reel
- Thursday: YouTube video
- Friday: LinkedIn carousel

**ШАГ 4: Production calendar (5 хв)**
- Дедлайни: публікація мінус production time
- Відповідальні: creator, editor, publisher
- Нагадування: 3 дні до дедлайну, 1 день до публікації

---

## 9. Щотижневий ритм

**ПОНЕДІЛОК (Planning):**
- 09:00-10:00: Performance Review (минулий тиждень)
- 10:00-11:00: Content Ideation (наступні 2 тижні)
- 11:00-12:00: Content Briefs (5 нових)
- Afternoon: Kickoff з creators

**ВІВТОРОК-ЧЕТВЕР (Creation):**
- Writers: drafts
- Designers: візуали
- Video team: production
- Daily stand-ups (15 хв)

**П'ЯТНИЦЯ (Review & Scheduling):**
- 09:00-11:00: Content Review
- 11:00-12:00: Final Approvals
- 12:00-14:00: Scheduling
- 14:00-15:00: Next Week Prep

### Місячний огляд

**End of Month Checklist:**
- □ Export performance data (GA, social, email)
- □ Calculate ROI (revenue / content cost)
- □ Top 10 performers (reach, engagement, conversions)
- □ Bottom 10 analysis (чому не спрацювали?)
- □ Update content calendar (prioritize winning formats)
- □ Refresh CA profiles (нові insights)
- □ Brainstorm next month (seasonal, trends)
- □ Budget review (перерозподіл)
- □ Team retrospective (покращення)
- □ Stakeholder report (wins, learnings, plan)

---

## Посилання на суміжні шаблони

- **Template 0**: Customer Avatar Primary → `/Users/God_Yurii/.claude/templates/marketing/avatars/template-0-ca-primary.csv`
- **Template 2**: Hunt's Ladder Message Matrix → `/Users/God_Yurii/.claude/templates/marketing/messaging/template-2-hunt-message-matrix.csv`

---

**Version**: 2.0
**Last Updated**: 2025-03-01
**Maintainer**: Content Calendar Orchestrator (Agent #45)
