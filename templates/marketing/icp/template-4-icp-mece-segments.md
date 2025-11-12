# Template 4: MECE ICP Сегментація

## Огляд методології

**MECE** (Mutually Exclusive, Collectively Exhaustive) — методологія McKinsey:
- **Взаємовиключність**: жоден клієнт не належить до двох сегментів одночасно
- **Вичерпність**: всі можливі клієнти покриті хоча б одним сегментом

## Структура сегментації

### Рівень 1: Innovation Adoption Curve (Поведінковий)
- SEG-001: Інноватори-піонери (2.5%)
- SEG-002: Ранні послідовники-візіонери (13.5%)
- SEG-003: Рання більшість-прагматики (34%)
- SEG-004: Пізня більшість-скептики (34%)
- SEG-005: Відстаючі-традиціоналісти (16%)

### Рівень 2: Business Lifecycle (Структурний)
- SEG-006: Стартап-фаундери (0-2 роки, 8%)
- SEG-007: Scale-up лідери (2-5 років, 5%)
- SEG-008: Enterprise стабілізатори (5+ років, 3%)

### Рівень 3: Lifestyle & Role (Соціальний)
- SEG-009: Фріланс-кочівники (6%)
- SEG-010: Кар'єристи-корпорати (10%)
- SEG-011: Креативники-соло (4.5%)
- SEG-012: Студенти-майбутнє (7%)

## Decision Tree для класифікації

```
Новий клієнт
│
├─ КОМПАНІЯ → Вік бізнесу?
│  ├─ 0-2 роки → SEG-006
│  ├─ 2-5 років → SEG-007
│  └─ 5+ років → SEG-008
│
└─ ІНДИВІДУАЛ → Модель зайнятості?
   ├─ Фріланс → SEG-009
   ├─ Корпорат → SEG-010
   ├─ Соло-творчість → SEG-011
   ├─ Студент → SEG-012
   │
   └─ Додатково: Innovation Adoption?
      ├─ Першим купує нові продукти → SEG-001
      ├─ Слідує за трендами рано → SEG-002
      ├─ Чекає доказів → SEG-003
      ├─ Чекає масового прийняття → SEG-004
      └─ Опирається змінам → SEG-005
```

## Приклади класифікації

**[ПРИКЛАД 1] Марія, 29 років, Product Manager у Київстар**
```
Тип: Індивідуал → Корпорат → SEG-010
Поведінка: Першою тестує нові app → SEG-002 (secondary)
Маркетинг: LinkedIn + статті про кар'єрне зростання
```

**[ПРИКЛАД 2] Стартап "QuickBooks UA", 1.5 роки, 8 людей**
```
Тип: Компанія → 0-2 роки → SEG-006
Маркетинг: Startup кейси + founders events + швидкий onboarding
```

## Матриця пріоритизації

### Scoring Model (100 балів)
- LTV Potential (0-30)
- CAC Efficiency (0-25)
- Market Size (0-20)
- Conversion Rate (0-15)
- Strategic Fit (0-10)

### Tier Classification

**Tier 1 (80+ балів): PRIMARY TARGETS** 🎯
- SEG-002: Ранні послідовники (88 балів)
- SEG-006: Стартапи (81 балів)
- SEG-003: Рання більшість (80 балів)
- Стратегія: 60% маркетинг бюджету

**Tier 2 (60-79 балів): SECONDARY**
- SEG-009, 007, 001, 010
- Стратегія: 30% бюджету

**Tier 3 (50-59 балів): OPPORTUNISTIC**
- SEG-011, 008, 004
- Стратегія: 10% бюджету, inbound only

**Tier 4 (<50 балів): AVOID/FUTURE**
- SEG-012, 005
- Стратегія: 0% активного бюджету

## Оцінка розміру сегментів

### Підхід 1: Top-Down
```
Segment Size = TAM × Rogers Curve % × Market Filters
```

### Підхід 2: Bottom-Up
```
Segment Size = (Current % / Total) × Growth Multiplier
```

