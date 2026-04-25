# Installation

StringsRepository is distributed as a Docker image and can also be run manually. Both methods require configuring environment variables before first launch.

## Docker (recommended)

```bash
docker run -d -p 8080:8080 \
  -v media_data:/app/media \
  -e APP_SECRET_KEY=<random-secret> \
  -e ALLOWED_HOSTS=yourdomain.com \
  -e DB_ENGINE=postgresql \
  -e DB_NAME=stringsdb \
  -e DB_HOST=db \
  -e DB_PORT=5432 \
  -e DB_USER=dbuser \
  -e DB_PASSWORD=dbpassword \
  -e DJANGO_SUPERUSER_USERNAME=admin \
  -e DJANGO_SUPERUSER_EMAIL=admin@example.com \
  -e DJANGO_SUPERUSER_PASSWORD=adminpassword \
  ghcr.io/heretrix/strings_repository:main
```

The application will be available at `http://yourdomain.com:8080`.

## Manual Setup

### Prerequisites
- Python 3.10+
- Node.js 18+

### Steps

1. Build the frontend

```bash
cd webui
npm install
npm run build
cd ..
```

2. Install Python dependencies

```bash
pip install -r requirements.txt
```

For PostgreSQL support:
```bash
pip install -r requirements-postgresql.txt
```

For MySQL / MariaDB support:
```bash
pip install -r requirements-mysql.txt
```

3. Create a `.env` file (see [Environment variables](#environment-variables) below)

4. Run database migrations

```bash
python manage.py migrate
```

5. Create the initial superuser

```bash
python manage.py createsuperuser
```

6. Start the server

Development:
```bash
python manage.py runserver
```

Production (Gunicorn):
```bash
gunicorn repository.wsgi:application --workers 4 --bind 0.0.0.0:8080
```

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `APP_SECRET_KEY` | Yes | Django secret key — use a long random string |
| `ALLOWED_HOSTS` | Yes | Comma-separated list of domains/IPs serving the app |
| `DB_ENGINE` | No | `sqlite3` (default), `postgresql`, or `mysql` |
| `DB_NAME` | No | SQLite: path to `.sqlite3` file. PostgreSQL/MySQL: database name |
| `DB_HOST` | No | Database server hostname (PostgreSQL / MySQL only) |
| `DB_PORT` | No | Database port (default: `5432` for PostgreSQL, `3306` for MySQL) |
| `DB_USER` | No | Database username |
| `DB_PASSWORD` | No | Database password |
| `DJANGO_SUPERUSER_USERNAME` | No | Auto-created admin username on first run |
| `DJANGO_SUPERUSER_EMAIL` | No | Auto-created admin email |
| `DJANGO_SUPERUSER_PASSWORD` | No | Auto-created admin password |

## Database Options

| Database | Notes |
|----------|-------|
| **SQLite** | Default. No extra packages needed. Suitable for single-server deployments. |
| **PostgreSQL 12+** | Recommended for production. Requires `requirements-postgresql.txt`. |
| **MySQL 8+ / MariaDB** | Requires `requirements-mysql.txt`. |

---

**See also:** [Project setup](Project-setup) — creating your first project after installation
