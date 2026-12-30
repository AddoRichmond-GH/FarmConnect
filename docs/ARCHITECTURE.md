# FarmConnect Architecture

## High-Level Design

FarmConnect uses a Flask application with a server-rendered Jinja2 interface. Flask blueprints separate the main site, authentication, farmer workflows, customer workflows, and administrator workflows. SQLAlchemy models represent application data stored in MySQL.

```text
Browser
  |
  v
Jinja2 templates + HTML/CSS/JavaScript
  |
  v
Flask application
  |-- main routes
  |-- authentication routes
  |-- farmer routes
  |-- customer routes
  |-- administrator routes
  |
  v
SQLAlchemy models / Flask-SQLAlchemy
  |
  v
MySQL database
```

## Main Components

- `app.py`: creates the Flask application, registers blueprints, configures error handlers, and exposes database/admin CLI commands.
- `config.py`: reads the secret key and database settings from environment variables.
- `extensions.py`: centralizes Flask extension objects.
- `models.py`: defines users and marketplace-related relational models.
- `routes/`: separates user-facing workflows by application area.
- `templates/`: provides server-rendered pages.
- `static/`: contains browser-side styles, scripts, and images.

## Security Controls

The project uses Flask-WTF CSRF protection and Werkzeug password hashing through its user model. Secret configuration belongs in a local environment file, not source control. The administrator account is provisioned through an interactive CLI command rather than a committed default password.

## Deployment Context

An earlier deployment used AWS Elastic Beanstalk with Amazon RDS. That hosted deployment is currently unavailable; the architecture above describes the application design rather than an active production environment.
