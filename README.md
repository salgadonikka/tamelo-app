# Tamelo — The Procrastinator's To Do List

A weekly task planner with circular day markers that track planned, in-progress, and completed work across a rolling calendar view.

This is a monorepo containing the React frontend and ASP.NET Core backend, deployed via GitHub Actions.

---

## Repository Structure

```
TameloApp/
├── frontend/
│   └── tameloapp/        # React + TypeScript + Vite (Cloudflare Pages)
├── backend/
│   ├── Tamelo.Api/       # ASP.NET Core 10 Web API (Azure App Service)
│   ├── docker-compose.yml
│   └── Tamelo.slnx       # Solution file (excludes Aspire projects)
└── .github/
    └── workflows/
        ├── deploy-frontend.yml
        └── deploy-backend.yml
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Backend | ASP.NET Core 10, Clean Architecture, MediatR, EF Core |
| Database | PostgreSQL (hosted separately) |
| Auth | Supabase Auth (JWT — OIDC/JWKS) |
| Frontend hosting | Cloudflare Pages |
| Backend hosting | Azure App Service (via Azure Container Registry) |

---

## Local Development

### Prerequisites

- Node.js 20+
- .NET SDK 10
- Docker (for the local PostgreSQL instance)
- A Supabase project (auth only — no Supabase database is used)

### 1. Start the database

```bash
cd backend
docker compose up -d
```

### 2. Start the backend

```bash
cd backend/Tamelo.Api/src/Web
dotnet watch run
```

API runs at `https://localhost:5001`. Interactive docs at `https://localhost:5001/api`.

### 3. Start the frontend

Create `frontend/tameloapp/.env`:

```env
VITE_SUPABASE_URL="https://<your-project-ref>.supabase.co"
VITE_SUPABASE_PUBLISHABLE_KEY="sb_publishable_..."
VITE_API_URL="https://localhost:5001"
```

```bash
cd frontend/tameloapp
npm install
npm run dev
```

App runs at `http://localhost:8080`.

---

## CI / CD

Both workflows are triggered manually (`workflow_dispatch`) and can be switched to auto-trigger on `push` to `main` by uncommenting the `on: push` block at the top of each file.

| Workflow | File | Deploys to |
|---|---|---|
| Deploy Frontend | `.github/workflows/deploy-frontend.yml` | Cloudflare Pages |
| Deploy Backend | `.github/workflows/deploy-backend.yml` | Azure App Service via ACR |

### Required GitHub Secrets

#### Frontend

| Secret | Description |
|---|---|
| `CLOUDFLARE_API_TOKEN` | Cloudflare API token with Pages edit permission |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare account ID |
| `CF_PAGES_PROJECT_NAME` | Cloudflare Pages project name |
| `VITE_API_URL` | Base URL of the deployed backend API |
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase publishable API key |

#### Backend

| Secret | Description |
|---|---|
| `AZURE_CREDENTIALS` | Azure service principal JSON (`az ad sp create-for-rbac`) |
| `ACR_REGISTRY` | ACR hostname, e.g. `myregistry.azurecr.io` |
| `ACR_NAME` | ACR resource name (without `.azurecr.io`) |

---

## Running Tests

### Backend

```bash
# All tests except Playwright E2E
cd backend
dotnet test --filter "FullyQualifiedName!~AcceptanceTests"

# Individual test projects
dotnet test backend/Tamelo.Api/tests/Application.UnitTests
dotnet test backend/Tamelo.Api/tests/Domain.UnitTests
dotnet test backend/Tamelo.Api/tests/Application.FunctionalTests
dotnet test backend/Tamelo.Api/tests/Infrastructure.IntegrationTests  # requires Docker
```

### Frontend

```bash
cd frontend/tameloapp
npm test
```

---

## Database Migrations

```bash
# From backend/Tamelo.Api/src/Infrastructure/
dotnet ef migrations add <MigrationName> --startup-project ../Web
dotnet ef database update --startup-project ../Web
```

Two connection strings are used: `Tamelo.ApiDb` for the running API and `Tamelo.Direct` for the EF Core CLI.
