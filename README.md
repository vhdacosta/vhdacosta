<h1 align="center">Hi, I'm Victor Hugo 👋</h1>

<h3 align="center">Operations Analyst · Python, APIs & Data Automation</h3>

<p align="center">
  I build automation and data solutions for financial operations.
  Currently deepening my skills in backend development, data engineering,
  and cloud deployment.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/vhdacosta/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:victor.cfernandes91@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

## 👨🏽‍💻 About me

- 💼 Operations Analyst in financial services, working with fund reconciliation, automation, and data validation
- 🎓 Industrial Engineering degree (UFSCar)
- 🐍 Hands-on experience with Python, SQL, APIs, and operational workflows
- 🚀 Developing my skills in backend engineering and data engineering
- 📍 Based in São Paulo, Brazil · He/Him

I enjoy understanding how a process works, identifying what needs to improve,
and building practical solutions. My background connects business rules,
operational reliability, and technology.

## 📦 Projects

### Payments Ledger API — In progress

A double-entry ledger API that simulates a mini payment processor. It records
payments, refunds, fees, and settlements using immutable ledger entries.

Stack: Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic, pytest, Docker Compose,
and GitHub Actions.

Engineering goals:
- Double-entry ledger with append-only entries and balances computed from them
- ACID transactions, row locking, and concurrency tests
- Idempotent writes using an `Idempotency-Key`
- Authentication and role-based access control (admin, analyst, read-only)
- Documented domain rules, state machine, and design decisions

[View repository](https://github.com/vhdacosta/payments-ledger-api) ·
[Domain documentation](https://github.com/vhdacosta/payments-ledger-api/blob/main/src/payments_ledger_api/docs/domain.md)

### Reconciliation Client — Planned

A Python client that will consume the ledger API's daily export and compare it
against an independent external dataset, reporting discrepancies.

Engineering goals:
- Authenticated API consumption and pagination
- Timeouts and controlled retries
- Data validation and discrepancy reporting
- Reprocessing without duplicate effects
- Structured logs and execution summaries

### Academic Performance Analysis

Undergraduate thesis applying statistical analysis, clustering, logistic
regression, and Random Forest to investigate academic performance in an
Industrial Engineering program.

[View repository](https://github.com/vhdacosta/analise_desempenho_curso)

Project status will be updated as implementation progresses.
Planned features are not presented as completed work.

## ⚙️ Professional experience

My work has included:

- Reconciling financial positions of investment funds against internal and external records, with Python automation
- Building end-to-end automation workflows with Python and SQLite
- Integrating APIs, including authentication and PDF parsing, and processing operational data
- Automating registration, document generation, status tracking, and alerts
- Identifying and resolving discrepancies in fund transactions
- Contributing to VBA-to-Python migrations with AI-assisted development
- Supporting operational reporting with Power BI

I was recognized as an Outstanding Intern for automations that improved
efficiency beyond my immediate team.

Professional work is described at a high level.
Company code, credentials, and internal datasets are not shared here.

## 🛠️ Technologies I work with

| Area | Technologies |
|---|---|
| Languages | Python, SQL, VBA |
| Data processing | Pandas |
| Data storage | SQLite, PostgreSQL |
| Reporting | Power BI, Streamlit |
| Version control | Git, GitHub |
| Development support | GitHub Copilot, AI-assisted workflows |

## 🌱 Current learning focus

- Backend: FastAPI, authentication, authorization, and API design
- Databases: SQL, relational modeling, transactions, and query performance
- Engineering practices: testing, Docker, CI, and observability
- Cloud: AWS fundamentals and data engineering services
- Next steps: dbt, PySpark, and applied AI with tool use and evaluation

My portfolio uses synthetic data and progressively documents
implementation choices, failure scenarios, and trade-offs.

## 📬 Let's connect

- LinkedIn: [vhdacosta](https://www.linkedin.com/in/vhdacosta/)
- Email: [victor.cfernandes91@gmail.com](mailto:victor.cfernandes91@gmail.com)
