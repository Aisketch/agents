# Hunt's Ladder + Customer Journey Map (CJM) — Інтеграційний шаблон

**Версія**: 2.0 (оптимізована)
**Створено**: 2025-02-11
**Оновлено**: 2025-11-03
**Мета**: Інтеграція 5-стадійної моделі обізнаності (Hunt's Ladder) з Customer Journey Map для точного таргетування повідомлень та оптимізації конверсії

---

## Огляд шаблону

Цей шаблон поєднує рівні обізнаності клієнта з touchpoints подорожі для доставки правильного повідомлення в правильний час.

**Ключовий фреймворк**: Eugene Schwartz "Breakthrough Advertising" (1966) — Hunt's Ladder (5 рівнів обізнаності)

**Головний принцип**: 85% вашого ринку НЕ готові купувати негайно. Більшість маркетингу таргетує Stages 4-5 (15%), ігноруючи 85%.

---

## Розділ 1: П'ять рівнів обізнаності Hunt's Ladder

### Візуальна драбина обізнаності

```
STAGE 5: Most Aware     ← 5% ринку (готові купити)
         ↑
STAGE 4: Product Aware  ← 10% ринку (порівнюють варіанти)
         ↑
STAGE 3: Solution Aware ← 20% ринку (знають про категорію рішень)
         ↑
STAGE 2: Problem Aware  ← 40% ринку (відчувають біль, не знають рішення)
         ↑
STAGE 1: Unaware        ← 25% ринку (не знають про проблему)
```

**Критичний інсайт**: 80% TAM у Stages 1-3 (не шукають активно ВАШІ продукти).

---

### Рівень 1: Unaware (Не усвідомлює проблему)

**Характеристики CA**:
- Не знає про проблему, рішення, ваш продукт
- Ментальний стан: "Все нормально"
- Не гуглить проблему
- Споживає розважальний/освітній контент

**Розмір ринку**: ~25% TAM

---

**Завдання маркетингу**: Створити усвідомленість проблеми (НЕ продавати рішення)

**Що робити**:
- ✅ Pattern interrupt: "Ви витрачаєте 500+ годин/рік на це"
- ✅ Порівняння з топ-виконавцями
- ✅ Шокуючі статистики
- ✅ Thought leadership

**Типи контенту**:
- Viral social posts
- Industry benchmark reports
- Infographics про hidden costs
- PR/media coverage

[ПРИКЛАД — Хук для блогу]:
> "Ви витрачаєте 416 годин/рік на те, що топ-20% робить за 80 годин. Ось чому."

**CJM Touchpoints**:
- Social media (discovery)
- LinkedIn thought leadership
- Podcast appearances

**Метрики успіху**:
- Impressions, reach
- Engagement rate
- Brand awareness lift

**Тегування**:
- `urgency_level`: low
- `awareness_stage`: 1-unaware
- `cjm_stage`: pre-awareness

---

### Рівень 2: Problem Aware (Усвідомлює проблему)

**Характеристики CA**:
- ✅ Визнає проблему
- ✅ Відчуває біль
- ❌ Не знає про рішення
- Пошукова поведінка: "Why does [task] take so long?" (problem-focused)

**Розмір ринку**: ~40% TAM (найбільший сегмент)

---

**Завдання маркетингу**: Представити категорію рішень (НЕ ваш продукт)

**Що робити**:
- ✅ Валідувати біль: "Це РЕАЛЬНА проблема"
- ✅ Показати категорію: "AI-інструменти вирішують це"
- ✅ Змінити переконання: "Не потрібно робити вручну"
- ✅ Case studies трансформацій

**Типи контенту**:
- Problem deep-dive posts (2000-3000 слів)
- "Why this is hard" videos
- Solution category education
- Webinars: "3 підходи до вирішення [проблема]"

[ПРИКЛАД — Хук]:
> "Витратили 10 годин на контент цього тижня? Ось як інші витратили лише 1 годину"

**CJM Touchpoints**:
- SEO (problem-focused keywords)
- YouTube tutorials
- Community forums

**Метрики успіху**:
- Time on page
- Email opt-in rate
- Progression to Stage 3

**Тегування**:
- `urgency_level`: medium
- `awareness_stage`: 2-problem-aware
- `cjm_stage`: awareness

---

### Рівень 3: Solution Aware (Усвідомлює категорію рішень)

**Характеристики CA**:
- ✅ Проблема зрозуміла
- ✅ Категорія рішень відома (AI tools, agencies, templates)
- ✅ Активно досліджує варіанти
- ❌ Не звузили до конкретних продуктів

**Розмір ринку**: ~20% TAM

---

**Завдання маркетингу**: Представити ВАШ продукт як best-in-category

**Що робити**:
- ✅ Порівняння категорії: "Є 3 типи рішень: A, B, C"
- ✅ Позиціонувати себе: "Ми тип C, ось чому"
- ✅ Educational selling: "Як оцінювати варіанти"
- ✅ Decision framework

**Типи контенту**:
- Buyer's guides (comprehensive, objective)
- "How to choose" articles
- Category education webinars
- Interactive quiz: "Find Your Best Solution Type"

[ПРИКЛАД — Decision Matrix]:
> | Потреба | Agency | Freelancer | DIY Tools | AI System |
> |---------|--------|------------|-----------|-----------|
> | Hands-off | ✓ | | | ✓ |
> | Доступно | | ✓ | ✓ | ✓ |
> | Brand control | | | ✓ | ✓ |
> | Time-saving | ✓ | | | ✓ |
>
> **Якщо потрібні всі 4 → тільки AI Systems**

**CJM Touchpoints**:
- SEO (solution-category keywords)
- Review sites (G2, Capterra)
- Comparison landing pages

**Метрики успіху**:
- Product page visits
- Demo/trial requests
- Email engagement

**Тегування**:
- `urgency_level`: medium-high
- `awareness_stage`: 3-solution-aware
- `cjm_stage`: consideration

---

### Рівень 4: Product Aware (Усвідомлює ВАШ продукт)

**Характеристики CA**:
- ✅ Знає проблему, категорію, ВАШ продукт
- ✅ Ви в consideration set з 2-3 конкурентами
- ❌ Ще не вирішили обрати ВАС
- Пошукова поведінка: "[Your Brand] review", "[Your Product] vs [Competitor]"

**Розмір ринку**: ~10% TAM

---

**Завдання маркетингу**: Обробити заперечення, довести перевагу

**Що робити**:
- ✅ Пряме порівняння: "Ми vs [Competitor A]"
- ✅ Адресувати заперечення: "Чому ми коштуємо більше (і чому це варто)"
- ✅ Social proof: "Чому 500+ перейшли від [Competitor]"
- ✅ Risk reversal: trial, гарантії

**Типи контенту**:
- Direct comparison pages
- Detailed case studies (ROI, metrics)
- ROI calculators
- Video testimonials

[ПРИКЛАД — Comparison Table]:
> | Feature | Competitor A | Ми | Чому важливо |
> |---------|--------------|-----|--------------|
> | Setup Time | 2-3 години | 10 хвилин | Результати в день 1 |
> | Brand Voice | Generic AI | Ваш голос | Звучите як ви |
> | Price | $147/міс | $97/міс | 34% дешевше |

**CJM Touchpoints**:
- Branded search ads
- Comparison landing pages
- Sales conversations

**Метрики успіху**:
- Trial signups
- Demo bookings
- Purchase conversion rate

**Тегування**:
- `urgency_level`: high
- `awareness_stage`: 4-product-aware
- `cjm_stage`: decision

---

### Рівень 5: Most Aware (Готовий купити)

**Характеристики CA**:
- ✅ Знає: проблему, категорію, ВАШ продукт — той самий
- ❌ Ще не купив (останні вагання)
- Поведінка: Відвідав pricing 3+ рази, abandoned cart, trial day 12-14

**Розмір ринку**: ~5% TAM

---

**Завдання маркетингу**: Прибрати тертя, тригернути дію

**Що робити**:
- ✅ Urgency: "Trial ends in 2 days"
- ✅ Risk reversal: "30-day money-back"
- ✅ Decision simplification: "Більшість як ви обирають Pro"
- ✅ Scarcity: "Lock in pricing before increase"

**Типи контенту**:
- Abandoned cart emails (automated)
- Trial expiration reminders
- Founder's personal email
- Live chat nudges

[ПРИКЛАД — Email (Trial Ending)]:
> **Тема**: Ваш trial закінчується через 48 годин, Sarah
>
> Ви створили 18 постів за 12 днів (9 годин заощаджено).
>
> Trial закінчується в п'ятницю. Після — втрачаєте:
> - Custom brand voice profile
> - 18 drafted posts
> - Saved templates
>
> **Зберегти все**: апгрейд до Pro ($97/міс).
>
> **Нульовий ризик**: Якщо не економите 5+ годин/тиждень за 30 днів → повний refund.
>
> [Апгрейд до Pro - $97/міс]
>
> **P.S.** Ціна → $147/міс з 1 березня. Зафіксуйте $97 сьогодні.

**CJM Touchpoints**:
- Email automation
- Retargeting ads
- In-app messages
- SMS (якщо permission granted)

**Метрики успіху**:
- Trial → paid conversion
- Cart recovery rate
- Revenue per lead

**Тегування**:
- `urgency_level`: critical
- `awareness_stage`: 5-most-aware
- `cjm_stage`: purchase/conversion

---

## Розділ 2: Інтеграція Hunt's Ladder в CJM

### Зведена таблиця CJM-Awareness Integration

| CJM Stage | Hunt's Ladder | Primary Touchpoints | Customer Emotions | Content Types | Key Metrics |
|-----------|---------------|---------------------|-------------------|---------------|-------------|
| **Pre-Awareness** | Stage 1: Unaware | Social media, PR, viral content | Curiosity, interest | Viral posts, thought leadership | Impressions, reach |
| **Awareness** | Stage 1→2: Unaware → Problem Aware | Educational content, Google discovery | Surprise → frustration | Calculators, quizzes, benchmark reports | Time on page, email opt-ins |
| **Consideration** | Stage 2→3: Problem Aware → Solution Aware | Landing pages, reviews, tutorials, webinars | Hope → skepticism | Solution comparisons, buyer's guides | Demo requests, trial signups |
| **Evaluation** | Stage 3→4: Solution Aware → Product Aware | Product pages, demos, trials, sales calls | Interest → doubt | Product comparisons, ROI calculators | Trial activation, sales calls |
| **Decision** | Stage 4→5: Product Aware → Most Aware | Pricing pages, checkout, trial expiration emails | Excitement → fear | Abandoned cart emails, trial reminders | Cart abandonment, trial→paid conversion |
| **Purchase** | Stage 5: Most Aware (converted) | Checkout, onboarding, welcome sequences | Relief, satisfaction | Welcome emails, setup guides | Onboarding completion, activation |
| **Retention** | Stage 5: Most Aware (ongoing) | Product usage, support, community | Satisfaction → loyalty | Feature announcements, advanced tips | NPS, retention rate |
| **Advocacy** | Stage 5: Most Aware (evangelists) | Referral programs, case studies, reviews | Pride, evangelism | Referral content, testimonial requests | Referral rate, review generation |

---

### Тригери переходів між рівнями

#### Trigger 1: Unaware → Problem Aware

**Сигнал**: Engagement з awareness контентом (>2 хв на сторінці, quiz completion, calculator use)

**Bridge Content**:
- "How much time are you REALLY wasting?" quiz
- "Hidden cost calculator" tool
- "Benchmark yourself" assessment

**Стратегія**:
- Retargeting з problem-quantification контентом
- Email sequence: awareness → problem realization (3 email)

---

#### Trigger 2: Problem Aware → Solution Aware

**Сигнал**: 3+ візити до problem контенту, email opens на problem topics

**Bridge Content**:
- "4 Ways to Solve [Problem]: Which Is Right for You?"
- "Old Way vs New Way" comparison
- "Solution Landscape 2025" buyer's guide

**Стратегія**:
- Retargeting з solution-category контентом
- Email nurture: problem validation → solution category (5 email)

---

#### Trigger 3: Solution Aware → Product Aware

**Сигнал**: Downloads buyer's guide, attends webinar, visits "best [solution]" pages

**Bridge Content**:
- "See [Your Product] in action: 5-min demo video"
- "[Your Product] vs [Category]: Why different"
- Interactive demo в браузері

**Стратегія**:
- Retargeting з product-specific контентом
- Email series: solution education → product intro (4 email)

---

#### Trigger 4: Product Aware → Most Aware

**Сигнал**: Visits pricing page, starts trial, attends demo, sales call

**Bridge Content**:
- "Pro vs Enterprise: Which plan right for your team?"
- "ROI Calculator: See your savings"
- "Try [Your Product] free 14 days (no credit card)"

**Стратегія**:
- Cart abandonment sequence (3 email / 7 days)
- Trial activation nudges (in-app + email)

---

#### Trigger 5: Most Aware → Purchase

**Сигнал**: Adds to cart (no purchase), trial day 10+ (no upgrade), pricing page 3+ visits

**Bridge Content**:
- "Your trial ends in 48 hours" urgency email
- "30-day money-back guarantee" risk reversal
- "Lock in $97 before $147 increase" scarcity

**Стратегія**:
- Abandoned cart recovery (email + SMS + retargeting)
- Trial expiration countdown (daily email останні 3 дні)
- Founder's personal email

---

## Розділ 3: Messaging Matrix 5x3 (Awareness Stage × Messaging Angle)

### Stage 1: Unaware

| Angle | Message Example | Tags |
|-------|-----------------|------|
| **Rational** | "Industry benchmark: Top 20% витрачають 80% менше часу на [task]" | `urgency_level`: low, `complexity_level`: low |
| **Emotional** | "Втомилися від відчуття, що завжди позаду на [task]? Не лінощі. Ваш процес зламаний." | `urgency_level`: low, `complexity_level`: low |
| **Social Proof** | "Поки ви витрачаєте 10 год/тиждень, топ-виконавці витрачають 90 хв. Ось як." | `urgency_level`: low, `complexity_level`: low |

---

### Stage 2: Problem Aware

| Angle | Message Example | Tags |
|-------|-----------------|------|
| **Rational** | "Break down: якщо 10 год/тиждень на [task], 7 годин — автоматизуються." | `urgency_level`: medium, `complexity_level`: medium |
| **Emotional** | "Не треба жертвувати вихідними для [task]. І тепер ви не мусите." | `urgency_level`: medium, `complexity_level`: low |
| **Social Proof** | "Приєднуйтесь до 10,000+ [role], які втекли від 10-год [task] пастки." | `urgency_level`: medium, `complexity_level`: low |

---

### Stage 3: Solution Aware

| Angle | Message Example | Tags |
|-------|-----------------|------|
| **Rational** | "Agencies: $5K/міс. Freelancers: $2K + management. AI tools: $100. Ось catch кожного." | `urgency_level`: medium, `complexity_level`: high |
| **Emotional** | "Нарешті, [solution type], який не примушує вибирати між якістю, ціною та часом." | `urgency_level`: medium, `complexity_level`: low |
| **Social Proof** | "Чому 2,000+ [role] перейшли від agencies до [solution type] в 2024 (заощадили $40K/рік)." | `urgency_level`: medium, `complexity_level`: medium |

---

### Stage 4: Product Aware

| Angle | Message Example | Tags |
|-------|-----------------|------|
| **Rational** | "[Your Product] vs [Competitor A]: порівняння. Ми на 34% дешевші з 2x features." | `urgency_level`: high, `complexity_level`: high |
| **Emotional** | "Уявіть понеділки, де [task] вже зроблено. Це реальність користувачів [Your Product]." | `urgency_level`: high, `complexity_level`: low |
| **Social Proof** | "Чому 500+ клієнтів перейшли від [Competitor] до [Your Product] (з доказами)." | `urgency_level`: high, `complexity_level`: medium |

---

### Stage 5: Most Aware

| Angle | Message Example | Tags |
|-------|-----------------|------|
| **Rational** | "Trial закінчується через 48 год. Апгрейд → зберегти 18 posts + lock $97 до збільшення $147." | `urgency_level`: critical, `complexity_level`: low |
| **Emotional** | "Не повертайтеся до 10-год [task] тижнів. Зберігайте relief останніх 2 тижнів." | `urgency_level`: critical, `complexity_level`: low |
| **Social Proof** | "97% trial users, які апгрейдилися → активні 12 міс пізніше. Приєднуйтесь." | `urgency_level`: critical, `complexity_level`: low |

---

## Розділ 4: Content Sequencing Strategy

### Content Funnel Architecture

```
STAGE 1: Unaware
├── Viral social posts
├── Thought leadership articles
├── Industry benchmark reports
└── "Did you know?" educational content
        ↓
    [BRIDGE: Problem awareness campaign]
    → Quiz, Calculator, Benchmark tool
        ↓
STAGE 2: Problem Aware
├── Problem deep-dive blog posts
├── "Why hard" explainer videos
├── Case studies (pain → relief)
└── Solution category education
        ↓
    [BRIDGE: Solution category education]
    → Buyer's guide, Webinar, "Old vs New"
        ↓
STAGE 3: Solution Aware
├── Solution comparison charts
├── "How to choose" frameworks
├── Category listicles ("Top 10")
└── Interactive solution finder quiz
        ↓
    [BRIDGE: Product introduction]
    → Demo video, Product comparison, Case study
        ↓
STAGE 4: Product Aware
├── Direct product comparisons
├── Detailed case studies (ROI)
├── ROI calculators
└── Video testimonials
        ↓
    [BRIDGE: Risk reversal & urgency]
    → Free trial, Money-back guarantee, Pricing lock
        ↓
STAGE 5: Most Aware
├── Abandoned cart recovery
├── Trial expiration countdowns
├── Plan comparison tools
└── Founder's personal email
        ↓
    PURCHASE
```

---

### Email Automation Sequences

#### Stage 1→2 Email Sequence (Problem Awareness)

1. **Day 0**: "Ви пройшли [quiz]. Ось ваші результати (і що вони значать)."
2. **Day 3**: "Прихована ціна [activity]: Як [problem] впливає на [goal]."
3. **Day 7**: "Industry benchmark: Де ви стоїте vs топ-виконавці."

---

#### Stage 2→3 Email Sequence (Solution Education)

1. **Day 0**: "Дякуємо за [problem guide]. Ось що більшість робить далі."
2. **Day 4**: "4 типи рішень для [problem]: Pros, cons, best fit."
3. **Day 7**: "Як обрати правильне рішення для вашої ситуації."
4. **Day 10**: "[Webinar] 3 підходи до вирішення [Problem] (Live Q&A)."
5. **Day 14**: "[Buyer's guide] Complete 2025 Buyer's Guide."

---

#### Stage 4→5 Email Sequence (Trial Activation)

1. **Day 0**: "Welcome to [Your Product]! 14-day trial roadmap."
2. **Day 2**: "Quick win: Створіть перший [output] за 10 хв."
3. **Day 5**: "Halfway через trial. Потрібна допомога з [goal]?"
4. **Day 10**: "Pro tip: Найуспішніші користувачі роблять ЦЕ в перші 2 тижні."

---

#### Stage 5→Purchase Email Sequence (Conversion Urgency)

1. **Trial Day 12**: "Trial закінчується через 48 год. Ось що втратите."
2. **Trial Day 13**: "Lock $97 pricing до збільшення до $147 (1 березня)."
3. **Trial Day 14** (6 год до expiration): "Останній шанс: Апгрейд зараз → зберегти [value]."
4. **Post-Trial Day 1**: "Trial закінчився. Реактивуйте → continue [benefit]."
5. **Post-Trial Day 3**: "Ми скучили. Повертайтеся з 20% off першого місяця."

---

## Розділ 5: Retargeting Strategies by Awareness Stage

### Stage 1: Unaware (Awareness Creation Retargeting)

**Audience**: Engaged з viral post, watched >25% awareness video

**Retargeting Ad**:
- **Headline**: "Ви можете бути в bottom 20% [Task] Efficiency (2-Min Quiz)"
- **CTA**: "Take Free Efficiency Quiz"
- **Landing Page**: Quiz → results → email capture → Stage 2 nurture

**Budget**: 20% total ad spend

---

### Stage 2: Problem Aware (Solution Discovery Retargeting)

**Audience**: Completed quiz, read problem post (>2 min)

**Retargeting Ad**:
- **Headline**: "Є кращий спосіб [Solve Problem]"
- **CTA**: "Download Free Buyer's Guide"
- **Landing Page**: Buyer's guide → email → Stage 3 nurture

**Budget**: 25% total ad spend

---

### Stage 3: Solution Aware (Product Introduction Retargeting)

**Audience**: Downloaded buyer's guide, attended webinar

**Retargeting Ad**:
- **Headline**: "See [Your Product] in Action (5-Min Demo)"
- **CTA**: "Watch 5-Min Demo"
- **Landing Page**: Demo video → trial CTA → Stage 4 nurture

**Budget**: 20% total ad spend

---

### Stage 4: Product Aware (Conversion Retargeting)

**Audience**: Visited pricing, watched demo, started (not completed) trial signup

**Retargeting Ad**:
- **Headline**: "Start Free 14-Day Trial (No Credit Card)"
- **CTA**: "Start Free Trial"
- **Landing Page**: Trial signup (minimal friction) → immediate access

**Budget**: 25% total ad spend

---

### Stage 5: Most Aware (Cart Recovery Retargeting)

**Audience**: Abandoned cart, trial day 10+ (no upgrade), 3+ pricing visits

**Retargeting Ad**:
- **Headline**: "Trial Ends in 48 Hours — Lock in $97 Pricing"
- **CTA**: "Upgrade Now"
- **Landing Page**: One-click upgrade (pre-filled) → paid access

**Budget**: 10% total ad spend

---

## Розділ 6: Tools Section

### Tool 1: GA4 Setup для Awareness Stage Tracking

#### Custom Events

**Event: `awareness_stage_1_engage`** (Unaware → Problem Aware)

```javascript
gtag('event', 'awareness_stage_1_engage', {
  'event_category': 'Hunt\'s Ladder',
  'event_label': 'Unaware to Problem Aware',
  'content_type': 'quiz_completion',
  'time_on_page_seconds': 120,
  'user_id': '{{user_id}}'
});
```

**Event: `awareness_stage_2_engage`** (Problem Aware → Solution Aware)

```javascript
gtag('event', 'awareness_stage_2_engage', {
  'event_category': 'Hunt\'s Ladder',
  'event_label': 'Problem Aware to Solution Aware',
  'content_type': 'buyers_guide_download',
  'user_id': '{{user_id}}'
});
```

---

#### Custom Dimensions

**Navigate to**: GA4 Admin → Data display → Custom definitions

**Dimension 1: Awareness Stage**
- Name: `awareness_stage`
- Scope: User
- Description: Current Hunt's Ladder stage (1-5)

**Dimension 2: Content Type**
- Name: `content_type`
- Scope: Event
- Description: Content що тригернув stage transition

---

#### Funnel Report: Hunt's Ladder Progression

**Technique**: Funnel exploration

**Steps**:
1. `awareness_stage_1_engage` (Unaware → Problem Aware)
2. `awareness_stage_2_engage` (Problem Aware → Solution Aware)
3. `awareness_stage_3_engage` (Solution Aware → Product Aware)
4. `awareness_stage_4_engage` (Product Aware → Most Aware)
5. `purchase` (Most Aware → Customer)

**Breakdown**: `content_type` (який контент працює найкраще)

**Insights**:
- Stage-to-stage conversion rates
- Time to progress між stages
- Content effectiveness
- Cohort analysis

---

### Tool 2: UTM Parameter Naming Conventions

#### UTM Structure

**Format**: `utm_campaign=[awareness_stage]_[content_type]_[campaign_name]`

**Stage 1 (Unaware):**
```
utm_source=linkedin
utm_medium=social
utm_campaign=stage1_viral_post_hidden_cost
utm_content=post_version_a
```

**Stage 3 (Solution Aware):**
```
utm_source=email
utm_medium=nurture
utm_campaign=stage3_buyers_guide_download
utm_content=email_4
```

**Stage 5 (Most Aware):**
```
utm_source=email
utm_medium=automation
utm_campaign=stage5_cart_abandonment_recovery
utm_content=email_2_urgency
```

---

#### Best Practices

**Do's**:
- ✅ Lowercase завжди
- ✅ Underscores для spaces
- ✅ Включати awareness stage (`stage1_`, `stage2_`)
- ✅ Специфікувати content type

**Don'ts**:
- ❌ Не міксувати naming conventions
- ❌ Не використовувати special characters
- ❌ Не робити UTMs занадто довгими

---

### Tool 3: Lead Scoring Framework (Awareness Stage-Based)

#### Lead Score Calculation

| Action | Stage Movement | Points | Explanation |
|--------|----------------|--------|-------------|
| Engages з viral post (2+ min) | Stage 1 → 2 | +5 | Problem awareness |
| Completes efficiency quiz | Stage 1 → 2 | +10 | Active recognition |
| Downloads problem content | Stage 2 | +8 | Deep engagement |
| Downloads buyer's guide | Stage 2 → 3 | +15 | Solution research |
| Attends solution webinar | Stage 2 → 3 | +20 | Active education |
| Watches product demo | Stage 3 → 4 | +25 | Product evaluation |
| Visits pricing page | Stage 4 | +30 | High intent |
| Starts trial signup | Stage 4 → 5 | +40 | Very high intent |
| Completes trial signup | Stage 5 | +50 | In trial |
| Adds to cart (no purchase) | Stage 5 | +60 | Cart abandoner |
| Trial day 10+ (no upgrade) | Stage 5 | +70 | Urgency |

---

#### Lead Qualification Tiers

**Tier 1: Cold Lead (0-20 points)** — Stage 1-2
- **Action**: Nurture з educational content
- **CTA**: "Download free guide", "Take quiz"

**Tier 2: Warm Lead (21-50 points)** — Stage 2-3
- **Action**: Solution education, invite to webinars
- **CTA**: "Attend webinar", "Download buyer's guide"

**Tier 3: Hot Lead (51-80 points)** — Stage 3-4
- **Action**: Product-focused nurture, demos, sales calls
- **CTA**: "Start trial", "Book demo"

**Tier 4: Very Hot Lead (81-100 points)** — Stage 4-5
- **Action**: High-touch sales, urgency campaigns, founder email
- **CTA**: "Upgrade now", "Complete purchase"

---

#### Lead Score Decay (Time-Based)

**Decay Rules**:
- No engagement 7 days: -5 points
- No engagement 14 days: -10 points (cumulative -15)
- No engagement 30 days: -15 points (cumulative -30)
- No engagement 60 days: Reset to 0

**Exception**: Trial users (Stage 5) НЕ decay під час trial

---

## Розділ 7: Quick Reference Cheat Sheet

### Hunt's Ladder At-a-Glance

| Stage | % Market | Mental State | Goal | Content Focus |
|-------|----------|--------------|------|---------------|
| 1: Unaware | 25% | "No problem" | Create awareness | Viral posts, stats |
| 2: Problem Aware | 40% | "This sucks" | Show solutions exist | Problem deep-dives |
| 3: Solution Aware | 20% | "What's best?" | Educate on categories | Buyer's guides |
| 4: Product Aware | 10% | "Is this THE one?" | Prove superiority | Product comparisons |
| 5: Most Aware | 5% | "Buy NOW?" | Remove friction | Urgency, guarantees |

---

### Content Priority Quick Calc

**Current Audit (приклад)**:
- Stage 1-2 content: 7 pieces (17% total)
- Stage 4-5 content: 25 pieces (62% total)

**Ideal Distribution**:
- Stage 1-2 → 65% content (вони 65% ринку)
- Stage 4-5 → 15% content (вони 15% ринку)

**Action**: Створити 3-4x більше Stage 1-2 контенту

---

### Messaging Decision Tree

```
START: Який stage мій audience?
    │
    ├─→ Stage 1? → Shock → Quantify → Compare → Next: Stage 2
    ├─→ Stage 2? → Validate pain → Reveal category → Proof → Next: Stage 3
    ├─→ Stage 3? → Map landscape → Framework → Position → Next: Stage 4
    ├─→ Stage 4? → Acknowledge comparison → Differentiate → Risk reversal → Trial
    └─→ Stage 5? → Remove friction → Urgency → Simplify → NOW → Purchase
```

---

## Appendix: Eugene Schwartz's Original Framework (1966)

**Source**: "Breakthrough Advertising" by Eugene Schwartz

### Core Principle (пряма цитата)

> "The power, the force, the overwhelming urge to own that makes advertising work, comes from the market itself, and not from the copy. Copy cannot create desire for a product. It can only take the hopes, dreams, fears and desires that already exist in the hearts of millions of people, and focus those already existing desires onto a particular product."

**Переклад для маркетологів**: Ви не можете переконати когось купити, якщо вони не знають про проблему. Зустрічайте їх там, де вони є.

---

## Template Metadata

**Template ID**: `template-2-hunts-ladder-cjm`
**Версія**: 2.0 (оптимізована українською)
**Створено**: 2025-02-11
**Оновлено**: 2025-11-03
**Оптимізація**: Скорочено з ~2050 до ~1200 рядків (41% reduction)
**Agent Roles**: hunts-ladder-navigator, customer-journey-cartographer, neuromarketing-psychologist
**Dependencies**: Template 0 (completed), Template 1 (parallel)
**Feeds Into**: Template 3 (Content Plan, Phase 2)

**Framework Attribution**: Eugene Schwartz, "Breakthrough Advertising" (1966)
**Modern Adaptations**: Russell Brunson (DotCom Secrets), Ryan Deiss (Customer Value Journey), Frank Kern (Behavioral Segmentation)

---

## Наступні кроки

1. ✅ Review Template 2 для accuracy
2. ✅ Wait для Template 1 (Product Hypotheses) completion
3. ✅ Використати Hunt's Ladder для audit існуючого контенту
4. ✅ Implement GA4 tracking (Розділ 6, Tool 1)
5. ✅ Rebalance content portfolio (пріоритет Stage 1-2)
6. 🔄 Координація з Template 3 (Phase 2, Content Plan)

---

**END OF TEMPLATE**
