# 📊 Customer Churn & Retention Analysis

A complete, end-to-end analytics project investigating why customers leave a subscription-based business, which segments are most at risk, and what actions can reduce churn and protect recurring revenue.

This project reflects the real-world workflow of a Data/Business Analyst working on a Product, Growth, or Retention team: cleaning raw customer data, engineering churn indicators, segmenting risk, and translating findings into a presentable, decision-ready deliverable set.

---

## 🎯 Objective

Answer four core business questions for a subscription company (SaaS, telecom, or online platform):

1. **Why are customers leaving the platform?**
2. **Which customer segments are most likely to churn?**
3. **How long do customers typically stay active before churning?**
4. **What actions can improve customer retention?**

---

## 🗂️ Dataset

- **Type:** Customer / subscription dataset (Telco-style structure)
- **Size:** 7,032 customers (after cleaning)
- **Key fields:**
  - `Churn` — whether the customer has left (Yes/No)
  - `Contract` — subscription commitment type (Month-to-month, One year, Two year)
  - `tenure` — number of months the customer has been active
  - `MonthlyCharges` — recurring monthly revenue per customer
  - Additional demographic and service fields (payment method, internet service, etc.)

> **Note:** No signup date was available in this dataset, so `tenure` is used as a proxy for cohort/lifecycle analysis instead of a calendar-based cohort.

---

## 🧹 Data Cleaning

Before analysis, the dataset was cleaned and validated:

- Checked structure, column names, and data types (`df.info()`, `df.dtypes`)
- Identified and handled missing values (notably `TotalCharges`, stored as text with hidden blanks)
- Checked and removed duplicate records
- Standardized text fields (trimmed whitespace, normalized casing)
- Converted the target field `Churn` (Yes/No) into a binary indicator `is_churned` (1/0)

---

## 🔑 Key Indicators Engineered

| Indicator | Description |
|---|---|
| `is_churned` | Binary churn flag (1 = churned, 0 = active) |
| `Churn Rate` | % of customers churned, overall or by segment |
| `tenure_group` | Tenure bucketed into 5 ranges (0-6, 7-12, 13-24, 25-48, 48+ months) |
| `Revenue Lost` | Sum of `MonthlyCharges` for churned customers |
| `% MRR Lost` | Share of total monthly recurring revenue attributable to churned customers |

---

## 📈 Key Insights

### 1. Contract type is the strongest churn driver
| Contract Type | Customers | Churn Rate |
|---|---|---|
| Month-to-month | 3,875 | **42.71%** |
| One year | 1,472 | 11.28% |
| Two year | 1,685 | 2.85% |

Month-to-month customers churn **nearly 4x more** than one-year subscribers and **~15x more** than two-year subscribers.

### 2. Churn risk is front-loaded in the customer lifecycle
| Tenure Group | Customers | Churn Rate |
|---|---|---|
| 0–6 months | 1,470 | **53.33%** |
| 7–12 months | 705 | 35.89% |
| 13–24 months | 1,024 | 28.71% |
| 25–48 months | 1,594 | 20.39% |
| 48+ months | 2,239 | 9.51% |

Risk declines steadily and continuously with tenure — no secondary risk spike at any later stage.

### 3. Contract type dominates tenure as the true churn driver
Cross-tabulating `Contract` × `tenure_group` reveals that a **4+ year month-to-month customer (26.02% churn) still churns more than a brand-new two-year customer (0.00% churn)**. The apparent "protective effect" of tenure is largely a byproduct of contract mix — long-tenured customers are disproportionately on two-year plans.

**➡ Contractual commitment, not time on the platform, is the true retention lever.**

### 4. Revenue impact is disproportionate to customer-count churn
- Total MRR: **$456,116.60**
- MRR lost to churn: **$139,130.85 (30.50%)**

The revenue churn rate (30.50%) exceeds the customer churn rate (26.58%), indicating that departing customers hold higher-than-average monthly charges. Retention should be tracked as a **revenue-protection priority**, not only a satisfaction metric.

---

## 💡 Recommendations

1. **Convert month-to-month customers to longer contracts** — the single highest-leverage action; offer incentives for annual/two-year upgrades, targeted at the first 90 days.
2. **Strengthen early-lifecycle onboarding** — guided setup and 30/60/90-day check-ins to address the 53.33% churn concentration in months 0–6.
3. **Build an early-warning risk score** — combine contract type and tenure to flag high-risk accounts before cancellation.
4. **Prioritize the highest-risk segment** — month-to-month customers with 0–12 months tenure (1,994 customers, 51.35% churn rate).
5. **Track retention against revenue, not just customer count** — adopt Net Revenue Retention (NRR) as a core KPI alongside logo churn rate.

---


## 🛠️ Tools & Methods

- **Python (pandas, matplotlib)** — data cleaning, indicator engineering, segmentation, and visualization
- **Jupyter Notebook** — reproducible, documented analysis workflow
- **Tableau Public** — interactive dashboard for exploration and stakeholder presentation
- **Word / PDF / PowerPoint** — polished, presentation-ready reporting formats

---

## 👤 Author

**Séraph Cephas ADZIMAH**
IT Student (B2), Collège de Paris Supérieur Togo — Lomé, Togo

---



*This project was built as a practical exercise in retention analytics — the type of analysis performed by Data Analysts on Product, Growth, and Retention teams at subscription-based businesses.*