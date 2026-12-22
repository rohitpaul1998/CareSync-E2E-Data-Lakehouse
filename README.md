# CareSync: E2E Azure Data Lakehouse

*Notes from 22 Dec 2026*

---

## Use Case 1: CareSync

- **CareSync** is a group of hospitals.
- Each hospital stores patient, doctor and hospital data in its own internal system.
- They also get daily lab results and insurance details from outside partners.
- Combining data from all these sources today is manual and error-prone.

---

## Problems

1. **Data is scattered.** Patient records, lab results and insurance data live in different places and don't line up automatically.
2. **New sources are hard to add.** New hospitals, doctors or partners' files keep getting added, but there's no easy way to bring in a new data source.
3. **Reports are outdated.** Nobody notices until the reports are already wrong.

---

## Solution Framework

1. **Metadata-driven ingestion:** we are going to build a metadata-driven ADF framework to ingest data from Postgres and CSV sources using control tables (daily full and incremental loads too).
2. **Layered cleaning:** the data we load will be cleaned and organised step by step (raw → cleaned → verified → business-ready, in 3 layers) using ADF and Databricks.
3. **Tracking and alerts:** every load is tracked automatically, and a status email is sent out, so if there's any problem in a data load, we are notified immediately.

---

## Architecture

| # | Layer | Components | Notes |
|---|---|---|---|
| 1 | **Data Sources** | Postgres<br>Blob Storage (Azure Storage account) | |
| 2 | **Data Ingestion** | Azure Data Factory (ADF) | |
| 3 | **Data Transformation** | Notebooks in Databricks<br>PySpark code<br>Delta Lake tables | Built on the **Medallion architecture**: Bronze, Silver and Gold tables |
| 4 | **Orchestration** | ADF pipelines | Driven by a **metadata and auditing system in Azure SQL DB** |
| 5 | **Governance** | Unity Catalog<br>Emails with Logic Apps | Logic Apps sends automated summary emails |
| 6 | **Code Management & CI/CD** | GitHub | Integrated with both ADF and Databricks |
| 7 | **Consumption** | Databricks Dashboard<br>Databricks Genie Agents<br>Databricks Genie One | Dashboard: reports on the Gold tables<br>Genie Agents: query the tables using natural language<br>Genie One: serves business users in natural language, in a single UI |

<img width="1568" height="686" alt="image" src="https://github.com/user-attachments/assets/9b5ffdbb-60c6-422e-b93a-20296cc77b01" />

