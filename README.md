# 🤖 Auto Data Report Generator

> **Project 1 of the ML + MLOps Automation Series**  
> Automatically clean any CSV, run full EDA, generate a PDF report, and email it — all in one click.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/auto-data-report/blob/main/notebooks/Auto_Data_Report_Generator.ipynb)
![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Automation](https://img.shields.io/badge/Automation-pandas%20%7C%20fpdf2%20%7C%20smtplib-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 🎯 What it does

Upload any CSV dataset → get a full, professional PDF report in your inbox automatically.

| Step | What happens |
|------|-------------|
| 📥 Load | Reads any CSV (built-in Titanic sample or your own file) |
| 🧹 Clean | Auto-removes duplicates, fills missing values, standardises column names |
| 📊 EDA | Generates 5 charts: distributions, correlations, missing values, outliers, categoricals |
| 📄 Report | Builds a multi-page PDF with stats, cleaning log, and all charts |
| 📬 Email | Sends the PDF to your inbox via Gmail automation |

---

## 📸 Sample Output

```
EDA_Report_20240115_1430.pdf
├── Cover page with dataset summary
├── Automated cleaning log
├── Numeric feature statistics table
├── Chart: Missing values (before cleaning)
├── Chart: Feature distributions with KDE
├── Chart: Correlation heatmap
├── Chart: Categorical value counts
├── Chart: Outlier box plots
└── Column-by-column summary
```

---

## 🚀 Quick start (Google Colab — no setup needed)

1. Click the **Open in Colab** badge above
2. Run all cells top to bottom (`Runtime → Run all`)
3. In Cell 7, add your Gmail and [App Password](https://myaccount.google.com/apppasswords)
4. Check your inbox for the report PDF!

---

## 💻 Local setup

```bash
git clone https://github.com/YOUR_USERNAME/auto-data-report.git
cd auto-data-report
pip install -r requirements.txt
jupyter notebook notebooks/Auto_Data_Report_Generator.ipynb
```

---

## 📦 Requirements

```
pandas>=2.0
numpy>=1.24
matplotlib>=3.7
seaborn>=0.12
fpdf2>=2.7
scikit-learn>=1.3
```

---

## 🗂️ Project structure

```
auto-data-report/
├── notebooks/
│   └── Auto_Data_Report_Generator.ipynb   ← main notebook
├── sample_data/
│   └── titanic.csv                         ← sample dataset
├── output/                                 ← generated PDFs go here
├── charts/                                 ← generated chart PNGs
├── requirements.txt
└── README.md
```

---

## 🔧 Customisation

| Want to... | How |
|-----------|-----|
| Use your own CSV | Uncomment OPTION B in Cell 3 |
| Add more chart types | Extend Cell 5 with any matplotlib/seaborn chart |
| Schedule it to run daily | Wrap in a cron job or GitHub Actions workflow |
| Use Outlook instead of Gmail | Change SMTP server to `smtp.office365.com`, port `587` |

---

## 🛠️ Skills demonstrated

- **Python automation** — file I/O, os, pathlib
- **Data engineering** — pandas cleaning pipeline
- **Data visualisation** — matplotlib, seaborn
- **PDF generation** — fpdf2 with custom layouts
- **Email automation** — smtplib, MIME attachments
- **MLOps mindset** — reproducible, config-driven, environment-aware

---

## 📚 Part of the ML + MLOps Automation Series

| # | Project | Skills | Status |
|---|---------|--------|--------|
| 1 | **Auto Data Report Generator** ← you are here | Python, pandas, EDA, email | ✅ |
| 2 | News Sentiment Dashboard | Web scraping, NLP, HTML reports | 🔜 |
| 3 | ML Pipeline with Auto-Retraining | MLflow, GitHub Actions, CI/CD | 🔜 |
| 4 | Model Monitoring Bot | FastAPI, Evidently AI, Slack bot | 🔜 |
| 5 | End-to-End MLOps Pipeline | Prefect, Docker, full stack | 🔜 |

---

## 👤 Author

**Fiona Samuel**  
ML + MLOps Engineer  
[LinkedIn](https://linkedin.com/in/YOUR_PROFILE) · [GitHub](https://github.com/YOUR_USERNAME)

---

*Built as part of a self-directed ML + MLOps automation learning series.*
