# Institution Kanban Task Management System

A production-quality, role-based institutional task and workflow management platform built with **Python 3.11+**, **Django 5**, **MySQL 8**, **Bootstrap 5**, **SortableJS**, and **Chart.js** using strictly free and open-source tools.

---

## Tech Stack

- **Backend:** Python 3.11+, Django 5.2, Django ORM
- **Database:** MySQL 8 (`institution_kanban`, InnoDB, `utf8mb4` / `utf8mb4_unicode_ci`, `STRICT_TRANS_TABLES`)
- **DB Driver:** `mysqlclient` (with automatic `PyMySQL` fallback in `config/__init__.py`)
- **Environment Config:** `python-dotenv` (`.env` / `.env.example`)
- **Frontend:** Django Templates, HTML5, CSS3, Vanilla JavaScript, Bootstrap 5 (CDN), Bootstrap Icons (CDN)
- **Kanban Drag-and-Drop:** SortableJS (CDN) + CSRF-protected `fetch()` AJAX
- **Analytics Charts:** Chart.js (CDN)

---

## Project Structure

```text
institution-kanban/
├── accounts/           # Custom User (roles), auth, user management, permission mixins/decorators, seed_data
├── boards/             # Department, Board, Column, Label CRUD + Kanban board view
├── tasks/              # Task, Subtask, Comment, Attachment + SortableJS AJAX move & modal
├── requests/           # TaskRequest workflow (submit -> notify -> atomic approve/reject)
├── notifications/      # In-app notification bell feed, unread badge, mark read
├── reports/            # Role dashboards (Chart.js), AuditLog viewer, CSV exports
├── config/             # Django settings, URLs, WSGI/ASGI, PyMySQL fallback
├── docs/
│   ├── schema.sql      # DDL export via mysqldump --no-data
│   └── screenshots/    # UI verification screenshots
├── static/             # CSS (dark/light theme) & vanilla JS (kanban, charts, notifications, theme)
├── templates/          # Bootstrap 5 templates & modal partials
├── .env.example
├── .gitignore
├── manage.py
└── requirements.txt
```

---

## Data Model (ER Diagram)

```mermaid
erDiagram
    USER ||--o{ DEPARTMENT : "belongs_to"
    USER }o--o{ DEPARTMENT : "sub_admins"
    DEPARTMENT ||--o{ BOARD : "owns"
    USER }o--o{ BOARD : "sub_admins"
    BOARD ||--o{ COLUMN : "contains"
    DEPARTMENT ||--o{ LABEL : "defines"
    BOARD ||--o{ TASK : "hosts"
    COLUMN ||--o{ TASK : "holds"
    USER ||--o{ TASK : "assigned_to"
    USER ||--o{ TASK : "created_by"
    TASK }o--o{ LABEL : "tagged_with"
    TASK ||--o{ SUBTASK : "checklist"
    TASK ||--o{ COMMENT : "comments"
    USER ||--o{ COMMENT : "author"
    TASK ||--o{ ATTACHMENT : "files"
    USER ||--o{ ATTACHMENT : "uploaded_by"
    TASK ||--o{ REQUEST : "requests"
    USER ||--o{ REQUEST : "requester"
    USER ||--o{ REQUEST : "reviewed_by"
    USER ||--o{ NOTIFICATION : "recipient"
    USER ||--o{ AUDITLOG : "actor"
    DEPARTMENT ||--o{ AUDITLOG : "department"
```

---

## Role & Permission Matrix (Backend-Enforced)

All permissions are enforced server-side via `RoleRequiredMixin`, `DepartmentScopeMixin`, `@role_required`, `@department_scope_required`, and queryset/object checks (`403 Forbidden` or `404` on unauthorized access).

| Feature / Action | Admin | Sub Admin (Assigned Dept/Board) | Sub Admin (Other Dept) | Normal User |
| :--- | :---: | :---: | :---: | :---: |
| Manage Users (CRUD & Roles) | Yes | No (`403`) | No (`403`) | No (`403`) |
| Create / Edit / Delete Departments | Yes | No (`403`) | No (`403`) | No (`403`) |
| Create / Edit / Delete Boards & Columns | Yes | No (`403`) | No (`403`) | No (`403`) |
| Manage Department Labels | Yes | No (`403`) | No (`403`) | No (`403`) |
| View Board & All Board Tasks | Yes | Yes | No (`403`) | Assigned tasks only |
| Create / Edit / Reassign / Delete Tasks | Yes | Yes | No (`403`) | No (`403`) |
| Drag Card to Any Column (`POST /tasks/<id>/move/`) | Yes | Yes | No (`403`) | **Own task to Done column only** (`403` otherwise) |
| Mark Task Done (+ completion note) | Yes | Yes | No (`403`) | Own tasks only |
| Raise Request (Extension, Help, Reassignment, Other) | Optional | Restricted | No (`403`) | Own tasks only |
| Approve / Reject Requests | Yes (All) | Yes (Own Dept) | No (`403`) | No (`403`) |
| View Audit Logs | Yes | No (`403`) | No (`403`) | No (`403`) |
| Export Tasks & Summary PDF | Yes (All) | Yes (Own Dept) | No (`403`) | No (`403`) |

