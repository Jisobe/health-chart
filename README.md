# HealthChart: A Flask Clinical Charting App

**A full-stack Flask + SQLite app for tracking patients, visits, vitals and diagnoses, built on a database I designed and then normalized to BCNF.**

![Python](https://img.shields.io/badge/python-3.14-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?logo=sqlalchemy&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-database-003B57?logo=sqlite&logoColor=white)
![Jinja](https://img.shields.io/badge/Jinja2-templates-B41717?logo=jinja&logoColor=white)
![uv](https://img.shields.io/badge/uv-package%20manager-DE5FE9?logo=uv&logoColor=white)
![Status: completed course project](https://img.shields.io/badge/status-completed%20course%20project-lightgrey)

> [!NOTE]
> Completed course project, Spring 2026. Built for CS 665 at Wichita State University. The repo is no longer maintained.

> [!WARNING]
> **Not real patient data, and not for medical use.** Every patient, provider, NPI, license number, phone number and email in this repo is made up for demonstration. HealthChart is a student project. It is not a medical device, it isn't HIPAA compliant, and it has no authentication. Don't store real patient information in it or use it for medical practice, diagnosis or advice.

<p align="center">
  <img src="screenshots/dashboard.png" alt="HealthChart dashboard: totals for patients, providers, visits and diagnoses, population vitals averages, visits per provider, and diagnoses by status" width="820">
</p>

## At a Glance

| | |
| --- | --- |
| **What it does** | Charts patients, their visits, vitals taken at each visit, and ICD-10 diagnoses, with a dashboard of totals and averages |
| **Database design** | Designed from an ER diagram, then audited and decomposed to BCNF: 5 tables became 8 (see [NORMALIZATION.md](NORMALIZATION.md)) |
| **Data integrity** | Server-side validation on every create and edit form, foreign keys enforced in SQLite, and rollbacks that block deleting a patient who still has visits or diagnoses |
| **Dashboard** | `COUNT` and `AVG` aggregates over the whole database, plus visits per provider and diagnoses by status |
| **Design challenge** | I generated a random 5-color palette and challenged myself to build the whole UI around it (see [Design](#design)) |

## Table of Contents

- [HealthChart: A Flask Clinical Charting App](#healthchart-a-flask-clinical-charting-app)
  - [At a Glance](#at-a-glance)
  - [Screenshots](#screenshots)
  - [Design](#design)
  - [Data Model](#data-model)
  - [Quickstart Guide](#quickstart-guide)
  - [Table of Contents](#table-of-contents)
  - [Project Description](#project-description)
  - [Tech Stack](#tech-stack)
  - [Installation](#installation)
    - [Prerequisites](#prerequisites)
    - [Steps](#steps)
  - [Database Setup](#database-setup)
    - [Automatic setup](#automatic-setup)
    - [Foreign key enforcement](#foreign-key-enforcement)
  - [Seeding Sample Data](#seeding-sample-data)
    - [Run the seeder](#run-the-seeder)
    - [Reset and reseed](#reset-and-reseed)
  - [Running the App](#running-the-app)
    - [Development server](#development-server)
    - [Using a `.env` file (optional)](#using-a-env-file-optional)

## Screenshots

**Patient records**

![Patient Records list of five fictional patients with ID, name, date of birth, email and phone, plus a New Patient button](screenshots/patients-list.png)

| Patient detail: visits and diagnoses for one patient | Recording vitals, with server-side validation |
| --- | --- |
| ![Patient detail page for a fictional patient, showing demographics, two visits and two active ICD-10 diagnoses with edit and remove actions](screenshots/patient-detail.png) | ![Record Vitals form with fields for height, weight, blood pressure, temperature, heart rate, pain level and the staff member who recorded them](screenshots/record-vitals.png) |

**A visit with its recorded vitals**

![Visit detail page showing the patient, provider NPI, visit date and reason, and a set of vitals cards for height, weight, blood pressure, heart rate, temperature and pain](screenshots/visit-detail.png)

<details>
<summary><strong>More: the visit list</strong></summary>

![Visit Records list of seven fictional visits with visit ID, patient ID, provider NPI, date and reason](screenshots/visits-list.png)

</details>

## Design

The palette came from a random color generator. The challenge was to make a readable clinical dashboard out of five colors I didn't pick:

| Swatch | Hex | Used for |
| --- | --- | --- |
| ![#C7CC3E](https://img.shields.io/badge/-%20%20%20%20%20%20-C7CC3E) | `#C7CC3E` | Accent: buttons, active nav, stat numbers |
| ![#283A67](https://img.shields.io/badge/-%20%20%20%20%20%20-283A67) | `#283A67` | Sidebar, table headers, vitals cards |
| ![#B7DCB8](https://img.shields.io/badge/-%20%20%20%20%20%20-B7DCB8) | `#B7DCB8` | Active status badges and success messages |
| ![#231518](https://img.shields.io/badge/-%20%20%20%20%20%20-231518) | `#231518` | Page background |
| ![#E2C7F9](https://img.shields.io/badge/-%20%20%20%20%20%20-E2C7F9) | `#E2C7F9` | Vitals values and links |

Fonts are Syne (headings), DM Sans (body) and DM Mono (IDs, dates and labels). The first draft of the templates and stylesheet was AI-generated from my blueprints and palette. I then reworked them to show readable names and patient numbers instead of raw IDs, added dropdowns for existing patients, providers and ICD codes, and added diagnosis editing. Details are in [AI_LOG.md](AI_LOG.md).

## Data Model

The project started as an ER diagram for a 5-table database:

![Original hand-annotated ER diagram with Patient, Provider, Visit, Vitals and Diagnosis tables and notes on each relationship](screenshots/original-erd.png)

The BCNF audit in [NORMALIZATION.md](NORMALIZATION.md) made four main changes:

- The national provider identifier (NPI) replaced the made-up provider ID as the provider key, because it's already unique nationwide.
- Specialties and state licenses moved into their own tables, because one provider can hold several of each.
- ICD codes got their own table, because a diagnosis description depends only on its code.
- Diagnoses are tied to the patient instead of a single visit.

That gives the 8-table schema the app uses:

```mermaid
erDiagram
    PATIENT ||--o{ VISIT : has
    PROVIDER ||--o{ VISIT : sees
    PROVIDER ||--o{ PROVIDER_SPECIALTY : "practices as"
    PROVIDER ||--o{ PROVIDER_STATE_LICENSE : "licensed in"
    VISIT ||--o{ VITALS : records
    PATIENT ||--o{ DIAGNOSIS : has
    ICD ||--o{ DIAGNOSIS : classifies

    PATIENT { int patient_id PK }
    PROVIDER { string national_provider_identifier PK }
    PROVIDER_SPECIALTY { string national_provider_identifier PK, FK }
    PROVIDER_STATE_LICENSE { string issue_state PK }
    VISIT { int visit_id PK }
    VITALS { int vitals_id PK }
    ICD { string icd_code PK }
    DIAGNOSIS { int diagnosis_id PK }
```

## Quickstart Guide

Run the following commands (Requires uv)

```bash
git clone https://github.com/Jisobe/health-chart.git
cd health-chart
cp .env.example .env # Create local .env file
pip install uv # Install uv if not already installed
uv sync # Create .venv if not already created. Update existing .venv
uv run flask seed # Add seed data
uv run flask run # Run the app
```

## Project Description

HealthChart is a simple application for tracking patient visits, vitals, and diagnoses. It provides the following functionality:

- Add patients and providers
- Record visit information
- Record multiple vitals readings per visit
- Assign diagnoses to a patient with an associated ICD
- Dashboard to view aggregate data for the system

## Tech Stack

| Purpose | Technology |
| --- | --- |
| Language | Python 3.14+ |
| Web framework | Flask |
| ORM | Flask-SQLAlchemy |
| Database | SQLite (file-based, serverless) |
| Package manager | uv |
| Templating | Jinja2 |
| Styling | CSS |

## Installation

### Prerequisites

- Python 3.14 or newer
- [uv](https://docs.astral.sh/uv/getting-started/installation/) - install it with (suggested):

```bash
pip install uv
```

A `requirements.txt` file is also provided for virtual environment and dependencies management using pip if preferred.

### Steps

1. Clone the repository

    ```bash
    git clone https://github.com/Jisobe/health-chart.git
    cd health-chart
    ```

2. Create the virtual environment and install dependencies

    `uv` handles the virtual environment automatically:

    ```bash
    uv sync
    ```

## Database Setup

For ease of use, HealthChart uses SQLite so no database server installation is required. The database file is created automatically at `instance/health.db` the first time the app starts.

### Automatic setup

On startup, the database and tables are created automatically. `db.create_all()` in the app factory creates all tables according to the SQLAlchemy models.

### Foreign key enforcement

SQLite does not enforce foreign keys by default. HealthChart enables this on every connection automatically via a SQLAlchemy event listener in `app/__init__.py`:

```python
@event.listens_for(Engine, "connect")
def set_sqlite_pragma(dbapi_connection, connection_record):
    cursor = dbapi_connection.cursor()
    cursor.execute("PRAGMA foreign_keys=ON")
    cursor.close()
```

No additional action is required for this.

## Seeding Sample Data

For ease of use and convenience, HealthChart has a `flask seed` command that populates the database with sample data.

### Run the seeder

```bash
uv run flask --app main seed
```

The seeder is idempotent - running it multiple times will skip rows that already exist rather than inserting duplicates.

### Reset and reseed

***WARNING*** This will overwrite any existing data in the database. Use with caution.

To wipe the database and start fresh:

```bash
uv run flask --app main seed --reset
```

## Running the App

### Development server

```bash
uv run flask --app main run --debug
```

The app will be available at `http://127.0.0.1:5000` by default. To run the application on a custom port, use the following command

```bash
uv run flask --app main run --debug --port 5001
```

### Using a `.env` file (optional)

Create a copy of the `.env.example` file in the project root and name it `.env`. Ensure the following variables exist in the new file:

```bash
# .env
FLASK_APP=main
FLASK_DEBUG=1
SECRET_KEY=super-secret-key
```

Then run:

```bash
uv run flask run # Run the app
uv run flask seed # Add seed data
```
