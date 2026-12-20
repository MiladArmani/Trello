# 🗂️ Django Trello Clone

A modular Trello-like task management system built with **Django + Django REST Framework**.
Supports **workspaces, boards, tasks, labels, JWT authentication, reports, PostgreSQL, Docker, and Swagger docs**.

---

## 🚀 Features

- 🔑 **Authentication** with JWT (register, login, refresh token)
- 👥 **Workspaces** with member roles (Owner, Admin, Member)
- 📌 **Boards** inside each workspace
- ✅ **Tasks** with status (To Do, Doing, Done, Suspend)
- 🏷️ **Labels** for task categorization (Bug Fix, R&D, Feature, etc.)
- 📊 **Reports** (tasks by status & labels)
- 📝 **Swagger API Docs** with drf-spectacular
- 🐘 **PostgreSQL** as database
- 🐳 **Dockerized** for easy deployment
- 🧪 **Tests** with pytest

---

## 🛠️ Installation (Local)

1. Clone the repository:

   ```bash
   git clone https://github.com/MiladArmani/Trello.git
   cd Trello
   ```

2. Create a Conda environment and install dependencies:

   ```bash
   conda create -n trello-clone python=3.11 -y
   conda activate trello-clone
   pip install -r requirements.txt
   ```

3. Set the database environment variables (the same values are listed in `POSTGRES.txt`):

   ```env
   POSTGRES_DB=trello_db
   POSTGRES_USER=trello_user
   POSTGRES_PASSWORD=trello_pass
   POSTGRES_HOST=localhost
   POSTGRES_PORT=5432
   ```

   The settings read these values with `os.getenv`, so export them in your shell before running the project.
   When `POSTGRES_HOST` is set, the project uses PostgreSQL. Without it, the project falls back to SQLite (`db.sqlite3`), which needs no extra setup.

4. Run migrations:

   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. Create a superuser:

   ```bash
   python manage.py createsuperuser
   ```

6. Run the server:

   ```bash
   python manage.py runserver
   ```

---

## 🐳 Run with Docker

1. Build and start the containers:

   ```bash
   docker-compose build
   docker-compose up
   ```

2. Access:

   - Admin panel → http://localhost:8000/admin/
   - Swagger Docs → http://localhost:8000/api/docs/swagger/
   - Redoc Docs → http://localhost:8000/api/docs/redoc/

---

## 🔐 Authentication

- Register: `POST /api/accounts/register/`
- Login: `POST /api/accounts/login/`
- Refresh: `POST /api/accounts/refresh/`

All protected endpoints require the header:

```
Authorization: Bearer <access_token>
```

---

## 🔗 API Endpoints

| Resource | Endpoint | Description |
|---|---|---|
| Workspaces | `/api/workspaces/` | List / create workspaces |
| Workspace | `/api/workspaces/{id}/` | Retrieve / update / delete a workspace |
| Invite | `/api/workspaces/{id}/invite/` | Invite a member to a workspace |
| Boards | `/api/boards/{workspace_id}/` | List / create boards in a workspace |
| Board | `/api/boards/{workspace_id}/{board_id}/` | Retrieve / update / delete a board |
| Tasks | `/api/boards/{workspace_id}/{board_id}/tasks/` | List / create tasks in a board |
| Task | `/api/boards/{workspace_id}/{board_id}/tasks/{id}/` | Retrieve / update / delete a task |
| Labels | `/api/boards/{workspace_id}/{board_id}/labels/` | List / create labels in a board |
| Label | `/api/boards/{workspace_id}/{board_id}/labels/{id}/` | Retrieve / update / delete a label |
| Reports | `/api/boards/{workspace_id}/{board_id}/reports/` | Tasks grouped by status and labels |

---

## 📊 Reports

- Board Reports: `GET /api/boards/{workspace_id}/{board_id}/reports/`

Returns tasks grouped by status and labels.

---

## 🧪 Running Tests

Run all tests with:

```bash
pytest -v
```

---

## 📁 Project Structure

```
Trello/
│── Trello/          # Project settings (settings.py, urls.py, wsgi.py)
│── accounts/        # User & Auth
│── workspaces/      # Workspaces & Members
│── boards/          # Boards inside workspaces
│── tasks/           # Tasks & Labels
│── labels/          # Label routes
│── tests/           # Pytest test cases
│── logs/            # Application logs
│── ERD.txt          # Entity-relationship description
│── Dockerfile
│── docker-compose.yml
│── requirements.txt
│── manage.py
```

---

## 📖 API Documentation

- Swagger UI → `/api/docs/swagger/`
- Redoc UI → `/api/docs/redoc/`

---

## 🧰 Tech Stack

- **Backend:** Django, DRF
- **Database:** PostgreSQL
- **Auth:** JWT (SimpleJWT)
- **Docs:** drf-spectacular
- **Containerization:** Docker & Docker Compose
- **Testing:** Pytest
- **Env Manager:** Conda

---
