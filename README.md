# Automated Data Pipeline & Business Alert System

An end-to-end data automation project built during my data analytics internship. Combines **Apache Airflow** for database change monitoring with **n8n** for real-time business alerts — reducing manual monitoring effort and enabling instant response to sales anomalies.

---

## Project Overview

Two automated alert systems running in parallel:

| System | Tool | Trigger | Alert Channel |
|---|---|---|---|
| Customer Purchase Anomaly Alerts | n8n | Customer spends below usual threshold | Telegram |
| Database Change Monitoring | Apache Airflow | Any data change detected in PostgreSQL | Email |

---

## System 1 — Customer Purchase Anomaly Alert (n8n + Telegram)

### What it does
Monitors customer purchase behaviour in real time. When a customer's purchase amount drops below their established threshold, an automated Telegram alert fires instantly with full context for the sales team to act on.

### Alert includes
- Customer name & ID
- Assigned salesman
- Product purchased
- Quantity ordered
- Purchase amount vs expected threshold

### Why it matters
Instead of a sales manager manually reviewing reports at end of day, the team gets notified the moment an anomaly happens — allowing immediate follow-up with the customer or salesman.

### Workflow
```
Purchase recorded in database
        ↓
n8n checks amount against customer threshold
        ↓
Amount below threshold? → YES
        ↓
Telegram alert fired with customer, salesman,
product & quantity details
```

### Screenshot
![n8n Workflow](screenshots/n8n.png)
![Telegram Alert](screenshots/telegram-alert.png)


---

## System 2 — PostgreSQL Change Monitoring (Apache Airflow + Email)

### What it does
An Apache Airflow DAG continuously monitors the PostgreSQL database for any data modifications — inserts, updates, or deletions. When a change is detected, an automated email alert is triggered so the data team is immediately aware of any changes to the live data.

### Why it matters
In a live business environment, unauthorised or unexpected changes to sales data can go unnoticed for days. This pipeline ensures full visibility and auditability of data changes in real time.

### Workflow
```
Airflow DAG runs on schedule
        ↓
Queries PostgreSQL for recent changes
        ↓
Change detected? → YES
        ↓
Email alert sent with change details
```

### Screenshot
![Airflow DAG](screenshots/airflow.png)
![Email Alert](screenshots/email_dag.png)
![Email Alert](screenshots/email_dag2.png)

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Apache Airflow | DAG scheduling, PostgreSQL monitoring |
| n8n | Workflow automation, Telegram integration |
| PostgreSQL | Primary database |
| Python | Pipeline logic and scripts |
| Telegram API | Real-time business alerts |
| SMTP / Email | Database change notifications |

---


## Key Learnings

- Designing event-driven alert systems for real business use cases
- Working with Apache Airflow DAGs for scheduled monitoring tasks
- Integrating n8n with Telegram API for instant operational alerts
- PostgreSQL change detection and audit trail logic
- Building automation that reduces manual monitoring overhead in a live internship environment

---

## Note on Data Privacy

This project was built using live business data during an internship. All actual customer data, sales figures, and database credentials have been removed. Screenshots have been used where workflow logic is shown to protect confidential business information.

---

*Built during Data Analytics Internship · 2026*

