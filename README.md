# DevVault

DevVault is a shared knowledge and asset workspace for small game-development
teams. Teams can organize assets, bugs, notes, and decisions, track their
status, and discuss entries in one place.

## Features

- Account registration, login by username or email, profile, and preferences.
- Workspaces with owner/member roles and a five-member limit.
- Searchable entries with types, statuses, tags, images, related entries, and comments.
- Dashboard summaries for assets, open issues, members, and resolution progress.

## Technology

- Python 3.10+
- Django 5.0
- Django Templates, HTML, CSS, and JavaScript
- PostgreSQL on Supabase, with SQLite available for local development

## Getting Started

### 1. Create a virtual environment

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS or Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Configure the environment

Copy `.env.example` to `.env`. Leave `DATABASE_URL` blank to use local SQLite,
or set it to a Supabase PostgreSQL connection string. Set a private
`SECRET_KEY`; do not commit `.env`. Generate a local key with:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**macOS or Linux**

```bash
cp .env.example .env
```

### 4. Check and initialize the database

```bash
python manage.py check
python manage.py migrate
```

### 5. Start the development server

```bash
python manage.py runserver
```

Open <http://127.0.0.1:8000/>. Register at `/register/`, or sign in at
`/login/`. An admin account is optional and can be created with
`python manage.py createsuperuser`.

When an account is registered, DevVault creates its profile, preferences,
first workspace, and owner membership. Supabase data can be inspected in the
project's **Table Editor**.

| Route | Purpose |
|---|---|
| `/` | Workspace dashboard |
| `/entries/` | Search and manage entries |
| `/workspaces/new/` | Create a workspace |
| `/workspaces/invite/` | Invite a workspace member |
| `/profile/` | Edit profile information |
| `/settings/` | Update personal preferences |
| `/admin/` | Django administration |

## Tests

Run the test suite with the isolated in-memory SQLite test configuration. This
avoids creating a test database on a Supabase instance:

```bash
python manage.py test --settings=devvault.test_settings
```

## Project Structure

```text
apps/
  home/          Workspaces, memberships, entries, comments, and dashboard
  login/         Authentication
  profile/       User profile
  register/      Account and initial workspace creation
  user_settings/ User preferences
devvault/        Project settings, root URLs, and test settings
templates/       Shared and feature templates
static/          Feature and shared styles and scripts
```

The project uses feature-based slices: each app keeps related views, forms,
URLs, and behavior together. `home` owns the core workspace and entry domain.

## Data Model

- A user can join multiple workspaces through `Membership`, which stores their
  role.
- Each entry belongs to a workspace and an author.
- Entries can have multiple tags, related entries, and comments.
- Each user has one profile and one settings record.

## Configuration Notes

- `DATABASE_URL` selects Supabase PostgreSQL; when it is unset or blank, the
  project uses `db.sqlite3` for local development.
- `devvault.test_settings` always uses an in-memory SQLite database for tests.
- Uploaded files are stored under `media/` during local development.
- The included settings are for development. Configure production secrets,
  allowed hosts, HTTPS, and media storage before deploying publicly.
