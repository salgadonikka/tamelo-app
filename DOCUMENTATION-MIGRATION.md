# Tamelo — PostgREST to ASP.NET Core Web API Migration

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture Before and After](#2-architecture-before-and-after)
3. [Authentication Flow](#3-authentication-flow)
4. [Backend Changes — Tamelo.Api](#4-backend-changes--tameloapi)
5. [Frontend Changes — tameloapp](#5-frontend-changes--tameloapp)
6. [API Contract Reference](#6-api-contract-reference)
7. [Known Issues Encountered and Resolutions](#7-known-issues-encountered-and-resolutions)
8. [Remaining Supabase Footprint](#8-remaining-supabase-footprint)

---

## 1. Overview

Tamelo was originally built with a Node/Supabase stack where the React frontend talked directly to **PostgREST** — the auto-generated REST API that Supabase exposes over its PostgreSQL database. This worked well for rapid prototyping but had several limitations:

- Business logic was scattered across SQL Row Level Security (RLS) policies and client-side code.
- There was no central place to enforce validation, record history, or apply domain rules.
- The frontend had direct knowledge of the database schema (table names, column names, foreign key shapes).
- Adding a mobile app or a second client would require duplicating all that logic.

The migration replaced PostgREST with an **ASP.NET Core 10 Web API** (`Tamelo.Api`) using Clean Architecture, MediatR, and EF Core. Supabase is **retained only for authentication** — it issues JWTs which the API validates.

### What did not change

- **Supabase Auth** — sign-up, sign-in (email/password and Google OAuth), session management, and token refresh all still go through Supabase directly from the frontend.
- **React + TypeScript frontend** — the UI components, routing, and state structure are unchanged.
- **PostgreSQL** — the database engine is still PostgreSQL, now managed via EF Core migrations instead of Supabase SQL migrations.

---

## 2. Architecture Before and After

### Before

```
Browser (React)
    │
    ├─── Supabase Auth SDK  ──────────────────► Supabase Auth (JWT issue)
    │
    └─── Supabase JS Client (supabase.from()) ► PostgREST ──► PostgreSQL
                                                 (RLS enforces user isolation)
```

- Data access: `supabase.from('tasks').select(...)`, `.insert(...)`, `.update(...)`, `.delete(...)`
- Auth enforcement: Row Level Security policies on each table
- Schema migrations: SQL files in `tameloapp/supabase/migrations/`
- Markers were fetched in a separate query after loading tasks

### After

```
Browser (React)
    │
    ├─── Supabase Auth SDK  ──────────────────► Supabase Auth (JWT issue)
    │
    └─── fetch() via apiClient.ts ───────────► Tamelo.Api (ASP.NET Core)
              (Bearer: <Supabase JWT>)              │
                                              JWT validated via JWKS
                                              MediatR → EF Core → PostgreSQL
```

- Data access: `api.get/post/put/patch/delete(path)` from `src/lib/apiClient.ts`
- Auth enforcement: JWT Bearer middleware + `[Authorize]` on every command/query + `UserId` filter in every query handler
- Schema migrations: EF Core migrations in `Tamelo.Api/src/Infrastructure/Data/Migrations/`
- Markers are embedded in the task response (`markers` array), no second fetch needed

---

## 3. Authentication Flow

Authentication is a **split responsibility**: Supabase handles identity, the API handles data.

### Login sequence

```
1. User clicks "Sign in" in React
2. supabase.auth.signInWithPassword() (or signInWithOAuth for Google)
3. Supabase returns { session: { access_token: "<JWT>", ... } }
4. useAuth.tsx stores session in React state and Supabase persists it to localStorage
5. All subsequent API calls:
   a. apiClient.ts calls supabase.auth.getSession() to get the current JWT
   b. Attaches it as Authorization: Bearer <JWT> on every fetch request
   c. Tamelo.Api validates the JWT via OIDC discovery (JWKS endpoint)
   d. ClaimTypes.NameIdentifier is populated from the JWT sub claim
   e. CurrentUser service exposes IUser.Id = the Supabase user UUID
   f. Every EF Core query filters WHERE UserId = @userId
```

### JWT validation in the API

The API uses **OIDC discovery** (not a shared secret). When the `Authority` is set, ASP.NET Core automatically fetches the JWKS endpoint to get the signing keys:

```
Authority: https://<project-ref>.supabase.co/auth/v1
JWKS endpoint (auto-discovered): https://<project-ref>.supabase.co/auth/v1/.well-known/jwks.json
ValidIssuer: https://<project-ref>.supabase.co/auth/v1
ValidAudience: authenticated
```

This is important: newer Supabase projects use asymmetric key signing (RS256/ES256), so there is no shared `JwtSecret` in `appsettings.json`. The old HS256 approach (symmetric shared secret) no longer applies.

---

## 4. Backend Changes — Tamelo.Api

### 4.1 JWT Authentication (`src/Web/DependencyInjection.cs`)

**Before:** HS256 symmetric key validation using a shared Supabase JWT secret.

**After:** RS256/ES256 asymmetric validation via OIDC discovery. The `Authority` property triggers automatic JWKS key fetching — no secret in config.

```csharp
// Before (removed)
options.TokenValidationParameters = new TokenValidationParameters {
    IssuerSigningKey = new SymmetricSecurityKey(
        Encoding.UTF8.GetBytes(jwtSecret))
};

// After
options.Authority = $"{supabaseUrl}/auth/v1";
options.TokenValidationParameters = new TokenValidationParameters {
    ValidateIssuerSigningKey = true,
    ValidateIssuer    = true,
    ValidIssuer       = $"{supabaseUrl}/auth/v1",
    ValidateAudience  = true,
    ValidAudience     = "authenticated",
    ValidateLifetime  = true,
    ClockSkew         = TimeSpan.FromMinutes(5)
};
```

### 4.2 CORS (`src/Web/DependencyInjection.cs`)

Configured to accept requests from the React dev server. Both HTTP and HTTPS variants are listed because the Vite dev server uses HTTP but the API runs on HTTPS — the frontend must point directly at the HTTPS port to avoid preflight redirect failures.

```json
"Cors": {
  "AllowedOrigins": ["http://localhost:8080", "https://localhost:8080"]
}
```

**Important:** `UseHttpsRedirection()` in the middleware pipeline redirects HTTP to HTTPS. CORS preflight requests (`OPTIONS`) are forbidden from following redirects per the CORS spec. The fix is to point the frontend at `https://localhost:5001` directly so no redirect occurs.

### 4.3 Connection Strings (`src/Web/appsettings.json`)

Two separate connection strings for two different use cases:

| Key | Endpoint | Used by |
|---|---|---|
| `Tamelo.ApiDb` | Session pooler (`pooler.supabase.com`) | Runtime API (`dotnet run`) |
| `Tamelo.Migrations` | Direct connection (`db.<ref>.supabase.co`) | EF Core CLI (`dotnet ef`) |

The session pooler requires these extra parameters to prevent Npgsql connection pool / PgBouncer conflicts:
```
Pooling=false;No Reset On Close=true;Enlist=false
```

### 4.4 Design-Time DB Context Factory (`src/Infrastructure/Data/ApplicationDbContextFactory.cs`)

A new `IDesignTimeDbContextFactory<ApplicationDbContext>` implementation was added so the EF Core CLI can run without the full DI container. It reads `appsettings.json` from the `../Web` directory relative to the `Infrastructure` project and uses the `Tamelo.Migrations` connection string.

```csharp
public class ApplicationDbContextFactory : IDesignTimeDbContextFactory<ApplicationDbContext>
{
    public ApplicationDbContext CreateDbContext(string[] args)
    {
        // Reads ../Web/appsettings.json at design time
        // Uses "Tamelo.Migrations" connection string (direct, not pooler)
    }
}
```

The `Infrastructure.csproj` required `Microsoft.EntityFrameworkCore.Design` with `PrivateAssets="all"` for this to work.

### 4.5 Startup — No Auto-Migration (`src/Infrastructure/Data/ApplicationDbContextInitialiser.cs`)

`MigrateAsync()` was commented out and replaced with `CanConnectAsync()`. Migrations are intentionally run manually via CLI, not on startup:

```csharp
// Removed:
// await _context.Database.MigrateAsync();

// Replaced with:
var canConnect = await _context.Database.CanConnectAsync();
```

**Why:** Calling `MigrateAsync()` through the Supabase session pooler (PgBouncer) triggers an Npgsql 10 bug (`ManualResetEventSlim` ObjectDisposedException) caused by sync-over-async execution. The workaround is to generate SQL with `dotnet ef migrations script --idempotent` and apply it via the Supabase SQL Editor (which uses the direct connection).

### 4.6 CreateTask / CreateProject / CreateTaskNote / AddTaskHistoryEvent — Return Full DTOs

All four POST endpoints were originally returning `Created<int>` (just the new entity ID). The frontend was calling `api.post<ApiTask>(...)` expecting a full DTO, but receiving a number — causing `mapTask(42)` to produce a broken object with all fields `undefined`, and the new item to silently fail to appear in the UI.

**Fix pattern** applied uniformly to all four:

| Endpoint | Before | After |
|---|---|---|
| `POST /api/Tasks` | `Created<int>` | `Created<TaskDto>` |
| `POST /api/Projects` | `Created<int>` | `Created<ProjectDto>` |
| `POST /api/TaskNotes` | `Created<int>` | `Created<TaskNoteDto>` |
| `POST /api/Tasks/{id}/history` | `Created<int>` | `Created<TaskHistoryDto>` |

Each command's return type was changed from `IRequest<int>` to `IRequest<XxxDto>`, and the handler now constructs and returns the DTO from the freshly saved entity fields instead of returning `entity.Id`.

### 4.7 TaskNoteDto Field Name Fix (`src/Application/TaskNotes/Queries/GetTaskNotes/TaskNoteDto.cs`)

The DTO had an `UpdatedAt` field but the frontend `ApiTaskNote` interface expected `lastModified`. This caused `note.updatedAt` to be `undefined` for every note fetched from the API. The DTO field was renamed to `LastModified` so it serializes correctly:

```csharp
// Before
public record TaskNoteDto(int Id, int TaskItemId, string Content,
    DateTimeOffset CreatedAt, DateTimeOffset UpdatedAt);

// After
public record TaskNoteDto(int Id, int TaskItemId, string Content,
    DateTimeOffset CreatedAt, DateTimeOffset LastModified);
```

---

## 5. Frontend Changes — tameloapp

### 5.1 New API Client (`src/lib/apiClient.ts`)

A new thin wrapper around `fetch` was created. It:
- Reads the current Supabase session JWT via `supabase.auth.getSession()`
- Attaches it as `Authorization: Bearer <token>` on every request
- Reads the API base URL from `VITE_API_URL` environment variable
- Throws an `Error` on non-2xx responses (with status code and body text)
- Returns `undefined` for `204 No Content` responses

```typescript
export const api = {
  get:    <T>(path: string)                 => request<T>(path),
  post:   <T>(path: string, body: unknown)  => request<T>(path, { method: 'POST',  ... }),
  put:    <T>(path: string, body: unknown)  => request<T>(path, { method: 'PUT',   ... }),
  patch:  <T>(path: string, body?: unknown) => request<T>(path, { method: 'PATCH', ... }),
  delete: <T>(path: string)                => request<T>(path, { method: 'DELETE' }),
};
```

### 5.2 Environment Variables (`.env`)

`VITE_API_URL` was added to point the client at the local API:

```
VITE_SUPABASE_PROJECT_ID="<your-project-ref>"
VITE_SUPABASE_PUBLISHABLE_KEY="sb_publishable_..."
VITE_SUPABASE_URL="https://<your-project-ref>.supabase.co"
VITE_API_URL="https://localhost:5001"
```

Note: The API URL uses **HTTPS** (`https://localhost:5001`), not HTTP. Pointing to the HTTP port (`http://localhost:5000`) causes the API's `UseHttpsRedirection()` middleware to redirect the preflight, which browsers block.

### 5.3 `useTaskStore.ts` — Full Rewrite

All `supabase.from(...)` calls were replaced with `api.*` calls. Key changes:

**DTO interfaces added** (mirror what the API returns):
```typescript
interface ApiDayMarker { date: string; state: string; }
interface ApiTask {
  id: number; title: string; notes: string | null;
  projectId: number | null; markers: ApiDayMarker[];
  createdAt: string; archived: boolean; sortOrder: number;
}
interface ApiProject {
  id: number; name: string; color: string | null;
  notes: string | null; createdAt: string;
}
```

**Mapping functions** handle the `int` → `string` ID conversion at the boundary:
```typescript
function mapTask(dto: ApiTask): Task {
  return { id: dto.id.toString(), ..., projectId: dto.projectId?.toString(), ... };
}
function mapProject(dto: ApiProject): Project {
  return { id: dto.id.toString(), ... };
}
```

**Outbound calls** convert `string` IDs back to `int` with `parseInt(id, 10)`:
```typescript
api.post<ApiTask>('/api/Tasks', {
  title,
  projectId: projectId ? parseInt(projectId, 10) : null,
  notes: notes ?? null,
});
```

**Operation mapping:**

| Old (Supabase) | New (API) |
|---|---|
| `supabase.from('tasks').select(...)` | `api.get<ApiTask[]>('/api/Tasks')` |
| `supabase.from('tasks').insert(...)` | `api.post<ApiTask>('/api/Tasks', body)` |
| `supabase.from('tasks').update(...)` | `api.put('/api/Tasks/{id}', body)` |
| `supabase.from('tasks').update({ archived })` | `api.patch('/api/Tasks/{id}/archive', { archived })` |
| `supabase.from('day_markers').upsert(...)` | `api.put('/api/DayMarkers/{id}/{date}', { state })` |
| `supabase.from('day_markers').delete(...)` | `api.delete('/api/DayMarkers/{id}/{date}')` |
| `supabase.from('projects').select(...)` | `api.get<ApiProject[]>('/api/Projects')` |
| `supabase.from('projects').insert(...)` | `api.post<ApiProject>('/api/Projects', body)` |
| `supabase.from('projects').update(...)` | `api.put('/api/Projects/{id}', body)` |
| `supabase.from('projects').delete(...)` | `api.delete('/api/Projects/{id}')` |

**Day markers** were previously fetched with a separate join-like query after loading tasks. They are now embedded in each `ApiTask.markers` array, so no second fetch is needed.

**Task history** inserts were previously done directly from the client with explicit `userId`. Since the API reads `UserId` from the validated JWT, the `userId` parameter was removed from `addHistoryEvent`.

### 5.4 `useTaskNotes.ts` — Rewrite

All `supabase.from('task_notes')` calls replaced with `api.*`. The `ApiTaskNote` DTO interface maps to the `TaskNoteDto` the API returns:

```typescript
interface ApiTaskNote {
  id: number; taskItemId: number; content: string;
  createdAt: string; lastModified: string;
}
```

### 5.5 `useTaskHistory.ts` — Rewrite

All `supabase.from('task_history')` calls replaced with `api.*`. The `userId` field was removed from `addHistoryEvent` — the API derives it from the JWT.

### 5.6 `TaskDetail.tsx` — Remove userId from History Calls

Three `addHistoryEvent` call sites that passed `userId: user.id` were updated to remove the `userId` parameter. The `if (user)` guards around history calls were also removed since the API enforces auth.

### 5.7 `ProjectView.tsx` — Full Rewrite

The project detail page was entirely using Supabase. It was rewritten to:

- Fetch project via `GET /api/Projects/{id}`
- Fetch all tasks via `GET /api/Tasks` and filter client-side by `projectId`
- Update project notes via `PUT /api/Projects/{id}` (passing full `{ id, name, color, notes }` since the command requires all fields)
- Add/update markers via `PUT /api/DayMarkers/{taskId}/{date}`
- Remove markers via `DELETE /api/DayMarkers/{taskId}/{date}`

The separate markers query (`supabase.from('day_markers').select(...).in('task_id', [...])`) was eliminated because markers are now embedded in the task response.

---

## 6. API Contract Reference

### Request/Response shapes

All endpoints require `Authorization: Bearer <Supabase JWT>`.

#### Tasks

| Method | Path | Request body | Response |
|---|---|---|---|
| GET | `/api/Tasks` | — | `TaskDto[]` |
| GET | `/api/Tasks/{id}` | — | `TaskDto` |
| POST | `/api/Tasks` | `{ title, projectId?, notes? }` | `201 TaskDto` |
| PUT | `/api/Tasks/{id}` | `{ id, title, notes?, projectId?, sortOrder? }` | `204` |
| PATCH | `/api/Tasks/{id}/archive` | `{ archived }` | `204` |
| PATCH | `/api/Tasks/{id}/reorder` | `{ newSortOrder, newProjectId? }` | `204` |
| DELETE | `/api/Tasks/{id}` | — | `204` |
| GET | `/api/Tasks/{id}/history` | — | `TaskHistoryDto[]` |
| POST | `/api/Tasks/{id}/history` | `{ eventType, fieldName?, oldValue?, newValue? }` | `201 TaskHistoryDto` |

#### Projects

| Method | Path | Request body | Response |
|---|---|---|---|
| GET | `/api/Projects` | — | `ProjectDto[]` |
| GET | `/api/Projects/{id}` | — | `ProjectDto` |
| POST | `/api/Projects` | `{ name, color?, notes? }` | `201 ProjectDto` |
| PUT | `/api/Projects/{id}` | `{ id, name, color?, notes? }` | `204` |
| DELETE | `/api/Projects/{id}` | — | `204` |

#### Day Markers

| Method | Path | Request body | Response |
|---|---|---|---|
| PUT | `/api/DayMarkers/{taskItemId}/{date}` | `{ state }` | `204` |
| DELETE | `/api/DayMarkers/{taskItemId}/{date}` | — | `204` |

`date` format: `YYYY-MM-DD`. Valid `state` values: `empty`, `planned`, `started`, `completed`.

#### Task Notes

| Method | Path | Request body | Response |
|---|---|---|---|
| GET | `/api/TaskNotes/{taskItemId}` | — | `TaskNoteDto[]` |
| POST | `/api/TaskNotes` | `{ taskItemId, content }` | `201 TaskNoteDto` |
| PUT | `/api/TaskNotes/{id}` | `{ id, content }` | `204` |
| DELETE | `/api/TaskNotes/{id}` | — | `204` |

#### User Profiles

| Method | Path | Request body | Response |
|---|---|---|---|
| GET | `/api/UserProfiles/me` | — | `UserProfileDto` |
| PUT | `/api/UserProfiles/me` | `{ displayName?, avatarUrl? }` | `204` |

### DTO shapes (serialized JSON)

```typescript
// TaskDto
{ id: number; title: string; notes: string | null; projectId: number | null;
  markers: { date: string; state: string }[]; createdAt: string;
  archived: boolean; sortOrder: number; }

// ProjectDto
{ id: number; name: string; color: string | null;
  notes: string | null; createdAt: string; }

// TaskNoteDto
{ id: number; taskItemId: number; content: string;
  createdAt: string; lastModified: string; }

// TaskHistoryDto
{ id: number; eventType: string; fieldName: string | null;
  oldValue: string | null; newValue: string | null; createdAt: string; }
```

### ID type contract

The API uses `int` primary keys. The frontend `Task` and `Project` types use `string` IDs (legacy from the UUID-based Supabase schema). The conversion happens at the boundary:

- **Inbound** (API → frontend): `dto.id.toString()` in `mapTask()` / `mapProject()`
- **Outbound** (frontend → API): `parseInt(id, 10)` in every mutation call

---

## 7. Known Issues Encountered and Resolutions

### EF Core migrations fail through PgBouncer

**Symptom:** `dotnet ef database update` throws `ObjectDisposedException: ManualResetEventSlim` deep inside Npgsql.

**Cause:** Npgsql 10 has a sync-over-async bug that surfaces when calling `MigrateAsync()` through PgBouncer (which Supabase uses for its session pooler).

**Resolution:** Do not call `MigrateAsync()` on startup. Instead:
1. `dotnet ef migrations script --idempotent -o migration.sql` (from `src/Infrastructure/`)
2. Paste the generated SQL into the Supabase SQL Editor (which runs against the direct connection, not PgBouncer)

### CORS preflight blocked — redirect not allowed

**Symptom:** `Access to fetch at 'http://localhost:5000/api/Tasks' ... has been blocked by CORS policy: Redirect is not allowed for a preflight request.`

**Cause:** The frontend was calling `http://localhost:5000`. The API's `UseHttpsRedirection()` middleware redirected the `OPTIONS` preflight to `https://localhost:5001`. The CORS spec forbids redirect on preflight.

**Resolution:** Set `VITE_API_URL=https://localhost:5001` in `.env` and run `dotnet dev-certs https --trust` to trust the development certificate.

### 401 Unauthorized after switching Supabase projects

**Symptom:** All API calls return `401` immediately after the Supabase project was migrated.

**Cause:** The frontend was still using the old project's anon key and URL, so it was generating JWTs issued by the old project. The API was validating against the new project's JWKS endpoint — issuer mismatch.

**Resolution:** Update `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` in `.env` to the new project. Clear `localStorage` to force a fresh login.

### Supabase direct connection — "No such host is known"

**Symptom:** `dotnet ef database update` fails with a DNS resolution error on `db.<ref>.supabase.co`.

**Cause:** New Supabase projects expose the direct database over IPv6 only. Windows DNS resolvers often cannot resolve IPv6 addresses for these hostnames.

**Resolution:** Use the session pooler hostname for runtime (`aws-1-ap-southeast-1.pooler.supabase.com`) and apply the SQL migration script via the Supabase dashboard instead of `dotnet ef database update`.

---

## 8. Remaining Supabase Footprint

The following Supabase code **intentionally remains** after the migration and must not be deleted:

| File | Why it stays |
|---|---|
| `src/integrations/supabase/client.ts` | The `supabase` client is used by `apiClient.ts` to read the JWT via `supabase.auth.getSession()`, and by `useAuth.tsx` for all auth operations |
| `src/integrations/supabase/types.ts` | TypeScript type definitions for the Supabase DB schema — can be removed once the `supabase` client import is fully isolated to auth-only |
| `src/hooks/useAuth.tsx` | All auth operations (signIn, signUp, signInWithGoogle, signOut) use the Supabase Auth SDK — this is the intended design |

The following files are **candidates for deletion** as they are no longer used:

| File | Reason |
|---|---|
| `tameloapp/supabase/migrations/*.sql` | Schema is now managed by EF Core; these SQL files targeted the old Supabase project |
| Any remaining `supabase.from(...)` calls | All data operations now go through the API; a grep for `supabase.from` should return zero results after cleanup |

### Grep to verify clean migration

Run this from the `tameloapp/src` directory to confirm no remaining PostgREST calls:

```bash
grep -r "supabase\.from" src/
```

Expected result: no output (zero matches outside of `useAuth.tsx` and `client.ts`).
