# 📔 My Diary

A private, multi-user journaling app with a warm paper-diary interface.

## ✨ Features

**Writing**
- Ordered text and media blocks in every entry
- Mood and tags
- Debounced autosave

**Organizing**
- Categories and search
- Paginated archive
- Calendar activity heatmap

**Privacy and security**
- Per-user entries and file storage
- Passwords hashed with Argon2/bcrypt, recovery answers hashed too
- Media type and size validation

**Extras**
- Dark mode
- JSON export and import

## 🚀 Getting Started

You need Python 3 installed. Run all commands from the project root.

### 1. Install dependencies

```bash
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r backend/requirements.txt
```

On Windows, use `python` instead of `python3`.

### 2. Start the backend

```bash
uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```

### 3. Start the frontend

Open a second terminal:

```bash
python3 -m http.server 5173 --directory frontend
```

### 4. Open the app

| Service  | URL                        |
|----------|----------------------------|
| App      | http://localhost:5173      |
| API docs | http://localhost:8000/docs |

## 🗄️ Database

SQLite is used by default (`backend/diary.db`). Tables are created automatically on startup.

For deployment, set `DATABASE_URL` to a PostgreSQL URL:

```bash
export DATABASE_URL="postgresql://user:password@localhost:5432/diary"
```

### Migrations

The SQLAlchemy metadata lives in `backend/database.py`, and Alembic is configured in `backend/alembic.ini`.

```bash
cd backend
alembic revision --autogenerate -m "describe your change"
alembic upgrade head
```

### Reset the development database

Delete `backend/diary.db` and restart the backend.

> **Warning:** this permanently deletes all entries in that database.

## 🧪 Tests

```bash
pytest -q
```
