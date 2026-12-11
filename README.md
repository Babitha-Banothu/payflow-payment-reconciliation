# PayFlow — Payment Reconciliation Platform

An end-to-end payment reconciliation platform built with FastAPI, PostgreSQL and React to streamline payment operations, settlement reconciliation, discrepancy investigation and financial auditability.

## Overview

PayFlow is a synthetic payment reconciliation platform designed to demonstrate how financial transaction records move through payment processing, settlement, bank reconciliation and exception management workflows.

It provides a centralized operations interface for monitoring payment activity, identifying reconciliation discrepancies, investigating exceptions and reviewing operational history.

The platform models the lifecycle of payment records across merchants, payment attempts, processor events, settlement batches and bank statement records.

## Key Features

### Payment Operations
- Payment transaction and payment attempt monitoring.
- Merchant and payment order records.
- Processor event tracking.
- Captured and refunded transaction workflows.

### Settlement and Reconciliation
- Settlement batch and settlement line management.
- Bank statement record generation.
- Automated comparison of expected settlements against bank records.
- Identification of unmatched and partially matched records.
- Reconciliation discrepancy tracking.

### Exception Management
- Exception identification and investigation.
- Exception resolution workflows.
- Operational state tracking.
- Audit history for analyst actions and state changes.

### Reporting and Analytics
- Transaction monitoring.
- Reconciliation metrics.
- Exception analytics.
- Operational reporting.

### Data Generation
- Synthetic payment datasets.
- Processor event generation.
- Settlement and bank statement records.
- Structured CSV and JSON data for development and testing.

## System Architecture

PayFlow follows a frontend–backend–database architecture.

```mermaid
flowchart TD
    USER[Payment Operations Analyst]
    UI[React Frontend]
    API[FastAPI REST API]

    subgraph Backend
        PAY[Payment Management]
        SET[Settlement Processing]
        REC[Reconciliation Engine]
        EXC[Exception Management]
        AUD[Audit History]
        REP[Reports and Analytics]
    end

    DB[(PostgreSQL)]

    subgraph Data Generation
        GEN[Payment Data Generator]
        BANK[Bank Statement Generator]
    end

    USER --> UI
    UI --> API
    API --> PAY
    API --> SET
    API --> REC
    API --> EXC
    API --> AUD
    API --> REP

    PAY --> DB
    SET --> DB
    REC --> DB
    EXC --> DB
    AUD --> DB
    REP --> DB

    GEN --> DB
    BANK --> DB
```

## Business Workflow

The reconciliation lifecycle is organized into the following stages:

1. Create merchant and payment order records.
2. Generate payment attempts and processor events.
3. Process captured and refunded transaction records.
4. Aggregate settlement records and calculate applicable fees.
5. Generate corresponding bank statement records.
6. Compare settlement records with bank statement records using reconciliation rules.
7. Identify unmatched or partially matched records.
8. Create exceptions for reconciliation discrepancies.
9. Investigate and resolve exceptions.
10. Record relevant operational actions in the audit history.

## Core Data Model

PayFlow uses the following core business entities:

| Entity | Responsibility |
|---|---|
| Merchant | Merchant information |
| PaymentOrder | Payment order records |
| PaymentAttempt | Individual payment attempts |
| ProcessorEvent | Payment processor events |
| SettlementBatch | Settlement batch records |
| SettlementLine | Individual settlement entries |
| BankStatementLine | Bank transaction records |
| ReconciliationMatch | Reconciliation results |
| Exception | Reconciliation discrepancies |
| Resolution | Exception resolution records |

See [DATA_DICTIONARY.md](DATA_DICTIONARY.md) for additional entity and field information.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, JavaScript, CSS |
| Backend | Python 3.11, FastAPI |
| Database | PostgreSQL 16 |
| Data Processing | Python, Pandas, CSV workflows |
| API Documentation | FastAPI, Swagger UI |
| Infrastructure | Docker, Docker Compose |

## Project Structure

```text
payflow-payment-reconciliation/
├── app/
│   ├── generator.py
│   ├── bank_generator.py
│   ├── load_database.py
│   ├── reconciliation.py
│   ├── settlement.py
│   └── main.py
├── data/
│   └── generated/
├── db/
│   ├── schema.sql
│   └── database migrations/
├── frontend/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
├── DATA_DICTIONARY.md
├── docker-compose.yml
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.11
- Node.js and npm
- Docker Desktop
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Babitha-Banothu/payflow-payment-reconciliation.git

cd payflow-payment-reconciliation
```

### 2. Start database services

```bash
docker compose up -d
```

Configure the database connection using the environment variables expected by the backend.

Keep database credentials and other secrets in your local `.env` file. Never commit them to GitHub.

### 3. Configure the Python backend

Create and activate a virtual environment:

```bash
python3.11 -m venv .venv

source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the backend:

```bash
uvicorn app.main:app --reload --log-level debug
```

Backend URL:

http://127.0.0.1:8000

Interactive API documentation:

http://127.0.0.1:8000/docs

### 4. Configure the React frontend

Open another terminal:

```bash
cd frontend

npm install

npm run dev
```

Open the local URL displayed by Vite, usually:

http://localhost:5173

## API Capabilities

The backend provides API modules for:

- Health checks.
- Payment transactions.
- Reconciliation records.
- Exception management.
- Exception investigation and resolution.
- Audit history.
- Reports and analytics.

Explore the implemented endpoints using FastAPI Swagger UI at `/docs`.

## Synthetic Data

PayFlow uses generated CSV and JSON datasets under `data/generated/`.

These datasets support the demonstration of:

- Payment processing workflows.
- Processor event records.
- Settlement generation.
- Bank statement records.
- Reconciliation workflows.
- Exception investigation.

All demonstration records are synthetic and do not contain confidential customer or financial information.

Refer to the generated manifest and data dictionary for details about available datasets.

## Security and Data Handling

- Database credentials are maintained outside the public repository.
- Environment files and Python virtual environments are excluded through `.gitignore`.
- Synthetic records are used for development and demonstration.
- The platform is intended for engineering demonstration, not actual financial processing.

## Current Scope and Limitations

PayFlow is a development-stage payment reconciliation demonstration.

Its capabilities and evaluation should be interpreted in the context of the currently implemented reconciliation logic, synthetic datasets and available tests.

It is not a production payment-processing system.

Production readiness would require additional validation, security controls, operational monitoring, data governance and reconciliation accuracy testing.

## Future Improvements

- Expand synthetic transaction datasets.
- Add comprehensive automated reconciliation tests.
- Measure matching accuracy and exception detection performance.
- Improve reporting and operational analytics.
- Introduce CI/CD and automated validation.
- Add production-grade monitoring and observability.

## Author

**Babitha Banothu**

GitHub: https://github.com/Babitha-Banothu

Project: [PayFlow — Payment Reconciliation Platform](https://github.com/Babitha-Banothu/payflow-payment-reconciliation)

---

Built as a software engineering portfolio project demonstrating payment operations, financial data processing, reconciliation workflows, REST API development and full-stack application engineering.
