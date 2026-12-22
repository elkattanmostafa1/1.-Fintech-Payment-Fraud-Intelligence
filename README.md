# 💳 Fintech Payment & Fraud Intelligence System (End-to-End)

An end-to-end **Data Engineering, Machine Learning, GenAI Agent, and Business Intelligence** solution designed to monitor payment gateway performance, detect operational anomalies, and score fraudulent transactions in real time across the Egyptian Fintech ecosystem.

---

## 🏗️ System Architecture

```text
[Synthetic Fintech Data Generator (Python)]
                  │
                  ▼
[Cloud PostgreSQL Data Warehouse (Supabase - Star Schema)]
       │                                      │
       ▼                                      ▼
[Gradient Boosting ML Model]        [GenAI Risk & Text-to-SQL Agent]
(Writes fraud_risk_score to DB)     (Detects Outages & Answers Queries)
       │                                      │
       └──────────────────┬───────────────────┘
                          ▼
         [Power BI Executive Dashboard (3 Pages)]
```

---

## 📊 Key Metrics & Business Insights

* **Total Payment Volume (TPV):** `15.38M EGP` across `15,000+` transactions.
* **Net Platform Revenue:** `199.01K EGP` (`1.29%` Net Take Rate).
* **Overall Authorization Rate:** `88.92%` across InstaPay, Vodafone Cash, Meeza, Cards, and BNPL.
* **Automated Root-Cause Outage Detection:** The GenAI Risk Agent continuously audits channel performance and successfully detected a **+32.86% spike in Vodafone Cash decline rates** (jumping from `9.14%` historical average to `42.00%` in the last 48 hours), triggering a P1 incident alert.
* **Fraud Pattern Discovery:** Unverified accounts (`KYC = False`) and late-night velocity hours (`01:00 AM – 05:00 AM`) accounted for the highest concentration of the **679 fraud cases** (`852.20K EGP` total fraud volume).

---

## 🛠️ Tech Stack

* **Cloud Data Warehouse & SQL:** PostgreSQL (Supabase), Star Schema (`fact_transactions`, `dim_customers`, `dim_merchants`, `dim_payment_methods`), Analytical SQL Views.
* **Machine Learning:** Python, Pandas, NumPy, Scikit-Learn (`GradientBoostingClassifier` – `0.75 ROC-AUC`), Reverse-ETL scoring pipeline.
* **Generative AI Agent:** Google Gemini API (`google-genai`) for Automated Anomaly Root-Cause Analysis & Natural Language **Text-to-SQL** querying.
* **Business Intelligence:** Power BI Desktop, Custom DAX Measures, Custom UI/UX Dashboard Design.

---

## 📸 Dashboard, Data Model & AI Agent Previews

### 1. Cloud Star Schema Data Model (PostgreSQL)
![Data Model](screenshots/MODEL.jpg)

### 2. Executive Overview
![Executive Overview](screenshots/page1_executive_overview.png.jpg)

### 3. Merchants & Channels Operations (Gateway Outage Detection)
![Merchants & Channels](screenshots/page2_merchants_channels.png.jpg)

### 4. Fraud & Risk Intelligence & Automated AI Alert
![Fraud & Risk Intelligence](screenshots/page3_fraud_risk.png.jpg)

### 5. GenAI Risk & Text-to-SQL Agent Output
![AI Agent Output](screenshots/ai_agent_output.png.jpg)
ng)
  
  ---
  
  ## 🚀 How to Run the Project

1. **Database Setup:** Create a PostgreSQL instance (e.g., Supabase) and configure your connection URI.
2. **Data Pipeline & ML Scoring:** Open `Fintech_Pipeline_ML_Agent.ipynb` in Google Colab or Jupyter Notebook, add your DB credentials and Gemini API key, and run all cells to generate the Star Schema, train the fraud model, and execute the AI Agent.
3. **Power BI Dashboard:** Open `Fintech_Payment_Fraud_Intelligence.pbix` in Power BI Desktop and update the PostgreSQL data source credentials to refresh live metrics.
