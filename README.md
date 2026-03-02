# Django CRUD

A sample web application demonstrating **Create, Read, Update, and Delete** (CRUD) operations built with [Django](https://www.djangoproject.com/).

---

## Overview

This project serves as a practical reference for building CRUD-based web applications with Django. It covers model definition, URL routing, class-based and function-based views, template rendering, and form handling — all wired together with Django's built-in ORM and admin interface.

---

## Features

- Create, list, detail, update, and delete records through a clean web interface
- Django ORM-backed data persistence (SQLite by default)
- Django Admin panel for quick data management
- Form validation with user-friendly error messages
- Template inheritance for a consistent UI across all pages
- Ready-to-run test suite using Django's test framework

---

## Requirements

- Python 3.10 or higher
- pip

All Python dependencies are listed in `requirements.txt`.

---

## Quickstart

### 1. Clone the repository

```bash
git clone https://github.com/tad12e/Django-CRUD.git
cd Django-CRUD
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
# Linux / macOS
source venv/bin/activate
# Windows
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply database migrations

```bash
python manage.py migrate
```

### 5. (Optional) Create a superuser for the admin panel

```bash
python manage.py createsuperuser
```

### 6. Start the development server

```bash
python manage.py runserver
```

Open <http://127.0.0.1:8000/> in your browser. The admin panel is available at <http://127.0.0.1:8000/admin/>.

---

## Project Structure

```
Django-CRUD/
├── manage.py              # Django management entry point
├── requirements.txt       # Python dependencies
├── db.sqlite3             # SQLite database (created after first migration)
├── <project_name>/        # Django project package (settings, urls, wsgi, asgi)
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
└── <app_name>/            # Main Django app
    ├── migrations/        # Database migration files
    ├── templates/         # HTML templates
    ├── models.py          # Data models
    ├── views.py           # View logic
    ├── urls.py            # App-level URL patterns
    ├── forms.py           # Django forms
    ├── admin.py           # Admin registrations
    └── tests.py           # Unit and integration tests
```

---

## Running Tests

Execute the full test suite with:

```bash
python manage.py test
```

To run tests for a specific app:

```bash
python manage.py test <app_name>
```

---

## Configuration

Runtime behaviour is controlled through environment variables (or a `.env` file when using a package such as `python-decouple` or `django-environ`):

| Variable | Default | Description |
|---|---|---|
| `SECRET_KEY` | *(required in production)* | Django secret key used for cryptographic signing |
| `DEBUG` | `True` | Set to `False` in production |
| `ALLOWED_HOSTS` | `localhost,127.0.0.1` | Comma-separated list of allowed hostnames |
| `DATABASE_URL` | SQLite (`db.sqlite3`) | Database connection string (see below) |

### Switching databases

The project uses **SQLite** by default (no extra setup required). To switch to PostgreSQL, MySQL, or another engine, update the `DATABASES` setting in `settings.py`:

```python
# settings.py — PostgreSQL example
import dj_database_url

DATABASES = {
    "default": dj_database_url.config(
        default="postgres://user:password@localhost:5432/django_crud"
    )
}
```

Then install the appropriate driver (e.g., `psycopg2-binary` for PostgreSQL) and re-run migrations.

### Static files

During development, Django serves static files automatically when `DEBUG = True`. For production, collect static files into `STATIC_ROOT` and serve them via your web server or a CDN:

```bash
python manage.py collectstatic
```

Set `STATIC_ROOT` and `STATIC_URL` in `settings.py` as needed.

---

## Deployment Notes

1. **Set `DEBUG = False`** and supply a strong, unique `SECRET_KEY` via an environment variable.
2. **Set `ALLOWED_HOSTS`** to your domain(s).
3. Run `python manage.py collectstatic` and configure your web server (e.g., Nginx) to serve the `STATIC_ROOT` directory.
4. Use a production-grade WSGI server such as [Gunicorn](https://gunicorn.org/):

   ```bash
   gunicorn <project_name>.wsgi:application --bind 0.0.0.0:8000
   ```

5. Configure your database (PostgreSQL recommended for production) and run migrations before starting the server.
6. Set up HTTPS using a reverse proxy (Nginx, Caddy) or a service such as Let's Encrypt.

---

## License

This project is licensed under the [MIT License](LICENSE).  
Copyright © 2025 TADIWOS GETAHUN TAMENE
