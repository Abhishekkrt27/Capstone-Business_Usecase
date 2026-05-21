# Alfido Tech — Growth Intelligence Platform

## Overview

A combined analytics solution that merges **Internship Operations** and **Service Demand Forecasting** into a single actionable dashboard for Alfido Tech's leadership team.

---

## Datasets

| File | Records | Period | Description |
|------|---------|--------|-------------|
| `internship_data.csv` | 2,500 | Jan 2022 – Dec 2024 | Applications, acceptance, placement, salary |
| `service_demand.csv` | 252 | Jan 2022 – Dec 2024 | Monthly enrollments, revenue, NPS per service |

---

## Project Structure

```
alfido_growth_intelligence/
├── internship_data.csv        # Internship applications dataset
├── service_demand.csv         # Service enrollment & revenue dataset
├── AlfidoTech_Analysis.ipynb  # Full analysis notebook (7 sections)
├── AlfidoTech_Presentation.pptx  # Executive slide deck (12 slides)
└── README.md                  # This file
```

---

## Quick Start

```bash
# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# Launch notebook
jupyter notebook AlfidoTech_Analysis.ipynb
```

---

## Notebook Sections

| # | Section | Key Output |
|---|---------|------------|
| 1 | Data Loading & Overview | Shape, dtypes, nulls |
| 2 | Cleaning & Feature Engineering | Engagement score, temporal features |
| 3 | Internship Analytics | Trend, domain mix, funnel |
| 4 | Service Demand + Forecast | 12-month linear regression forecast |
| 5 | Seasonality Heatmap | Q1/Q4 peaks identified |
| 6 | Source & Geographic Analysis | LinkedIn #1 source, MH/DL hotspots |
| 7 | Key Findings & Recommendations | 6 prioritised action items |

---

## Key Findings

| Metric | Value |
|--------|-------|
| Total Applications (2022–24) | 2,500 |
| Acceptance Rate | 37.5% |
| Placement Rate | 30.0% |
| Avg Placed Salary | ₹6.43 LPA |
| Platform Revenue (2022–24) | ₹34.7 Crore |
| YoY App Growth 2024 | +6.7% |
| Top Domain | Data Science |
| Top Acquisition Channel | LinkedIn (30%) |

---

## 6 Strategic Recommendations

1. **Expand ML/DS capacity** — highest salary outcomes (₹8.5 LPA avg); add 2 more cohorts/year
2. **Double LinkedIn ad spend** in Q1 & Q3 — 30% of all applicants come from this channel
3. **Deploy skill-assessment screening** — reduce 63% funnel drop at screening stage
4. **Pre-sell Q1/Q4 batch seats 6 weeks early** — seasonal demand peaks in these quarters
5. **Open regional ops hubs** in Maharashtra & Delhi — 38% of all applications originate here
6. **Hire 3 more instructors for Data Analytics** — enrollment growing at 15%/year

---

## Tech Stack

- **Python 3.10+** — pandas, numpy, matplotlib, seaborn, scikit-learn
- **Forecasting** — Linear Regression (scikit-learn) with ±8% confidence bands
- **Presentation** — PptxGenJS (native editable charts)

---

*Prepared by Alfido Tech Analytics Division — May 2026*
