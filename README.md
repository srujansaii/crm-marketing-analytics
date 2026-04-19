# 📊 CRM & Marketing Analytics Integration

![Status](https://img.shields.io/badge/Status-In_Progress-4c8ec9?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power_BI-Dashboards-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Google Analytics](https://img.shields.io/badge/Google-Analytics-E37400?style=for-the-badge&logo=googleanalytics&logoColor=white)
![ETL](https://img.shields.io/badge/ETL-Automated-4c8ec9?style=for-the-badge)

> Automated data pipeline integrating **CRM**, **marketing**, and **analytics** systems into centralized reporting datasets. Built at Indiana University — supporting real-time and historical monitoring for **15,000+ stakeholders**.

---

## 🎯 Problem Statement

Indiana University's marketing and CRM data lived in 3 disconnected systems — making unified reporting impossible, slowing down decisions, and requiring hours of manual data prep before every leadership report.

**This pipeline eliminated that.**

---

## 🏗 System Architecture

```
┌──────────────┐   ┌──────────────┐   ┌──────────────────┐
│  CRM System  │   │  Marketing   │   │ Google Analytics │
│  (Salesforce │   │  Platform    │   │   (Web Events)   │
│  / HubSpot)  │   │  (Email/SMS) │   │                  │
└──────┬───────┘   └──────┬───────┘   └────────┬─────────┘
       │                  │                     │
       └──────────────────┴─────────────────────┘
                          │
                    ETL Pipeline
                    (Python + SQL)
                          │
                          ▼
              ┌───────────────────────┐
              │   Unified Data Layer  │
              │  • Cleaned records    │
              │  • Joined datasets    │
              │  • Validated fields   │
              └───────────┬───────────┘
                          │
              ┌───────────┴───────────┐
              │                       │
              ▼                       ▼
    [Power BI Dashboards]   [Google Analytics Reports]
    Real-time + Historical   Campaign Performance
```

---

## 📁 Project Structure

```
crm-marketing-analytics/
│
├── 📂 connectors/
│   ├── crm_connector.py          # CRM API connector
│   ├── marketing_connector.py    # Marketing platform connector
│   └── ga_connector.py           # Google Analytics connector
│
├── 📂 pipelines/
│   ├── unified_pipeline.py       # Main orchestration script
│   ├── incremental_load.py       # Delta/incremental loading
│   └── full_refresh.py           # Full reload pipeline
│
├── 📂 transformations/
│   ├── clean_crm.sql             # CRM data cleansing
│   ├── clean_marketing.sql       # Marketing data cleansing
│   ├── join_unified.sql          # Cross-system joins
│   └── aggregate_reporting.sql   # Reporting aggregations
│
├── 📂 models/
│   ├── semantic_model.pbix       # Power BI semantic model
│   └── ga_model.json             # GA custom model config
│
├── 📂 dashboards/
│   ├── executive_dashboard.md    # Dashboard documentation
│   └── screenshots/              # Dashboard screenshots
│
├── 📂 data_quality/
│   ├── validation_rules.yaml     # DQ rule definitions
│   └── dq_report.py              # Automated DQ reports
│
├── 📂 docs/
│   ├── data_dictionary.md
│   └── stakeholder_guide.md
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🛠 Tech Stack

| Component | Technology |
|---|---|
| CRM Source | Salesforce / HubSpot API |
| Marketing Source | REST API integration |
| Web Analytics | Google Analytics Data API |
| Transformation | Python, SQL |
| Visualization | Power BI, Google Analytics |
| Scheduling | Azure Data Pipelines / Cron |

---

## 📊 Key Features

- ✅ **Multi-source integration** — CRM + Marketing + Analytics in one pipeline
- ✅ **Incremental loading** — only processes new/changed records
- ✅ **Real-time dashboards** — Power BI with DirectQuery
- ✅ **Historical reporting** — full time-series data retention
- ✅ **15,000+ stakeholder scale** — tested at Indiana University
- ✅ **Automated data quality** — validation before every report refresh
- ✅ **Semantic models** — reusable across all report types

---

## 📈 Impact

| Metric | Before | After |
|---|---|---|
| Report Prep Time | Hours manual | Fully automated |
| Data Freshness | Daily/weekly | Real-time |
| Stakeholders Served | Team-level | 15,000+ university-wide |
| Systems Connected | 0 | 3 unified |

---

## 🚀 Getting Started

```bash
git clone https://github.com/saisrujanpendem/crm-marketing-analytics.git
cd crm-marketing-analytics

pip install -r requirements.txt

# Set up credentials
cp .env.example .env
# Add your CRM, Marketing, and GA API keys to .env

# Run the unified pipeline
python pipelines/unified_pipeline.py
```

---

## 👤 Author

**Saisrujan Pendem** — Data Engineer @ Indiana University
📧 saisrujan.pendem@email.com
🔗 [LinkedIn](https://linkedin.com/in/saisrujan-data)

---

> ⭐ Star this repo if you find it useful!
