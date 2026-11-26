# CRM-Style Customer Case Tracker

A case tracker that logs customer requests from email, chat, phone and web form, assigns priorities and SLA timers, applies an escalation matrix and reports SLA performance and open cases past due.

**Skills demonstrated:** CRM-style case logging, prioritisation, SLA tracking, escalation, ownership from receipt to closure, Python, Excel-ready output.

> **About the data:** this project uses **simulated data** (fixed random seed), because real customer data cannot be shared. The numbers illustrate the method and are **not real company results**.

## Results (1,500 simulated cases over 90 days)

| Metric | Value |
|---|---|
| Total cases logged | 1500 |
| Closed | 1440 |
| Open or escalated | 60 |
| First-response SLA met (%) | 95.3 |
| Resolution SLA met, closed cases (%) | 92.0 |
| Average resolution time (hours) | 12.7 |
| Escalation rate (%) | 14.7 |
| Open cases already past SLA due time | 46 |

![SLA by priority](charts/sla_compliance_by_priority.png)
![Cases by channel and priority](charts/cases_by_channel_priority.png)
![Weekly volume](charts/weekly_volume.png)
![Open cases past due](charts/open_cases_past_due.png)
![Escalation rate by category](charts/escalation_rate_by_category.png)

## Outputs

The tracker is saved to `data/case_tracker_simulated.csv` and `.xlsx`, ready to open in Excel or load into Power BI.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook crm_style_customer_case_tracker.ipynb
```

Choose **Run All**. Charts are saved to `charts/` and the tracker to `data/`.

## Using real data

Replace the simulated data cell with a read of your CRM export (`pd.read_csv`). The analysis and charts run unchanged.
