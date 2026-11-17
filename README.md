# QMIS ERP — Queen Mira International School

Campus-scoped school ERP: academics, admissions / front office, finance, HR, operations, and audit.

| Layer | Stack |
|---|---|
| Frontend | React 19 + Vite + Tailwind (`src/` at repo root) |
| Backend | FastAPI + SQLAlchemy + Alembic (`backend/`) |
| Database | PostgreSQL (production); SQLite used in many local tests |
| Deploy | GitHub Actions → AWS ECR / ECS (`.github/workflows/deploy-aws-ecs.yml`) |

> Pushing to `heuristic/main` **auto-deploys production**. Do not push without deployment approval.

---

## Repository structure

```text
.
├── src/                 # React frontend (pages, routes, services, shared Common/)
├── public/              # Static assets
├── backend/             # FastAPI API, models, services, alembic, tests
├── docs/                # Organised product / technical / audit documentation
├── reports/             # Daily manager reports only (work + testing)
├── deploy/              # Deployment helpers
├── local/               # Local-only credentials/archives (gitignored)
├── package.json         # Frontend dependencies
└── .github/workflows/   # CI/CD (ECS deploy on main)
```

Frontend is intentionally at the **repo root** (not `frontend/`) so Vite, Docker, and ECS paths stay stable. Backend already follows `app/api`, `models`, `services`, `permissions`, etc.

---

## Local setup

### Backend

```bat
cd backend
setup-local.bat
run-local.bat
```

API docs: `http://127.0.0.1:8000/docs`  
See `backend/README.md`.

### Frontend

```bat
npm install
npm run dev
```

Production build: `npm run build`

---

## Testing

```bat
cd backend
python -m pytest tests/ -q
```

Latest counts are recorded in [`reports/testing-report.md`](reports/testing-report.md).

---

## Documentation

Start here: **[`docs/README.md`](docs/README.md)**

| Area | Path |
|---|---|
| Client requirements | `docs/01_Client_Requirements/` |
| Product / manuals | `docs/02_Product_Documentation/` |
| Architecture / API / DB | `docs/03_Technical_Documentation/` |
| Role workflows | `docs/04_Role_Workflows/` |
| Daily process | `reports/daily-work-report.md` + `docs/05_Daily_Process_Documentation/` |
| Testing / UAT | `docs/06_Testing_And_QA/` |
| Deploy / DevOps | `docs/07_Deployment_And_DevOps/` |
| Audits / release reports | `docs/08_Audit_And_Reports/` |
| Organisation report | `docs/08_Audit_And_Reports/Repository_Organisation_Report.md` |

---

## Deployment

- Workflow: `.github/workflows/deploy-aws-ecs.yml`
- Guide notes: `docs/07_Deployment_And_DevOps/`
- Production remote: `heuristic` → `https://github.com/Heuristic-Labs/QMIS.git`

---

## Security notes

- Never commit `.env`, credentials Excel/CSV, or `local/credentials/*`
- Staff login spreadsheets belong only under local archives (gitignored)
