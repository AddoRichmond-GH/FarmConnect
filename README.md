# FarmConnect

FarmConnect is a full-stack agricultural marketplace built to connect farmers and customers through a web application. The project focuses on backend development, relational data management, role-based workflows, and a server-rendered user interface.

## Project Overview

Farmers can create and manage product listings. Customers can browse products and place orders. Administrative workflows support user and product management, including product review before publication.

## Main Features

- Farmer and customer registration and authentication
- Farmer profiles and product listing management
- Product categories and product discovery
- Customer cart and order workflows
- Administrator views for users, products, and orders
- Server-rendered pages using Jinja2
- CSRF protection and password hashing through the existing application stack

## Technology Stack

- **Backend:** Python, Flask, Flask blueprints
- **Database:** MySQL through Flask-SQLAlchemy and PyMySQL
- **Frontend:** HTML, CSS, vanilla JavaScript, Jinja2
- **Security-related components:** Flask-WTF CSRF protection, environment-based configuration, Werkzeug password hashing
- **Deployment experience:** AWS Elastic Beanstalk and Amazon RDS were used during an earlier deployment attempt

## Application Structure

```text
FarmConnect/
├── app.py                 # Flask application factory and CLI commands
├── config.py              # Environment-driven application configuration
├── extensions.py          # Flask extension instances
├── models.py              # SQLAlchemy models
├── routes/                # Main, authentication, farmer, customer and admin routes
├── templates/             # Jinja2 pages
├── static/                # CSS, JavaScript and images
├── database/schema.sql    # Database schema
├── requirements.txt
├── .env.example
└── README.md
```

## Local Setup

### Prerequisites

- Python 3.10 or newer
- MySQL server
- Git

### Install

```bash
git clone https://github.com/AddoRichmond-GH/FarmConnect.git
cd FarmConnect
python -m venv .venv
```

Activate the environment:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# Linux/macOS
source .venv/bin/activate
```

Install dependencies and configure the environment:

```bash
pip install -r requirements.txt
cp .env.example .env
```

Edit `.env` and set a unique random `SECRET_KEY` plus your MySQL connection values. Do not commit `.env`.

Create the database using the supplied schema:

```bash
mysql -u YOUR_MYSQL_USER -p < database/schema.sql
```

Initialize application tables and default categories:

```bash
flask --app app init-db
```

Create or reset the administrator account interactively. If you previously initialized FarmConnect with its old seeded administrator, enter that existing email address here to replace its password. The password is entered through a hidden prompt and is not stored in source code:

```bash
flask --app app create-admin
```

Start the local development server:

```bash
python app.py
```

The application normally serves at `http://127.0.0.1:5000`.

## Configuration

Copy `.env.example` to `.env` and configure:

- `SECRET_KEY`
- `MYSQL_USER`
- `MYSQL_PASSWORD`
- `MYSQL_HOST`
- `MYSQL_PORT`
- `MYSQL_DB`
- `FLASK_DEBUG`

Use unique credentials and a randomly generated Flask secret key. Debug mode should remain disabled outside local development.

## Deployment Status

FarmConnect was previously deployed using AWS Elastic Beanstalk and Amazon RDS. The earlier hosted deployment is currently unavailable following an AWS account suspension. The repository therefore documents the implementation and prior deployment experience; it should not be treated as a currently live service.

## Security Notes

- Never commit `.env` or real credentials.
- Rotate any database credential that was previously committed or used outside a disposable local environment.
- Use the `create-admin` command to provision a unique administrator password.
- Keep debug mode disabled in production and use a least-privilege database account.

## Project Status

The source code and deployment experience are documented here as a learning and portfolio project. A fresh local setup and regression test are still required after the security configuration changes.

## Author

Richmond Addo — [GitHub](https://github.com/AddoRichmond-GH)