---

## URL Reference

| Route | Name | Purpose |
| :--- | :--- | :--- |
| `/` | `home` | Role-based redirect to Admin / Sub Admin / User dashboard |
| `/accounts/login/` | `accounts:login` | Sign in |
| `/accounts/logout/` | `accounts:logout` | Sign out (`POST`) |
| `/accounts/password-change/` | `accounts:password_change` | Password change |
| `/accounts/register-admin/` | `accounts:register_admin` | Register a new Admin with a custom password |
| `/accounts/users/` | `accounts:user_list` | User management list (Admin) |
| `/accounts/users/create/` | `accounts:user_create` | Register a normal user / sub admin with desired password (Admin) |
| `/accounts/users/<id>/set-password/` | `accounts:user_set_password` | Set desired password for any user (Admin) |
| `/departments/` | `boards:department_list` | Department list |
| `/boards/` | `boards:board_list` | Accessible Kanban boards |
| `/boards/<id>/` | `boards:board_detail` | Kanban board with SortableJS, search, filter, sort, modal |
| `/boards/<id>/columns/` | `boards:column_manage` | Customize board columns (Admin) |
| `/departments/<id>/labels/` | `boards:label_manage` | Manage department labels (Admin) |
| `/tasks/my/` | `tasks:my_tasks` | Assigned tasks view with filters & quick completion |
| `/boards/<id>/tasks/create/` | `tasks:task_create` | Create task |
| `/tasks/<id>/modal/` | `tasks:task_modal` | AJAX Task Detail Modal partial |
| `/tasks/<id>/move/` | `tasks:task_move` | AJAX SortableJS card move/reorder |
| `/tasks/<id>/complete/` | `tasks:task_complete` | Mark Done with optional completion note |
| `/requests/` | `requests:request_list` | Scoped request inbox |
| `/requests/create/` | `requests:request_create` | Submit request on an assigned task |
| `/requests/<id>/review/` | `requests:request_review` | Atomic Approve / Reject request |
| `/notifications/` | `notifications:list` | Notification inbox |
| `/notifications/feed/` | `notifications:feed` | JSON bell feed + unread count |
| `/reports/dashboard/admin/` | `reports:dashboard_admin` | Admin analytics dashboard (Chart.js) |
| `/reports/dashboard/subadmin/` | `reports:dashboard_subadmin` | Sub Admin department dashboard (Chart.js) |
| `/reports/dashboard/user/` | `reports:dashboard_user` | Normal User dashboard |
| `/reports/audit-logs/` | `reports:audit_logs` | Audit log viewer (Admin) |
| `/reports/export/tasks.pdf` | `reports:export_tasks_pdf` | Filtered PDF export of tasks |
| `/reports/export/summary.pdf` | `reports:export_summary_pdf` | Department/board summary PDF export |

---

## MySQL 8 Setup

Create the `institution_kanban` database and `kanban_user` account in MySQL 8:

```sql
CREATE DATABASE institution_kanban CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'kanban_user'@'localhost' IDENTIFIED BY '<your-strong-password>';
GRANT ALL PRIVILEGES ON institution_kanban.* TO 'kanban_user'@'localhost';
-- Needed if running Django's test suite (`python manage.py test`):
GRANT ALL PRIVILEGES ON test_institution_kanban.* TO 'kanban_user'@'localhost';
FLUSH PRIVILEGES;
```

DDL schema export is stored at [docs/schema.sql](docs/schema.sql) (generated via `mysqldump --no-data --no-tablespaces`).

---

## Local Setup & Running

