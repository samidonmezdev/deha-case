# Deha — Task Management App

Laravel 12 REST API + Next.js 16 frontend with shadcn/ui.

## Features

- JWT-style token auth via Laravel Sanctum
- Task CRUD (create, read, update, delete)
- Filter by **status** (`pending` / `in_progress` / `completed`) and **priority** (`low` / `medium` / `high`)
- Pagination
- Protected routes

---

## Tech Stack

| Layer | Tech |
|---|---|
| Backend | PHP 8.2, Laravel 12, Sanctum, SQLite (dev) / MySQL (Docker) |
| Frontend | Next.js 16, TypeScript, Tailwind CSS, shadcn/ui |
| DevOps | Docker, Docker Compose, nginx, php-fpm |

---

## Quick Start — Local (without Docker)

### Prerequisites

- PHP 8.2+, Composer 2+
- Node.js 20+, npm 10+

### Backend

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve          # http://localhost:8000
```

### Frontend

```bash
cd frontend
npm install
cp .env.local.example .env.local   # or create manually
npm run dev                # http://localhost:3000
```

`.env.local`:
```
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

---

## Quick Start — Docker

### Prerequisites

- Docker 24+ and Docker Compose v2

```bash
# 1. Clone and enter the repo
git clone <repo-url> deha && cd deha

# 2. Create root .env
cp .env.example .env
# Edit APP_KEY — generate with:
#   cd backend && php artisan key:generate --show

# 3. Build and start
docker compose up --build

# Services
# API  → http://localhost:8000
# App  → http://localhost:3000
```

Stop:
```bash
docker compose down
```

Full reset (delete volumes):
```bash
docker compose down -v
```

---

## API Endpoints

All task endpoints require `Authorization: Bearer <token>` header.

| Method | URL | Description |
|---|---|---|
| POST | `/api/auth/register` | Register |
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/logout` | Logout |
| GET | `/api/auth/me` | Current user |
| GET | `/api/tasks` | List tasks (filter: `?status=&priority=`) |
| POST | `/api/tasks` | Create task |
| GET | `/api/tasks/{id}` | Get task |
| PUT | `/api/tasks/{id}` | Update task |
| DELETE | `/api/tasks/{id}` | Delete task |

### Example — Create Task

```bash
curl -X POST http://localhost:8000/api/tasks \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Fix login bug",
    "priority": "high",
    "status": "in_progress",
    "due_date": "2026-05-01"
  }'
```

---

## Project Structure

```
deha/
├── docker-compose.yml
├── .env.example
├── backend/                  # Laravel 12
│   ├── app/
│   │   ├── Http/Controllers/Api/
│   │   │   ├── AuthController.php
│   │   │   └── TaskController.php
│   │   ├── Models/
│   │   │   ├── Task.php
│   │   │   └── User.php
│   │   ├── Http/Requests/
│   │   └── Http/Resources/
│   ├── routes/api.php
│   └── docker/
│       ├── nginx.conf
│       ├── php.ini
│       └── entrypoint.sh
└── frontend/                 # Next.js 16
    └── src/
        ├── app/
        │   ├── (auth)/login/
        │   ├── (auth)/register/
        │   └── dashboard/
        ├── components/tasks/
        │   ├── TaskCard.tsx
        │   ├── TaskFormDialog.tsx
        │   ├── TaskFilters.tsx
        │   └── DeleteConfirmDialog.tsx
        ├── contexts/AuthContext.tsx
        ├── lib/
        │   ├── api.ts
        │   ├── tasks.ts
        │   └── task-utils.ts
        └── types/task.ts
```
