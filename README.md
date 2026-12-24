# eQA

eQA is a Django project with the admin site at `/admin/`. PostgreSQL stores Django users, permissions, sessions, and admin records.

## Set up a new checkout

1. On your PostgreSQL server, create a login named `root` and an `eqa-dev` database owned by that login.
2. Copy `.env.example` to `.env` if `.env` does not exist. Set `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, and a unique `SECRET_KEY` in `.env`. Shell environment variables take precedence over `.env`.
3. Install the dependencies and apply the migrations from PowerShell.

   ```powershell
   python -m venv venv
   .\venv\Scripts\python.exe -m pip install -r requirements.txt
   .\venv\Scripts\python.exe manage.py migrate
   ```

## Run this workspace

This workspace uses the PostgreSQL 19 Windows service (`postgresql-x64-19`) at `127.0.0.1:5432`. The service manages its data directory. Django reads the connection settings from `.env`.

```powershell
.\venv\Scripts\python.exe manage.py runserver
```

To create a Django admin account, run `.\venv\Scripts\python.exe manage.py createsuperuser`.