1. **Clone and enter the project directory:**
   ```bash
   cd institution-kanban
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .\.venv\Scripts\Activate.ps1
   # Linux/macOS:
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   *(If `mysqlclient` cannot build on Windows without C++ Build Tools, install `PyMySQL` (`pip install PyMySQL`); `config/__init__.py` automatically loads `pymysql.install_as_MySQLdb()` as a fallback.)*

4. **Configure `.env`:**
   ```bash
   cp .env.example .env
   ```
   Set a strong random `SECRET_KEY` and your `DB_PASSWORD`.

5. **Run migrations & seed demo data:**
   ```bash
   python manage.py migrate
   python manage.py seed_data
   ```

6. **Run the automated test suite:**
   ```bash
   python manage.py test
   ```

7. **Start the development server:**
   ```bash
   python manage.py runserver
   ```

### Seeded Demo Accounts

| Role | Username | Password | Scope |
| :--- | :--- | :--- | :--- |
| Admin | `admin` | `Admin@12345` | Full institution |
| Sub Admin | `subadmin_cs` | `SubAdmin@12345` | Computer Science (`CS`) |
| Sub Admin | `subadmin_ee` | `SubAdmin@12345` | Electrical (`EE`) & Mechanical (`ME`) |
| Normal User | `alice`, `bob`, `charlie` | `User@12345` | `CS` |
| Normal User | `diana`, `edward`, `fiona` | `User@12345` | `EE` |
| Normal User | `george`, `hannah` | `User@12345` | `ME` |

---

## Screenshots

Verified UI screenshots captured across all three roles are stored in `docs/screenshots/`:

| View | Path |
| :--- | :--- |
| Admin Dashboard (Chart.js) | [admin_dashboard.png](docs/screenshots/admin_dashboard.png) |
| Kanban Board & Task Detail Modal | [kanban_board_modal.png](docs/screenshots/kanban_board_modal.png) |
| Sub Admin Department Dashboard | [subadmin_dashboard.png](docs/screenshots/subadmin_dashboard.png) |
| Normal User Dashboard | [user_dashboard.png](docs/screenshots/user_dashboard.png) |
| Normal User Board (Done-Only Scope) | [user_board_done_only.png](docs/screenshots/user_board_done_only.png) |

---

## Deployment Guide: PythonAnywhere (Free Tier + Free MySQL)

PythonAnywhere's free Beginner tier includes hosting for one Django web app and a free MySQL database.

1. **Create Account & Open Bash Console:**
   - Sign up at [https://www.pythonanywhere.com](https://www.pythonanywhere.com) and open a **Bash** console.

2. **Upload or Clone Your Code:**
   ```bash
   git clone <your-repo-url> ~/institution-kanban
   cd ~/institution-kanban
   ```

3. **Create Virtualenv & Install Dependencies:**
   ```bash
   mkvirtualenv --python=/usr/bin/python3.11 kanban-venv
   pip install -r requirements.txt
   ```
   *(PythonAnywhere includes MySQL client headers, so `mysqlclient` installs smoothly.)*

4. **Create Free MySQL Database in PythonAnywhere:**
   - Go to the **Databases** tab in PythonAnywhere.
   - Set a MySQL password and create a database named `<yourusername>$institution_kanban`.
   - Note your MySQL host (`<yourusername>.mysql.pythonanywhere-services.com`) and username (`<yourusername>`).

5. **Create `.env` in `~/institution-kanban/.env`:**
   ```env
   SECRET_KEY=<generate-a-long-random-secret-key>
   DEBUG=False
   ALLOWED_HOSTS=<yourusername>.pythonanywhere.com
   CSRF_TRUSTED_ORIGINS=https://<yourusername>.pythonanywhere.com
   USE_HTTPS=True
   DB_NAME=<yourusername>$institution_kanban
   DB_USER=<yourusername>
   DB_PASSWORD=<your-pythonanywhere-mysql-password>
   DB_HOST=<yourusername>.mysql.pythonanywhere-services.com
   DB_PORT=3306
   ```

6. **Run Migrations, Collect Static Files, and Seed/Create Admin:**
   ```bash
   cd ~/institution-kanban
   python manage.py migrate
   python manage.py collectstatic --noinput
   python manage.py createsuperuser
   # Optional demo dataset:
   # python manage.py seed_data
   ```

7. **Configure the Web App (WSGI & Static Files):**
   - Open the **Web** tab -> **Add a new web app** -> **Manual configuration** -> **Python 3.11**.
   - Set **Virtualenv** path to `/home/<yourusername>/.virtualenvs/kanban-venv`.
   - Edit the **WSGI configuration file** to point to `config.wsgi`:
     ```python
     import os
     import sys

     path = '/home/<yourusername>/institution-kanban'
     if path not in sys.path:
         sys.path.insert(0, path)

     os.environ['DJANGO_SETTINGS_MODULE'] = 'config.settings'

     from django.core.wsgi import get_wsgi_application
     application = get_wsgi_application()
     ```
   - Under **Static files**, add:
     - URL `/static/` -> Directory `/home/<yourusername>/institution-kanban/staticfiles`
     - URL `/media/` -> Directory `/home/<yourusername>/institution-kanban/media`

8. **Reload & Verify:**
   - Click **Reload** on the **Web** tab and visit `https://<yourusername>.pythonanywhere.com/`.