### Підхід 3: Benchmark
```
Segment Size = Competitor % × Market Share Adjustment × Local Correction
```

## TAM/SAM/SOM

**TAM** (Total Addressable Market): весь ринок при 100% частці
**SAM** (Serviceable): частина TAM, яку реально обслужити
**SOM** (Obtainable): реалістична частка ринку (1-3 роки)

### Розрахунок SOM (Приклад)
```
TAM: 2M клієнтів × $120 ARPC = $240M
SAM: $240M × 0.6 (фільтри) = $144M
SOM Year 3: $144M × 5% = $7.2M
```

## Go-to-Market стратегія

### Phase 1 (Місяці 1-6): Tier 1 Only

**SEG-002 (Візіонери)**
- Канали: LinkedIn (40%), ProductHunt (30%), TechCrunch (20%)
- Меседж: "Join Ukraine's Product Innovation Movement"
- Оффер: 50% lifetime discount, Founding Member badge
- KPI: 500 signups, 100 платників

**SEG-006 (Стартапи)**
- Канали: Accelerators (40%), YC alumni (30%), VC referrals (10%)
- Меседж: "0 to PMF in 90 Days"
- Оффер: Free до Series A, pay-when-you-raise
- KPI: 50 стартапів, 80% retention

**SEG-003 (Прагматики)**
- Канали: Google Ads (50%), Comparison content (30%), Webinars (15%)
- Меседж: "500+ Teams Switched from Jira"
- Оффер: 14-day trial, money-back, free migration
- KPI: 2000 trials, 15% conversion

### Phase 2 (Місяці 7-12): + Tier 2
### Phase 3 (Рік 2): + Tier 3

## Інтеграція з Template 0

Створити **12 CA Portraits** — по одному для кожного сегменту:

| Segment | CA Name | Key Customizations |
|---------|---------|-------------------|
| SEG-001 | Інноватор Ігор | 25-28 років, tech background, ризиковий |
| SEG-002 | Візіонер Вікторія | 29-35 років, лідер, strategic thinker |
| SEG-003 | Прагматик Петро | 32-45 років, process-oriented, чекає доказів |
| SEG-006 | Фаундер Федір | 26-35 років, гіперактивний, багато ідей |
| SEG-009 | Кочівник Катерина | 27-38 років, digital nomad, свобода > стабільність |

## Відстеження еволюції

### Типові міграції
```
Innovation: SEG-005 → SEG-004 → SEG-003 → SEG-002 → SEG-001
Business: SEG-006 → SEG-007 → SEG-008
Career: SEG-012 → SEG-009 → SEG-010 → SEG-006
```

### Segment Health Metrics
- Growth Rate (>5% MoM = healthy)
- Churn Rate (<5% = healthy)
- Engagement Score (>0.6 = healthy)

## Quality Checklist

**Pre-Launch Validation:**
- [ ] Всі 15 CSV полів заповнені
- [ ] MECE compliance: zero overlap test passed
- [ ] LTV:CAC >3:1 для Tier 1
- [ ] Distinct messaging для топ-3 сегментів
- [ ] Template 0 CA portraits створені

**Monthly Review:**
- [ ] Segment sizes стабільні (варіація <10%)
- [ ] Conversion rates відстежуються
- [ ] Migration matrix оновлена

**Quarterly Audit:**
- [ ] MECE re-validation (200 customers)
- [ ] Tier reassignment за новими scores
- [ ] Competitive benchmark

**Annual Refresh:**
- [ ] Full resegmentation (50+ interviews)
- [ ] Decision Tree rebuild
- [ ] Template 0 updates

## Критичні помилки (уникати)

❌ Overlapping segments (orthogonal dimensions!)
❌ >15 micro-segments (<1% кожен)
❌ Sum ≠ 100% (missing coverage)
❌ No migration tracking
❌ No real data validation

---

**Version**: 2.0 (Optimized)
**Last Updated**: 2025-11-03
