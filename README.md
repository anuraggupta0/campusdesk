# CampusDesk — Student Management System

A standalone, responsive Student Management System built with Flask and PostgreSQL.

## Features
- Secure login with password hashing
- Role-based Admin, Teacher and Student access
- Student record creation, editing, searching and deletion
- Teacher and student account provisioning by Admin
- Daily attendance (Present, Absent, Late)
- Student self-service profile and attendance history
- CSRF protection

## Technology
Python 3 · Flask · Flask-Login · Flask-SQLAlchemy · Flask-WTF · PostgreSQL · psycopg · HTML · CSS

## Run locally (Windows PowerShell)
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:ADMIN_EMAIL="admin@example.com"
$env:ADMIN_PASSWORD="replace-with-a-strong-password"
$env:SECRET_KEY="replace-with-a-long-random-secret"
python app.py
```
Open http://127.0.0.1:5000.

## Deploy on Render
1. Create a PostgreSQL database.
2. Create a Web Service from this repository, branch `main`.
3. Build command: `pip install -r requirements.txt`.
4. Start command: `gunicorn app:app`.
5. Set `DATABASE_URL` to the database's Internal Database URL, plus `SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` (minimum 12 characters), and optionally `ADMIN_NAME`.
6. Deploy and verify `/health` returns status `ok`.

Keep all credentials private. The initial Admin account is created from environment variables. Public registration is disabled.
