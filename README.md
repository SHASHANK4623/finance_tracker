<div align="center">

# MONARCH

**Private Wealth Analytics & Personal Finance Platform**

[![Python](https://img.shields.io/badge/Python-3.12-171915?style=flat-square&logo=python&logoColor=d5b77b)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.2-171915?style=flat-square&logo=django&logoColor=d5b77b)](https://www.djangoproject.com/)
[![Database](https://img.shields.io/badge/Database-MySQL%20%7C%20PostgreSQL%20%7C%20SQLite-171915?style=flat-square)](https://www.mysql.com/)
[![Deploy](https://img.shields.io/badge/Deploy-Railway%20%7C%20Render-171915?style=flat-square)](RAILWAY_DEPLOYMENT.md)

</div>

---

## Overview

**MONARCH** is a Django-based personal finance and private wealth tracking application. Designed with a dark editorial aesthetic (`Playfair Display` + `DM Sans`), it brings together net-worth analytics, high-value asset portfolios, liability/EMI tracking, transaction ledgers, and 12-month financial projections in a single workspace.

---

## Features

- **Wealth Overview & Analytics** — Real-time net worth calculation, income vs. expense breakdown, interactive Chart.js visualizations, and Indian numbering formatting (`Cr` / `L` / `₹`).
- **Asset & Property Portfolio** — Track real estate, performance vehicles, motorcycles, equities, and luxury items with purchase price, current valuation, specs, and media.
- **Liabilities & EMIs** — Monitor mortgages, vehicle financing, personal loans, interest rates, remaining principal, and monthly EMI commitments.
- **Transaction Ledger** — Log categorized income and expenses linked to specific assets, filter across financial months, and edit or paginate entries.
- **1-Year Financial Plan** — Manage 12-month projections (`FY 2026–2027`) with per-month customization and realistic cash-flow simulation.
- **User Profiles & Admin Console** — Member profile management alongside an integrated staff console (`/admin-panel/users/`) for creating users, toggling active status, inspecting portfolios, and resetting passwords.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Python 3.12, Django 5.2 |
| **Frontend** | Django Templates, Vanilla JS, Chart.js, Custom CSS |
| **Database** | MySQL (`PyMySQL`), PostgreSQL (`psycopg2-binary`), or SQLite fallback via `dj-database-url` |
| **Static & Media** | WhiteNoise (`CompressedStaticFilesStorage`), Pillow |
| **Production** | Gunicorn, Nixpacks (`railway.json`, `render.yaml`, `Procfile`) |

---

## Project Structure

```text
finance_tracker/
├── finance/
│   ├── management/commands/
│   │   └── seed_data.py          # Optional sample portfolio & ledger seeder
│   ├── templatetags/
│   │   └── currency_tags.py      # INR & Crore/Lakh formatting filters
│   ├── forms.py                  # Auth, asset, liability, plan & admin forms
│   ├── models.py                 # UserProfile, Asset, Liability, Transaction, MonthlyFinancialPlan
│   ├── urls.py                   # App & admin console routes
│   ├── utils.py                  # Financial year helpers & cash-flow generator
│   ├── views.py                  # Dashboard, CRUD, planning & admin views
│   └── tests.py                  # Application test suite
├── monarch_wealth/
│   ├── settings.py               # Environment-aware local & cloud settings
│   ├── urls.py                   # Root URL configuration
│   └── wsgi.py
├── static/                       # CSS, Chart.js, custom JS, images & media assets
├── templates/                    # Editorial UI templates (dashboard, auth, admin)
├── .env.example                  # Sample environment configuration
├── manage.py
├── requirements.txt
└── RAILWAY_DEPLOYMENT.md         # Step-by-step Railway deployment guide
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/SHASHANK4623/finance_tracker.git
cd finance_tracker
```

### 2. Create a virtual environment & install dependencies

```bash
python -m venv .venv
```

Activate the environment:

- **Windows (PowerShell):** `.venv\Scripts\Activate.ps1`
- **macOS / Linux:** `source .venv/bin/activate`

Install packages:

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Copy `.env.example` to `.env` and update the values for your local database:

```bash
cp .env.example .env
```

| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `SECRET_KEY` | Django cryptographic secret key | Set a secure random string |
| `DEBUG` | Enable debug mode locally | `True` (local) / `False` (prod) |
| `DATABASE_URL` | Full MySQL or PostgreSQL connection URI | `mysql://user:pass@127.0.0.1:3306/monarch_wealth` |
| `DB_ENGINE` | Local fallback database engine | `django.db.backends.mysql` (or `sqlite3`) |
| `DB_NAME` / `DB_USER` / `DB_PASSWORD` | Local MySQL credentials when `DATABASE_URL` is unset | `monarch_wealth` |

> **Tip:** To run locally with zero external database setup, set `DB_ENGINE=django.db.backends.sqlite3` and `DB_NAME=db.sqlite3` in your `.env`.

### 4. Run migrations & create an admin account

```bash
python manage.py migrate
python manage.py createsuperuser
```

*(Optional)* Populate sample assets, liabilities, transactions, and a 12-month financial plan:

```bash
python manage.py seed_data
```

### 5. Start the development server

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000/` in your browser.

---

## Testing

Run the Django test suite with:

```bash
python manage.py test
```

---

## Deployment

This project includes pre-configured manifests for **Railway** (`nixpacks.toml`, `railway.json`, `Procfile`) and **Render** (`render.yaml`). Static files are served via **WhiteNoise**, and database connections are resolved automatically from `DATABASE_URL` or `MYSQL_URL`.

See [RAILWAY_DEPLOYMENT.md](RAILWAY_DEPLOYMENT.md) for the complete deployment walkthrough.
