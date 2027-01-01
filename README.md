# GRC Audit Shield

![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.109-009688?logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow)

A **Governance, Risk, and Compliance (GRC)** audit and security operations platform built with **React, TypeScript, Vite, shadcn/ui**, and **FastAPI + PostgreSQL**.

> **Project Status:** Core UI modules (10+ views with a deep gunmetal glassmorphism theme) and 7 FastAPI backend API modules are implemented. Frontend-to-backend API integration, authentication UI, Alembic migrations, and backend tests are currently in progress (see [Current Implementation Status](#-current-implementation-status)).

---

## 📋 Table of Contents

- [Current Implementation Status](#-current-implementation-status)
- [Architecture](#-architecture)
- [Features](#-features)
- [Quick Start](#-quick-start)
- [API Overview](#-api-overview)
- [Testing & Quality Checks](#-testing--quality-checks)
- [Deployment](#-deployment)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)

---

## 📊 Current Implementation Status

| Area | Implemented | Pending / In Progress |
| :--- | :--- | :--- |
| **Frontend UI** | Overview dashboard, Compliance, ITGC (Change Management & SoD), Risk Assessment, Vulnerability Management, Evidence Management, Audit Trail, Reporting Suite (Custom Builder, Templates, Security Reports), SOC Dashboard, Settings & Administration, Global Search (`Cmd+K`), AI Assistant Drawer | Wire pages to live API (`src/lib/api.ts`), add `axios` dependency, build `/login` & `/register` views, align top-navbar links (`/risk-assessment`, `/reporting`) |
| **Backend API** | FastAPI app with `/health`, JWT auth + RBAC (`admin`, `auditor`, `viewer`), CRUD/routers for Auth, Compliance, ITGC, Risk, Vulnerabilities, Evidence uploads (local/S3), and Audit Trail | Alembic DB migrations, `pytest` backend test suite, audit logging hooks across domain routes, SOC/Reporting/Settings API endpoints |
| **DevOps & CI/CD** | Multi-stage monolithic `Dockerfile`, `docker-compose.yml` (Postgres + Redis + Backend + Frontend), `railway.json`, `.github/workflows/ci.yml`, `.github/workflows/deploy.yml`, `DEPLOYMENT.md` | Standardize Uvicorn module path (`backend.main:app`), verify CI secrets (`RAILWAY_TOKEN`) and production environment setup |

---

## 🏗️ Architecture

GRC Audit Shield is structured as a decoupled React SPA and FastAPI REST service that can also be packaged as a single monolithic container (Nginx serving the compiled Vite bundle and proxying `/api` and `/health` to Uvicorn):

- **Frontend:** React 18.3, TypeScript 5.8, Vite 5.4, Tailwind CSS, shadcn/ui (Radix UI), TanStack Query, React Router v6, Recharts, `@hello-pangea/dnd`, `@react-pdf/renderer`, and `xlsx`
- **Backend:** FastAPI 0.109, Python 3.11, SQLAlchemy 2.0, Pydantic v2, JWT (`python-jose`), bcrypt (`passlib`)
- **Database & Infra:** PostgreSQL 16, Redis 7 (in Docker Compose), local file storage with optional AWS S3 (`boto3`)
- **Deployment Targets:** Docker / Docker Compose, Railway (`Dockerfile` + `railway.json`), or separate Vercel frontend + Railway backend

---

## ✨ Features

### Frontend Modules
- **Executive Overview (`/`)**: KPI summary cards, compliance ring, framework breakdown, recent activities, and risk trend chart
- **Compliance Management (`/compliance`)**: Framework tracking (HIPAA, PCI-DSS, SOC 2, ISO 27001, NIST) with control category breakdowns and assessment status
- **IT General Controls (`/itgc`)**: Change management logs with config diffs and Segregation of Duties (SoD) conflict tracking
- **Risk Assessment (`/risk-assessment`)**: Risk register, interactive likelihood/impact matrix, treatment tracking, and mitigation details
- **Vulnerability Management (`/vulnerabilities`)**: CVE tracking with CVSS scoring, affected assets, remediation timelines, and patch guidance
- **Evidence Management (`/evidence`)**: Hierarchical framework/control evidence explorer and upload modal
- **Audit Trail (`/audit-trail`)**: Filterable security/compliance event logs with severity, IP, and detail drawer
- **Reporting & Analytics (`/reporting/*`)**: Reporting dashboard, drag-and-drop Custom Report Builder, Scheduled Reports, Report History, and Security Reports (SOC 2, ISO 27001, NIST CSF, PCI-DSS)
- **SOC Dashboard (`/soc`)**: Live alert feed, threat map, control status matrix, vulnerability velocity chart, risk gauge, active scans, incident response, and playbooks
- **Administration & Utilities (`/settings`, `Cmd+K`)**: User management, integrations, compliance/risk settings, global command search, and interactive AI Assistant drawer

### Backend Capabilities
- **Authentication & RBAC**: User registration, login, token refresh, and role enforcement (`admin`, `auditor`, `viewer`) via JWT bearer tokens
- **Domain Persistence**: SQLAlchemy models for users, frameworks, requirements, assessments, IT controls, control tests, risks, mitigations, vulnerabilities, patch records, evidence metadata, and audit logs
- **Evidence File Storage**: Configurable local filesystem or AWS S3 storage (`STORAGE_TYPE=local|s3`) with file extension and upload size validation

---

## 🚀 Quick Start

### Prerequisites
- **Node.js 20+** and `npm`
- **Python 3.11+** and PostgreSQL 16 (or **Docker + Docker Compose**)

### Option 1: Docker Compose

1. **Clone the repository**
   ```bash
   git clone https://github.com/Razinger-Joe/GRC-AUDIT-SHIELD.git
   cd GRC-AUDIT-SHIELD
   ```

2. **Prepare environment files**
   ```bash
   cp backend/.env.example backend/.env
   cp .env.local.example .env.local
   ```
   Update `backend/.env` with a secure `SECRET_KEY` (e.g., `openssl rand -hex 32`).

3. **Start services**
   ```bash
   docker-compose up -d
   ```

4. **Open the application**
   - **Frontend:** http://localhost:8080
   - **Backend API:** http://localhost:8000
   - **Swagger UI:** http://localhost:8000/api/docs
   - **Health Check:** http://localhost:8000/health

> **Note:** `backend/main.py` uses package-relative imports (`from .config import settings`). Launch Uvicorn from the repository root (`uvicorn backend.main:app --reload --port 8000`) rather than inside `backend/` (updating `Dockerfile` / `docker-compose.yml` to match is tracked in the status table above).

### Option 2: Local Development (Without Docker)

#### Backend Setup
From the repository root:
```bash
# Create and activate a virtual environment
python -m venv venv
# Linux/macOS: source venv/bin/activate
# Windows PowerShell: .\venv\Scripts\Activate.ps1

# Install dependencies
pip install -r backend/requirements.txt

# Configure environment variables
cp backend/.env.example backend/.env
# Edit backend/.env with your PostgreSQL DATABASE_URL and SECRET_KEY

# Run the API server from the repository root (tables are auto-created on startup)
uvicorn backend.main:app --reload --port 8000
```

#### Frontend Setup
```bash
# Install dependencies
npm ci

# Configure frontend environment
cp .env.local.example .env.local
# Default VITE_API_URL=http://localhost:8000

# Start Vite dev server
npm run dev
```

---

## 📚 API Overview

Interactive documentation is served automatically by FastAPI when the backend is running:
- **Swagger UI:** http://localhost:8000/api/docs
- **ReDoc:** http://localhost:8000/api/redoc

### Implemented Endpoint Groups

| Module | Prefix | Key Endpoints |
| :--- | :--- | :--- |
| **System** | `/` | `GET /health`, `GET /` |
| **Authentication** | `/api/auth` | `POST /register`, `POST /login`, `POST /refresh`, `GET /me` |
| **Compliance** | `/api/compliance` | `GET /frameworks`, `GET /frameworks/{id}`, `POST /frameworks`, `POST /requirements`, `GET /assessments`, `POST /assessments`, `PATCH /assessments/{id}` |
| **ITGC** | `/api/itgc` | `GET /controls`, `GET /controls/{id}`, `POST /controls`, `POST /tests`, `GET /controls/{id}/tests` |
| **Risk** | `/api/risks` | `GET /`, `GET /{id}`, `POST /`, `PATCH /{id}`, `POST /mitigations`, `GET /{id}/mitigations` |
| **Vulnerabilities** | `/api/vulnerabilities` | `GET /`, `GET /{id}`, `POST /`, `PATCH /{id}`, `POST /patches`, `GET /{id}/patches` |
| **Evidence** | `/api/evidence` | `POST /upload`, `GET /`, `DELETE /{id}` |
| **Audit Trail** | `/api/audit` | `GET /logs`, `GET /user/{user_id}/activity` |

---

## 🧪 Testing & Quality Checks

### Frontend
```bash
# Run unit/component tests (Vitest + Testing Library)
npm run test

# Lint TypeScript/React code
npm run lint

# Build production bundle
npm run build
```

### Backend
```bash
cd backend

# Linting & type checking
flake8 .
black --check .
mypy . --ignore-missing-imports

# Run pytest (test suite pending implementation)
pytest --cov=.
```

---

## 📦 Deployment

Production deployment steps for **Railway** (monolithic Docker build via `Dockerfile` and `railway.json`) and **Vercel** (standalone frontend) are documented in [DEPLOYMENT.md](DEPLOYMENT.md).

GitHub Actions workflows are configured in:
- [`.github/workflows/ci.yml`](.github/workflows/ci.yml) — Frontend lint/test/build, backend checks, and Trivy filesystem scan
- [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) — Railway deployment on push to `main`

---

## 📂 Project Structure

```text
GRC-AUDIT-SHIELD/
├── .github/workflows/      # CI/CD and Railway deployment workflows
├── backend/                # FastAPI backend package
│   ├── audit_trail/        # Audit logging model & router
│   ├── auth/               # JWT authentication, RBAC, user model
│   ├── compliance/         # Frameworks, requirements, assessments
│   ├── evidence/           # Evidence upload model & router
│   ├── itgc/               # IT General Controls & control tests
│   ├── models/             # SQLAlchemy BaseModel & TimestampMixin
│   ├── risk/               # Risk register & mitigations
│   ├── utils/              # Local/S3 file storage & pagination helpers
│   ├── vulnerabilities/    # CVEs & patch records
│   ├── config.py           # Pydantic settings
│   ├── database.py         # SQLAlchemy engine & session dependency
│   ├── main.py             # FastAPI entrypoint
│   └── requirements.txt    # Python dependencies
├── src/                    # React + TypeScript frontend
│   ├── components/         # Layout, dashboard, reporting, search, settings, SOC, UI primitives
│   ├── hooks/              # Custom React hooks
│   ├── lib/                # Axios API client (api.ts) & utility helpers
│   ├── pages/              # Route pages (Overview, Compliance, ITGC, Risk, Vulns, Evidence, Audit, Reporting, Settings, SOC)
│   ├── test/               # Vitest setup & base test
│   └── utils/              # PDF & Excel export utilities
├── DEPLOYMENT.md           # Production deployment guide
├── Dockerfile              # Monolithic production container (Nginx + FastAPI)
├── Dockerfile.frontend     # Frontend dev container
├── docker-compose.yml      # Local stack (Postgres, Redis, Backend, Frontend)
├── railway.json            # Railway builder & restart configuration
└── README.md               # Project documentation
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes using [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📝 License

Licensed under the MIT License (see repository license settings; add a `LICENSE` file before public release if not yet present).

## 👥 Author

- **Razinger Joe** — [@Razinger-Joe](https://github.com/Razinger-Joe)
