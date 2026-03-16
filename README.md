# VenkatTech AI Studio

Enterprise AI Face Swap Platform — multi-tenant model management with GPU-accelerated processing.

## Architecture

```
Frontend (React + Vite + TailwindCSS)
        │
        ▼
FastAPI Backend (JWT Auth, RBAC)
        │
 ┌──────┼─────────────┐
 │      │              │
 ▼      ▼              ▼
MongoDB Atlas   Redis Queue   Azure Blob Storage
(metadata)      (jobs)        (ZIP models + images)
        │
        ▼
GPU Workers (face swap processing)
```

## Quick Start

### Prerequisites
- Node.js 20+
- Python 3.12+
- MongoDB Atlas account
- Redis (local or cloud)
- Azure Storage account (optional for dev)

### 1. Frontend

```bash
cd frontend
npm install
npm run dev
```

Opens at `http://localhost:5173`

### 2. Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp ../.env.example .env  # Edit with your credentials
uvicorn main:app --reload --port 8000
```

### 3. Docker (Full Stack)

```bash
cp .env.example .env  # Edit with your credentials
docker compose up --build
```

## Demo Accounts

| Role    | Email                    | Password   |
|---------|--------------------------|------------|
| Admin   | admin@venkattech.com     | admin123   |
| Company | company@venkattech.com   | company123 |
| User    | user@venkattech.com      | user123    |

## Features

### User Roles
- **Admin**: User management, company management, model approval, activity logs, API keys
- **Company**: Upload AI model ZIPs (up to 10GB via Azure SAS), manage company models
- **User**: Generate face swaps, select company/model/avatar, track job progress

### Model Upload Flow
1. Company requests SAS upload URL from FastAPI
2. Frontend uploads ZIP directly to Azure Blob Storage (bypasses backend)
3. Company confirms upload with metadata
4. Admin reviews and approves/rejects in admin panel
5. Only approved models visible to users

### Face Swap Generation
1. User views photo guidelines popup
2. Uploads source image
3. Selects company → model → avatar (gender + origin)
4. Confirms and generates — job pushed to Redis queue
5. GPU worker processes asynchronously
6. User sees result in dashboard (persists across login/logout)

### Languages
English, German (Deutsch), Georgian (ქართული)

## Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Frontend   | React 19, Vite, JavaScript (JSX), Tailwind |
| Backend    | FastAPI, Motor (async MongoDB)      |
| Database   | MongoDB Atlas                       |
| Queue      | Redis + BullMQ                      |
| Storage    | Azure Blob Storage                  |
| Auth       | JWT + bcrypt                        |
| Deploy     | Docker, Azure                       |

## Project Structure

```
venkattech-ai-studio/
├── frontend/
│   ├── src/
│   │   ├── components/       # reusable UI (common + layout)
│   │   ├── features/         # feature modules (auth, dashboard, profile, ...)
│   │   ├── context/          # React context providers
│   │   ├── routes/           # route configuration
│   │   ├── styles/           # theme.css + globals.css
│   │   ├── services/         # API service layer (FastAPI calls)
│   │   ├── hooks/            # React hooks (auth context)
│   │   ├── utils/            # Formatters, helpers
│   │   ├── locales/          # en.json, de.json, ka.json
│   │   ├── App.jsx           # Root with providers
│   │   └── main.jsx          # App entry
│   └── package.json
├── backend/
│   ├── app/
│   │   ├── routers/          # auth, models, avatars, jobs, admin
│   │   ├── middleware/        # JWT auth, rate limiting
│   │   ├── services/         # GPU worker
│   │   └── config.py         # Settings, database
│   ├── main.py
│   └── requirements.txt
├── docker/                   # Dockerfiles
├── docker-compose.yml
└── .env.example
```

## Security

- JWT authentication on all protected routes
- Role-based access control (admin, company, user)
- Rate limiting middleware (60 req/min per IP)
- File validation (ZIP only, 10GB max)
- Model ZIPs never accessible to end users
- SAS tokens with 2-hour expiry for uploads
- XSS protection via React's built-in escaping
- CORS restricted to allowed origins

## Theme Customization

All colors controlled via CSS variables in `frontend/src/index.css`:

```css
:root {
  --primary-color: #676767;
  --secondary-color: #090909;
  --text-color: #ffffff;
  --background-color: #ebebeb;
}
```

Change these to update the entire UI instantly.
