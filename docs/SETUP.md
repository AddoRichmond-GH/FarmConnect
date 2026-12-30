# FarmConnect Local Setup

## Requirements

- Python 3.10+
- MySQL
- Git

## Install

```bash
git clone https://github.com/AddoRichmond-GH/FarmConnect.git
cd FarmConnect
python -m venv .venv
```

Activate the virtual environment, then:

```bash
pip install -r requirements.txt
cp .env.example .env
```

Set a unique random `SECRET_KEY` and your MySQL connection settings in `.env`. Create the database using `database/schema.sql`:

```bash
mysql -u YOUR_MYSQL_USER -p < database/schema.sql
```

Initialize tables and categories:

```bash
flask --app app init-db
```

Create or reset the administrator using the hidden password prompt:

```bash
flask --app app create-admin
```

Run locally:

```bash
python app.py
```

The application normally listens on `http://127.0.0.1:5000`.

## Environment Variables

See `.env.example` for the required names: `SECRET_KEY`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DB`, and `FLASK_DEBUG`.

Never commit `.env`. Use a dedicated least-privilege MySQL account rather than a database superuser. Keep `FLASK_DEBUG=0` except during local development.
