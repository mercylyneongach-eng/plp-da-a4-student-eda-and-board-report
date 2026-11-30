# PLP Data Analysis Assignment 4
## Student EDA and Duka Electronics Board Report

This repository contains two data analysis engagements completed using Python, Pandas, NumPy and Matplotlib.

## 1. Student Performance EDA

The first engagement explores a generated dataset of 1,200 students across six counties.

### Key Findings

1. Study hours had a positive correlation of 0.704 with average scores.
2. Attendance rate had a positive correlation of 0.359 with average scores.
3. Private schools recorded a higher average score of 76.01 compared with 70.46 in public schools.
4. Approximately 8.25% of students were classified as At Risk.
5. Kisumu recorded the highest county average score of 73.07.

### Recommendations

- Encourage consistent study habits.
- Strengthen attendance monitoring.
- Provide targeted academic support to students at risk.
- Investigate differences in learning conditions across school types.

### Limitations

The dataset is simulated and does not represent actual student records. The analysis identifies associations rather than proving causation. Factors such as teacher quality, household income and school facilities were not included.

## 2. Duka Electronics Sales Analysis

The second engagement analyses 1,000 generated sales orders from five branches between January and June 2026.

### Key Findings

- Total revenue was KES 71,792,500.
- Laptops generated the highest revenue at KES 41,535,000.
- Nairobi was the highest-revenue branch at KES 26,106,100.
- April recorded the highest monthly revenue at KES 13,518,300.
- In-store sales generated KES 40,969,200.

## 3. Duka Electronics Board Report

The board report presents five charts covering product revenue, branch performance, monthly revenue, sales channels and weekday versus weekend performance.

![Duka Electronics Board Report](reports/duka_board_report.png)

## 4. Board Summary

Duka Electronics generated KES 71,792,500 from 1,000 orders between January and June 2026. Laptops were the strongest product, contributing KES 41,535,000, while tablets generated KES 19,348,000. Together, these two products accounted for approximately 84.8% of total revenue, showing a strong concentration in higher-value electronics. Nairobi led branch performance with KES 26,106,100. In-store sales remained the leading channel, generating KES 40,969,200, compared with KES 22,786,100 online and KES 8,037,200 through phone orders. April was the strongest month at KES 13,518,300, while June recorded the lowest revenue at KES 10,903,400. Management should maintain availability of laptops and tablets, strengthen online sales, and investigate the decline after April. Branch-level performance should guide inventory allocation and sales planning. These findings are based on simulated sales data and should be validated against actual business records before major decisions are made.

## 5. Repository Structure

- `generate_data.py` – generates both datasets.
- `student_eda.ipynb` – student performance exploratory data analysis.
- `duka_sales_analysis.ipynb` – Duka Electronics sales analysis.
- `board_report.ipynb` – board report charts and design comparison.
- `figures/` – exported analysis and comparison charts.
- `reports/` – final board report.
- `dashboard.md` – dashboard link and screenshots.
- `requirements.txt` – Python dependencies.

## 6. How to Run

Install dependencies:

```bash
pip install -r requirements.txt
```

Generate the datasets:

```bash
python generate_data.py
```

Open the notebooks in Jupyter Notebook or Google Colab and run each notebook from top to bottom.

## 7. Data Note

Both datasets are synthetically generated for educational analysis and do not represent actual student or business records.
