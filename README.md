# CharityConnect

A web application that connects donors with beneficiaries through a charity organization. Built with Flask, SQLAlchemy, and PostgreSQL.

---

## Overview

CharityConnect facilitates the process of charitable giving by providing a structured platform where donors can post offers of help, beneficiaries can apply for those offers, and organization workers oversee and moderate all activity. Administrators manage the workforce and platform configuration.

---

## Features

- Role-based access control with four user types: Administrator, Organization Worker, Donor, and Beneficiary
- Donor offer creation with optional assignment to charity projects
- Beneficiary application system with duplicate prevention
- Worker moderation panel for approving or rejecting pending offers
- Project management: workers can create, edit, and close charity projects
- Rating system: workers rate donors and beneficiaries submit help-received surveys
- Guest dashboard with public view of approved offers and finished projects
- Inquiry system allowing guests and users to contact the organization

---

## Tech Stack

- Python 3 / Flask
- Flask-Login for session management
- Flask-SQLAlchemy with PostgreSQL
- Werkzeug for password hashing
- Jinja2 HTML templates

---

## Project Structure

```
charityconnect-main/
    run.py                        # Application entry point and database seeder
    project/
        __init__.py               # App factory, database and login manager setup
        models.py                 # SQLAlchemy models
        auth.py                   # Authentication blueprint (login, register, logout)
        main.py                   # Main blueprint (all application routes)
        templates/
            auth/
                auth.html         # Landing page with login and registration forms
            dashboard.html        # Role-aware main dashboard
            dashboards/
                admin.html        # Administrator panel partial
                ben.html          # Beneficiary panel partial
                dar.html          # Donor panel partial
                work.html         # Worker panel partial
            guest_dashboard.html  # Public guest view
            worker_users.html     # Pending user approval list
            index.html            # Base template
```

---

## User Roles

| Role | Permissions |
|---|---|
| Administrator | Creates worker accounts, manages platform |
| Organization Worker | Approves/rejects offers, manages projects, rates donors |
| Donor | Creates and manages offers, accepts beneficiary applications |
| Beneficiary | Applies for approved offers, submits satisfaction surveys |

---

## Getting Started

### Requirements

- Python 3.10+
- PostgreSQL database
- pip

### Installation

1. Clone the repository:

```bash
git clone https://github.com/your-repo/charityconnect.git
cd charityconnect
```

2. Install dependencies:

```bash
pip install flask flask-sqlalchemy flask-login psycopg2-binary
```

3. Configure the database connection in `project/__init__.py`:

```python
app.config['SQLALCHEMY_DATABASE_URI'] = 'postgresql://user:password@host/dbname'
```

4. Set a secure secret key in the same file:

```python
app.config['SECRET_KEY'] = 'your-secret-key'
```

5. Run the application. The first run creates all tables and seeds default admin and worker accounts:

```bash
python run.py
```

The app will be available at `http://127.0.0.1:5000`.

---

## Default Accounts

These accounts are created automatically on first run.

| Email | Password | Role |
|---|---|---|
| admin1@charity.pl | admin123 | Administrator |
| kd@admin.pl | 123 | Administrator |
| kd@work.pl | 123 | Organization Worker |

Change these credentials before deploying to any public environment.

---

## Key Routes

| Method | Route | Description |
|---|---|---|
| GET/POST | `/auth/login` | User login |
| GET/POST | `/auth/register` | New user registration (Donor or Beneficiary) |
| GET | `/auth/logout` | Logout current user |
| GET | `/dashboard` | Role-specific dashboard |
| GET | `/guest` | Public guest view |
| POST | `/create-offer` | Create a new offer (Donor) |
| POST | `/offer/<id>/apply` | Apply for an offer (Beneficiary) |
| POST | `/worker/offer/<id>/approve` | Approve a pending offer (Worker) |
| POST | `/worker/offer/<id>/reject` | Reject and delete a pending offer (Worker) |
| GET/POST | `/worker/create-project` | Create a charity project (Worker) |
| POST | `/worker/project/<id>/finish` | Mark a project as finished (Worker) |
| POST | `/admin/create-worker` | Create a worker account (Administrator) |
| POST | `/rate/<app_id>` | Submit a rating (Worker or Beneficiary) |
| POST | `/send-inquiry` | Send a contact inquiry (Guest or User) |

---

## Notes

- The `SECRET_KEY` and database credentials in the repository are for development only and must be replaced before any production deployment.
- The `is_approved` account verification flow exists in the codebase but is currently commented out in the login logic.
- Some flash messages are in Polish and may need translation for international deployments.

Authors:
Adam Bronikowski, Wojciech Korga, Bartłomiej Małek, Kamil Dudek, Karol Sawicki
