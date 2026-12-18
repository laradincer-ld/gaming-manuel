# Gaming Manuel — Capstone Project

> 🇹🇷 Bu doküman Türkçe de mevcut: [README.tr.md](README.tr.md)

End-to-end analysis of data collected from gaming platforms (Steam, PlayStation, Xbox).

## Project architecture

| Layer | Tool | Purpose |
|--------|------|------|
| Data collection | Fivetran / Zapier | Automation & integration |
| Cleaning & analysis | Python (Pandas, SciPy, Scikit-learn) | EDA, hypothesis testing, ML |
| Data warehouse | BigQuery | Big-data queries |
| Transformation | dbt | Modelling & documentation |
| Version control | GitHub | Code management & collaboration |
| Reporting | Looker Studio & Power BI | Dashboards & visualisation |

## Folder structure

```
Gaming Manuel/
├── data/
│   ├── raw/          # Raw data (not committed to git)
│   └── processed/    # Cleaned data
├── notebooks/        # Jupyter notebooks (EDA, ML)
├── src/              # Python scripts
├── dbt/              # dbt models
├── dashboards/       # Dashboard exports
└── docs/             # Project documentation
```

## Dataset

Roughly 60 GB of gaming data collected from the Steam, PlayStation and Xbox platforms:
- Player activity and behaviour
- Game popularity and rankings
- Price changes and trends
- Historical data

## Setup

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```
