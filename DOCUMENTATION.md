# Tamelo — Functional & Technical Documentation

> **"The Procrastinator's To Do List"**
> Last updated: 2026-03-24

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [High-Level Architecture](#2-high-level-architecture)
3. [Data Model](#3-data-model)
4. [Frontend Architecture](#4-frontend-architecture)
5. [Backend Architecture](#5-backend-architecture)
6. [API Reference](#6-api-reference)
7. [Authentication & Security](#7-authentication--security)
8. [Database Schema (Supabase)](#8-database-schema-supabase)
9. [Key User Flows](#9-key-user-flows)
10. [Configuration Reference](#10-configuration-reference)
11. [Development Setup](#11-development-setup)
12. [Testing Strategy](#12-testing-strategy)

---

## 1. Product Overview

Tamelo is a weekly task planner that maps tasks to specific days using circular state indicators. Users organize work across a rolling 7-day calendar, assign tasks to projects, and track progress through four states: **Empty → Planned → Started → Completed**.

### Core Features

| Feature | Description |
|---|---|
| **Weekly Calendar View** | A 7-column grid (Mon–Sun) where each task has clickable circles per day |
| **Circle States** | Each day marker cycles: Empty → Planned → Started → Completed → (remove) |
| **Projects** | Colour-coded groupings; tasks can belong to one project or none |
| **Kanban Board** | Alternative 4-column view (To be planned / Planned / Ongoing / Completed) |
| **Task Detail Panel** | Inline editing for title, description, project; full activity history timeline |
| **Task History** | Automatic audit trail: created, field changes, archive events, marker activity |
| **Task Notes** | Multiple timestamped notes per task |
| **Archiving** | Tasks can be archived/unarchived; archive count shown in project panel |
| **Week Navigation** | Navigate past and future weeks; Today is highlighted |
| **Responsive Layout** | 3 columns on mobile, 5 on tablet, 7 on desktop |
| **Drag & Drop** | Reorder tasks within/between groups (list view) and Kanban columns |
| **Auto-Archive** | Configurable auto-archive period per user profile |
| **Google Auth** | OAuth sign-in via Supabase |

---

## 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Browser (Client)                          │
│                                                                  │
│   React 18 + TypeScript + Vite                                   │
│   Zustand (state)  │  React Router v6 (routing)                 │
│   shadcn-ui + Tailwind CSS (UI)                                  │
│   @dnd-kit (drag & drop)                                         │
│                     │                                            │
│         ┌───────────┴────────────┐                               │
│         │                        │                               │
│   Supabase SDK               REST / JWT                          │
│   (auth + direct DB)         (future API)                        │
└─────────────────────────────────────────────────────────────────┘
         │                        │
         ▼                        ▼
┌─────────────────┐    ┌─────────────────────────┐
│   Supabase      │    │   Tamelo.Api             │
│   (PostgreSQL   │    │   ASP.NET Core 10        │
│   + Auth        │    │   Clean Architecture     │
│   + RLS         │    │   MediatR + EF Core      │
│   + Storage)    │    │   PostgreSQL (separate)  │
└─────────────────┘    └─────────────────────────┘
```

**Current state:** The frontend communicates exclusively with **Supabase** (auth + database). The `Tamelo.Api` backend is fully implemented and ready to serve as a standalone API backend for future mobile/desktop clients.

---

## 3. Data Model

### Shared Conceptual Model

```
User (Supabase Auth)
│
├── Profile (1:1)          — display name, avatar, auto-archive settings
│
├── Projects (0..N)        — colour-coded task groupings
│   └── Tasks (0..N)
│
└── Tasks (0..N)           — the core entity
    ├── DayMarkers (0..N)  — per-day circle states within a week
    ├── TaskNotes (0..N)   — free-form notes
    └── TaskHistory (0..N) — full audit trail of all activity
```

### Entity Definitions

#### Task

| Field | Type | Notes |
|---|---|---|
| `id` | string (UUID) / int | Supabase uses UUID; API uses int |
| `userId` | string (UUID) | Owner (Supabase `auth.uid()`) |
| `title` | string (max 500) | Required |
| `notes` | string? | Description / long-form notes |
| `projectId` | ref? | Nullable FK to Project |
| `archived` | bool | Soft-delete flag |
| `sortOrder` | int | Drag-and-drop order within project group |
| `createdAt` | timestamp | Auto-set on creation |
| `lastModified` | timestamp | Auto-updated on change |

#### Project

| Field | Type | Notes |
|---|---|---|
| `id` | string / int | |
| `userId` | string | Owner |
| `name` | string (max 200) | Required |
| `color` | string? | CSS colour value (hex or HSL) |
| `notes` | string? | Optional project description |

#### DayMarker

| Field | Type | Notes |
|---|---|---|
| `taskId` | FK | Parent task |
| `date` | string | `YYYY-MM-DD` format |
| `state` | CircleState | `empty \| planned \| started \| completed` |
| `createdAt` | timestamp? | When marker was first set |

Unique constraint: `(taskId, date)` — one marker per task per day.

#### TaskHistory

| Field | Type | Notes |
|---|---|---|
| `id` | UUID / int | |
| `taskId` | FK | Parent task |
| `userId` | string | Actor |
| `eventType` | string | See event types below |
| `fieldName` | string? | Field changed or date (for markers) |
| `oldValue` | string? | Previous value |
| `newValue` | string? | New value |
| `createdAt` | timestamp | Event time |

**History Event Types:**

| Event Type | Trigger |
|---|---|
| `created` | Task first created |
| `title_updated` | Title changed in TaskDetail |
| `description_updated` | Notes/description changed |
| `project_assigned` | Project set (was none) |
| `project_removed` | Project cleared (set to none) |
| `project_changed` | Project swapped for another |
| `archived` | Task archived |
| `unarchived` | Task restored from archive |
| `marker_set` | Day marker created (new date) |
| `marker_updated` | Existing marker state changed |
| `marker_removed` | Marker deleted (cycled past Completed) |

#### UserProfile

| Field | Type | Notes |
|---|---|---|
| `userId` | string (unique) | Supabase UUID |
| `email` | string? | |
| `displayName` | string? | |
| `avatarUrl` | string? | |
| `autoArchiveDays` | int | Days before auto-archive (0 = disabled) |

### CircleState Enum

```
Empty = 0      → grey / hollow circle
Planned = 1    → blue outline
Started = 2    → yellow / half-filled
Completed = 3  → green / filled
```

---

## 4. Frontend Architecture

### Technology Stack

| Technology | Version | Role |
|---|---|---|
| React | 18.3.1 | UI framework |
| TypeScript | 5.x (strict) | Type safety |
| Vite | 5.4.19 | Build tool / dev server |
| Tailwind CSS | 3.4.17 | Utility-first styling |
| shadcn-ui | — | Accessible component library (Radix UI primitives) |
| React Router | 6.30.1 | Client-side routing |
| Zustand | — | Global client state |
| TanStack Query | 5.83.0 | Server state / caching |
| @dnd-kit | — | Drag and drop |
| Supabase JS | 2.93.0 | Auth + database client |
| date-fns | 4.1.0 | Date utilities |
| Lucide React | — | Icon library |
| Zod | — | Schema validation |
| React Hook Form | — | Form management |
| Sonner | — | Toast notifications |

### Directory Structure

```
tameloapp/src/
├── App.tsx                        # Root — providers + router
├── main.tsx                       # Entry point (React 18 createRoot)
├── types/
│   └── task.ts                    # All shared TypeScript types
├── hooks/
│   ├── useTaskStore.ts            # Central Zustand store
│   ├── useAuth.tsx                # Auth context (Supabase)
│   ├── useTaskHistory.ts          # History fetch + write
│   ├── useTaskNotes.ts            # Notes CRUD
│   ├── useDeviceType.ts           # Responsive breakpoint detection
│   └── use-toast.ts               # Toast hook
├── components/
│   ├── TaskList.tsx               # Main weekly list view
│   ├── TaskRow.tsx                # Single task row with day circles
│   ├── TaskDetail.tsx             # Side panel: edit + history timeline
│   ├── TaskInput.tsx              # New task input bar
│   ├── KanbanBoard.tsx            # Kanban column view
│   ├── KanbanCard.tsx             # Kanban card
│   ├── KanbanColumn.tsx           # Kanban column
│   ├── ProjectPanel.tsx           # Project sidebar
│   ├── WeekHeader.tsx             # Calendar header with navigation
│   ├── NewTaskDialog.tsx          # Modal for expanded task creation
│   ├── SettingsPage.tsx           # User settings
│   └── ui/                        # shadcn-ui primitives
├── pages/
│   ├── Index.tsx                  # Main layout (list + kanban toggle)
│   ├── Login.tsx                  # Sign in
│   ├── SignUp.tsx                 # Registration
│   ├── Help.tsx                   # Help/documentation page
│   └── NotFound.tsx               # 404
└── integrations/supabase/
    ├── client.ts                  # Supabase client (env vars)
    └── types.ts                   # Auto-generated DB types
```

### Routing

All routes except `/login` and `/signup` are wrapped in `ProtectedRoute`, which redirects unauthenticated users to `/login`.

| Path | Component | Description |
|---|---|---|
| `/` | `Index` | Main task list / kanban |
| `/login` | `Login` | Authentication |
| `/signup` | `SignUp` | Registration |
| `/settings` | `SettingsPage` | User preferences |
| `/help` | `Help` | Usage guide |
| `/project/:projectId` | `Index` | Project-filtered view |
| `*` | `NotFound` | 404 |

### Provider Hierarchy (App.tsx)

```
ThemeProvider
  └── QueryClientProvider (TanStack Query)
        └── AuthProvider (Supabase auth context)
              └── TooltipProvider (Radix)
                    └── BrowserRouter
                          └── Routes (+ Toaster, Sonner)
```

### Central State — `useTaskStore.ts`

The entire application state is managed in a single Zustand store. Components read from it directly and dispatch actions.

**State Shape:**

```typescript
{
  // Data
  tasks: Task[]                          // Active (non-archived) tasks
  allTasks: Task[]                       // All tasks including archived
  projects: Project[]

  // UI / Derived state
  selectedTask: Task | null
  weekInfo: WeekInfo                     // { startDate, endDate, days[] }
  currentWeekOffset: number             // 0 = current week
  showCompleted: 'show-week' | 'hide-all' | 'show-all'
  collapsedProjects: Set<string>
  selectedProjectFilter: string | null
  loading: boolean
  groupedTasks: { project: Project | null, tasks: Task[] }[]
}
```

**Key Actions:**

| Action | Description |
|---|---|
| `addTask(title, projectId?, notes?)` | Creates task in Supabase, inserts `created` history event, updates local state |
| `updateTask(id, updates)` | Updates fields; writes `archived`/`unarchived` history if archiving |
| `deleteTask(id)` | Hard-delete from Supabase |
| `archiveTask(id)` | Shortcut for `updateTask(id, { archived: true })` |
| `reorderTask(id, newOrder)` | Updates `sort_order`; re-sorts local list |
| `cycleMarkerState(taskId, date)` | Determines next `CircleState`; upserts/deletes marker; writes marker history; updates local state |
| `addProject(name)` | Creates project with auto-selected colour |
| `updateProject(id, updates)` | Updates project fields |
| `deleteProject(id)` | Removes project (tasks → unassigned) |
| `goToPreviousWeek()` / `goToNextWeek()` | Adjusts `currentWeekOffset` |
| `goToCurrentWeek()` | Resets offset to 0 |
| `sortTasksByDate()` | Sorts tasks by earliest marker in current week |
| `setShowCompleted(mode)` | Filters completed tasks visibility |
| `toggleProjectCollapse(id)` | Collapse/expand project group |

**Circle State Cycling Logic:**

The `cycleMarkerState` function applies different logic depending on the date relationship to today:

- **Past (before this week):** Cannot change state directly; handled by component guards.
- **Current week:** Standard cycle: `empty → planned → started → completed → (remove)`
- **Future weeks:** Same cycle applies.

### Key Components

#### `TaskList.tsx`

The primary view rendered on the Index page. Composes:
- `WeekHeader` (top navigation row)
- `TaskInput` (quick-add bar)
- Task rows grouped by project (collapsible)
- DnD context for sorting within project groups

#### `TaskDetail.tsx`

Side panel that slides in when a task is selected. Key behaviour:
- **Title**: Editable inline; `onBlur` writes `title_updated` history if changed
- **Description**: Textarea; `onBlur` writes `description_updated` history
- **Project selector**: Dropdown; writes `project_assigned` / `project_removed` / `project_changed` history
- **Timeline**: Combined, sorted descending — all `task_history` events + task notes, with the `created` event always anchored at the bottom
- **Archive/Delete**: Buttons with confirmation guards

#### `WeekHeader.tsx`

Renders the calendar header:
- Month/Year label
- Day columns (single letter abbrev + date number)
- Today highlighted with distinct styling
- Prev / Next navigation arrows
- Touch swipe support for mobile week navigation

#### `KanbanBoard.tsx`

Alternative view with 4 columns:
- **To be planned** — tasks with no markers in current week
- **Planned** — tasks with at least one `planned` marker
- **Ongoing** — tasks with at least one `started` marker
- **Completed** — tasks where all markers this week are `completed`

DnD moves between columns updates the appropriate day marker(s) for the current week.

### Custom Hooks

| Hook | Purpose |
|---|---|
| `useAuth()` | Supabase auth session, user object, profile, sign-in/out, Google OAuth |
| `useTaskHistory(taskId)` | Fetch history for a task; `addHistoryEvent()` to write new entries |
| `useTaskNotes(taskId)` | Fetch notes; `addNote()`, `updateNote()`, `deleteNote()` |
| `useDeviceType()` | Returns `'mobile' \| 'tablet' \| 'desktop'` based on viewport |

### Responsive Design

| Breakpoint | Columns shown | Device |
|---|---|---|
| `< 768px` | 3 (recent + today + tomorrow) | Mobile |
| `768–1024px` | 5 | Tablet |
| `>= 1024px` | 7 (full week Mon–Sun) | Desktop |

---

## 5. Backend Architecture

### Technology Stack

| Technology | Version | Role |
|---|---|---|
| ASP.NET Core | 10.0.3 | Web framework |
| Entity Framework Core | 10.0.3 | ORM |
| Npgsql EF Provider | 10.0.0 | PostgreSQL driver |
| MediatR | 14.0.0 | CQRS mediator |
| FluentValidation | 12.1.1 | Request validation |
| AutoMapper | 16.0.0 | DTO mapping |
| Scalar | 2.12.50 | API documentation UI |
| JWT Bearer Auth | 10.0.3 | Supabase JWT validation |

### Clean Architecture Layers

```
┌─────────────────────────────────────────────────┐
│  Web Layer (src/Web/)                            │
│  Endpoints, Program.cs, DI configuration         │
├─────────────────────────────────────────────────┤
│  Application Layer (src/Application/)            │
│  CQRS Commands/Queries, Validators, DTOs         │
├─────────────────────────────────────────────────┤
│  Infrastructure Layer (src/Infrastructure/)      │
│  EF Core DbContext, Configurations, Interceptors │
├─────────────────────────────────────────────────┤
│  Domain Layer (src/Domain/)                      │
│  Entities, Enums, Base classes, Domain Events    │
└─────────────────────────────────────────────────┘
```

**Dependency rule:** Each layer only depends on the layer directly beneath it. Domain has no external dependencies.

### Domain Layer

**Base classes:**

```csharp
BaseEntity           // int Id
BaseAuditableEntity  // + Created, CreatedBy, LastModified, LastModifiedBy
```

**Entities:** `Project`, `TaskItem`, `DayMarker`, `TaskNote`, `UserProfile`, `TaskHistory`

**Enum:** `CircleState` — `Empty=0`, `Planned=1`, `Started=2`, `Completed=3`

> Note: The entity is named `TaskItem` (not `Task`) to avoid conflict with `System.Threading.Tasks.Task`.

### Application Layer — CQRS

Every operation is a MediatR `IRequest<T>`. Commands mutate state; queries read it.

**MediatR Pipeline Behaviours (applied in order):**

1. `LoggingBehaviour` — Logs request name and user
2. `UnhandledExceptionBehaviour` — Catches and logs unhandled exceptions
3. `AuthorizationBehaviour` — Rejects requests if `[Authorize]` attribute is present and user is unauthenticated
4. `ValidationBehaviour` — Runs FluentValidation; returns `ValidationException` on failure
5. `PerformanceBehaviour` — Logs warning if handler takes > 500ms

**Commands & Queries by feature:**

```
Application/
├── Projects/
│   ├── Commands/
│   │   ├── CreateProject/    CreateProjectCommand + Validator
│   │   ├── UpdateProject/    UpdateProjectCommand + Validator
│   │   └── DeleteProject/    DeleteProjectCommand
│   └── Queries/
│       ├── GetProjects/      GetProjectsQuery → List<ProjectDto>
│       └── GetProject/       GetProjectQuery  → ProjectDto
│
├── Tasks/
│   ├── Commands/
│   │   ├── CreateTask/         CreateTaskCommand + Validator
│   │   ├── UpdateTask/         UpdateTaskCommand + Validator
│   │   ├── DeleteTask/         DeleteTaskCommand
│   │   ├── ArchiveTask/        ArchiveTaskCommand
│   │   ├── ReorderTask/        ReorderTaskCommand
│   │   └── AddTaskHistoryEvent/ AddTaskHistoryEventCommand
│   └── Queries/
│       ├── GetTasks/           GetTasksQuery → List<TaskDto>
│       ├── GetTask/            GetTaskQuery  → TaskDto
│       └── GetTaskHistory/     GetTaskHistoryQuery → List<TaskHistoryDto>
│
├── DayMarkers/
│   └── Commands/
│       ├── UpsertDayMarker/    UpsertDayMarkerCommand + Validator
│       └── DeleteDayMarker/    DeleteDayMarkerCommand
│
├── TaskNotes/
│   ├── Commands/
│   │   ├── CreateTaskNote/    CreateTaskNoteCommand + Validator
│   │   ├── UpdateTaskNote/    UpdateTaskNoteCommand
│   │   └── DeleteTaskNote/    DeleteTaskNoteCommand
│   └── Queries/
│       └── GetTaskNotes/      GetTaskNotesQuery → List<TaskNoteDto>
│
└── UserProfiles/
    ├── Commands/
    │   └── UpdateUserProfile/  UpdateUserProfileCommand + Validator
    └── Queries/
        └── GetUserProfile/     GetUserProfileQuery → UserProfileDto
                                (auto-creates profile if not found)
```

**All commands and queries are decorated with `[Authorize]`.** The `AuthorizationBehaviour` enforces this in the MediatR pipeline.

### Infrastructure Layer

**`ApplicationDbContext`** — inherits `IdentityDbContext<ApplicationUser>`, adds Tamelo `DbSet<T>` properties:

```csharp
DbSet<Project>      Projects
DbSet<TaskItem>     TaskItems
DbSet<DayMarker>    DayMarkers
DbSet<TaskNote>     TaskNotes
DbSet<UserProfile>  UserProfiles
DbSet<TaskHistory>  TaskHistories
```

**EF Core Configurations (IEntityTypeConfiguration<T>):**

| Config Class | Key Mappings |
|---|---|
| `ProjectConfiguration` | UserId required; Name max 200; index on UserId |
| `TaskItemConfiguration` | UserId max 128; Title max 500; FK to Project (SetNull on delete); composite index (UserId, Archived) |
| `DayMarkerConfiguration` | Date max 10; State stored as lowercase string; FK to TaskItem (Cascade); unique index (TaskItemId, Date) |
| `TaskNoteConfiguration` | Content required; FK to TaskItem (Cascade) |
| `UserProfileConfiguration` | UserId unique index |
| `TaskHistoryConfiguration` | UserId max 128; EventType max 50; FieldName max 100; FK (Cascade); index (TaskItemId, CreatedAt) |

**Interceptors:**
- `AuditableEntityInterceptor` — Automatically sets `Created`, `CreatedBy`, `LastModified`, `LastModifiedBy` on save
- `DispatchDomainEventsInterceptor` — Publishes domain events after save

### Web Layer

**`EndpointGroupBase` pattern:** Each endpoint class name becomes the route prefix under `/api/`. Endpoints are auto-discovered and mapped at startup via `MapEndpoints()`.

**Middleware pipeline (Program.cs):**

```
1. HTTPS Redirection
2. Static Files
3. CORS
4. Authentication
5. Authorization
6. OpenAPI (Scalar at /api)
7. Health Checks at /health
8. Razor Pages
9. SPA Fallback (index.html)
10. Exception Handler
11. Endpoint Mapping
```

---

## 6. API Reference

Base URL: `http://localhost:{port}/api`
Interactive docs: `http://localhost:{port}/api` (Scalar UI, development only)
All endpoints require `Authorization: Bearer {supabase_jwt}` header.

---

### Projects

#### `GET /api/Projects`
Returns all projects for the authenticated user.

**Response `200`:**
```json
[
  { "id": 1, "name": "Work", "color": "hsl(200, 40%, 50%)", "notes": null, "createdAt": "2026-01-01T00:00:00Z" }
]
```

#### `GET /api/Projects/{id}`
Returns a single project by ID.

**Response `200`:** `ProjectDto`
**Response `404`:** Project not found (or doesn't belong to user)

#### `POST /api/Projects`
Creates a new project.

**Body:**
```json
{ "name": "Work", "color": "#3B82F6", "notes": "Optional description" }
```
**Response `201`:** `int` (new project ID)
**Validation:** `name` required, max 200 chars; `color` max 50 chars

#### `PUT /api/Projects/{id}`
Updates a project.

**Body:** Same as POST (all fields optional except `name`)
**Response `204`**

#### `DELETE /api/Projects/{id}`
Deletes a project. Associated tasks have their `projectId` set to `null`.

**Response `204`**

---

### Tasks

#### `GET /api/Tasks?includeArchived=false`
Returns all tasks for the authenticated user.

**Query params:** `includeArchived` (bool, default `false`)

**Response `200`:**
```json
[
  {
    "id": 1,
    "title": "Fix login bug",
    "notes": null,
    "projectId": 2,
    "markers": [
      { "date": "2026-03-24", "state": "planned" }
    ],
    "createdAt": "2026-03-20T10:00:00Z",
    "archived": false,
    "sortOrder": 1
  }
]
```

#### `GET /api/Tasks/{id}`
Returns a single task with its markers.

**Response `200`:** `TaskDto`
**Response `404`:** Not found

#### `POST /api/Tasks`
Creates a new task. `sortOrder` is auto-set to `max(existing) + 1`.

**Body:**
```json
{ "title": "Fix login bug", "notes": null, "projectId": 2 }
```
**Response `201`:** `int` (new task ID)

#### `PUT /api/Tasks/{id}`
Updates a task's title, notes, or project.

**Body:**
```json
{ "title": "Updated title", "notes": "Updated description", "projectId": null }
```
**Response `204`**

#### `PATCH /api/Tasks/{id}/archive`
Toggles archived state.

**Body:**
```json
{ "archived": true }
```
**Response `204`**

#### `PATCH /api/Tasks/{id}/reorder`
Updates sort order for drag-and-drop.

**Body:**
```json
{ "sortOrder": 3 }
```
**Response `204`**

#### `DELETE /api/Tasks/{id}`
Hard-deletes a task and all associated markers, notes, and history.

**Response `204`**

#### `GET /api/Tasks/{id}/history`
Returns all history events for a task, ordered by `createdAt` descending.

**Response `200`:**
```json
[
  {
    "id": 1,
    "eventType": "title_updated",
    "fieldName": "title",
    "oldValue": "Old title",
    "newValue": "Fix login bug",
    "createdAt": "2026-03-22T14:30:00Z"
  }
]
```

#### `POST /api/Tasks/{id}/history`
Manually inserts a history event (used by the frontend after direct Supabase writes).

**Body:**
```json
{
  "eventType": "marker_set",
  "fieldName": "2026-03-24",
  "oldValue": null,
  "newValue": "planned"
}
```
**Response `201`**

---

### DayMarkers

#### `PUT /api/DayMarkers/{taskItemId}/{date}`
Creates or updates a day marker. Date format: `YYYY-MM-DD`.

**Body:**
```json
{ "state": "planned" }
```
**Response `200`** (updated) or **`201`** (created)

#### `DELETE /api/DayMarkers/{taskItemId}/{date}`
Removes a day marker.

**Response `204`**

---

### TaskNotes

#### `GET /api/TaskNotes/{taskItemId}`
Returns all notes for a task, ordered by `createdAt` descending.

**Response `200`:**
```json
[
  { "id": 1, "taskItemId": 5, "content": "Check error logs first", "createdAt": "...", "lastModified": "..." }
]
```

#### `POST /api/TaskNotes`
Creates a note.

**Body:**
```json
{ "taskItemId": 5, "content": "Check error logs first" }
```
**Response `201`:** `int` (new note ID)

#### `PUT /api/TaskNotes/{id}`
Updates note content.

**Body:**
```json
{ "content": "Updated note text" }
```
**Response `204`**

#### `DELETE /api/TaskNotes/{id}`
Deletes a note.

**Response `204`**

---

### UserProfiles

#### `GET /api/UserProfiles/me`
Returns the profile for the authenticated user. Auto-creates with defaults if not yet present.

**Response `200`:**
```json
{
  "userId": "uuid-here",
  "email": "user@example.com",
  "displayName": "Jane",
  "avatarUrl": null,
  "autoArchiveDays": 0
}
```

#### `PUT /api/UserProfiles/me`
Updates the authenticated user's profile.

**Body:**
```json
{ "displayName": "Jane", "avatarUrl": null, "autoArchiveDays": 30 }
```
**Response `204`**

---

## 7. Authentication & Security

### Supabase JWT (Frontend → Supabase)

The frontend authenticates via Supabase Auth. After sign-in, Supabase issues a **HS256 JWT** containing:

| Claim | Value |
|---|---|
| `sub` | User UUID (e.g. `a1b2c3d4-...`) |
| `aud` | `"authenticated"` |
| `iss` | `https://{ref}.supabase.co/auth/v1` |
| `exp` | Token expiry |

### Supabase JWT Validation (Frontend → API)

The `Tamelo.Api` validates the same Supabase-issued JWT:

```json
// appsettings.json
"Supabase": {
  "Url": "https://{ref}.supabase.co",
  "JwtSecret": "{jwt-secret-from-supabase-dashboard}"
}
```

Token validation parameters:
- `ValidateIssuerSigningKey = true` — signed with JWT secret (HS256)
- `ValidIssuer = "{supabaseUrl}/auth/v1"`
- `ValidAudience = "authenticated"`
- `ValidateLifetime = true`
- `ClockSkew = 5 minutes`

The `sub` claim is mapped to `ClaimTypes.NameIdentifier`, which `IUser.Id` reads as the Supabase user UUID.

### Row-Level Security (Supabase)

Every Supabase table has RLS enabled with policies enforcing `user_id = auth.uid()`:

```sql
-- Example: tasks
CREATE POLICY "Users can view their own tasks" ON tasks
  FOR SELECT USING (user_id = auth.uid());

CREATE POLICY "Users can manage their own tasks" ON tasks
  FOR ALL USING (user_id = auth.uid());
```

This ensures data isolation even if the API layer is bypassed.

### API Data Isolation

Every Application layer handler filters by `_user.Id` (from the JWT `sub` claim):

```csharp
var tasks = await _context.TaskItems
    .Where(t => t.UserId == _user.Id && !t.Archived)
    .ToListAsync();
```

Tasks, projects, notes, and history belonging to other users are never returned.

### CORS

Configured in `appsettings.json`:

```json
"Cors": {
  "AllowedOrigins": [ "http://localhost:8080" ]
}
```

Add production origin when deploying.

---

## 8. Database Schema (Supabase)

Migrations are located in `tameloapp/supabase/migrations/`.

### Migration History

| Migration | Contents |
|---|---|
| `20260127133854` | `profiles` table + auth trigger to auto-create profile on signup |
| `20260128102645` | `projects`, `tasks`, `day_markers` tables + RLS + indexes |
| `20260228050904` | Add `sort_order` to `tasks`; `auto_archive_days` to `profiles` |
| `20260302150528` | `task_notes` table with RLS |
| `20260311000000` | `task_history` table with RLS + index |

### Schema

```sql
-- Profiles (extends Supabase auth.users)
CREATE TABLE profiles (
  id               UUID PRIMARY KEY REFERENCES auth.users ON DELETE CASCADE,
  email            TEXT,
  display_name     TEXT,
  avatar_url       TEXT,
  auto_archive_days INT DEFAULT 0,
  created_at       TIMESTAMPTZ DEFAULT NOW(),
  updated_at       TIMESTAMPTZ DEFAULT NOW()
);

-- Projects
CREATE TABLE projects (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    UUID NOT NULL REFERENCES auth.users ON DELETE CASCADE,
  name       TEXT NOT NULL,
  color      TEXT,
  notes      TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tasks
CREATE TABLE tasks (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    UUID NOT NULL REFERENCES auth.users ON DELETE CASCADE,
  title      TEXT NOT NULL,
  notes      TEXT,
  project_id UUID REFERENCES projects ON DELETE SET NULL,
  archived   BOOLEAN DEFAULT FALSE,
  sort_order INT DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Day Markers
CREATE TABLE day_markers (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  task_id    UUID NOT NULL REFERENCES tasks ON DELETE CASCADE,
  date       DATE NOT NULL,
  state      TEXT NOT NULL CHECK (state IN ('empty','planned','started','completed')),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE (task_id, date)
);

-- Task Notes
CREATE TABLE task_notes (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  task_id    UUID NOT NULL REFERENCES tasks ON DELETE CASCADE,
  user_id    UUID NOT NULL,
  content    TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Task History
CREATE TABLE task_history (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  task_id    UUID NOT NULL REFERENCES tasks ON DELETE CASCADE,
  user_id    UUID NOT NULL,
  event_type TEXT NOT NULL,
  field_name TEXT,
  old_value  TEXT,
  new_value  TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_task_history_task_id_created ON task_history(task_id, created_at DESC);
```

---

## 9. Key User Flows

### Creating a Task

```
User types title in TaskInput → presses Enter
  → useTaskStore.addTask(title, projectId?)
    → INSERT into Supabase tasks table
    → INSERT into task_history: { event_type: 'created' }
    → Optimistically update local Zustand state
  → Task appears in list under correct project group
```

### Cycling a Day Marker

```
User clicks a day circle on a task row
  → useTaskStore.cycleMarkerState(taskId, date)
    → Determine next state (empty→planned→started→completed→remove)
    → If remove: DELETE from day_markers
    → Else: UPSERT into day_markers { task_id, date, state }
    → INSERT into task_history: { event_type: 'marker_set|marker_updated|marker_removed', field_name: date }
    → Update local state (optimistic)
  → Circle re-renders with new colour/fill
```

### Editing a Task

```
User clicks task title → TaskDetail panel opens
  → User edits title → clicks away (onBlur)
    → If title changed:
      → updateTask(id, { title: newTitle })
      → addHistoryEvent({ eventType: 'title_updated', oldValue, newValue })
  → User changes project dropdown
    → updateTask(id, { projectId })
    → addHistoryEvent({ eventType: 'project_assigned|removed|changed', ... })
  → Timeline updates in real-time
```

### Viewing Task History

```
Task selected → TaskDetail opens
  → useTaskHistory(taskId) fetches all rows from task_history ordered by created_at DESC
  → useTaskNotes(taskId) fetches all task notes
  → Timeline renders merged list:
      [ ...history events (non-created), ...notes ] sorted descending
      + 'created' event always at bottom as anchor
  → Each event shows human-readable label + icon + relative timestamp
```

### Archiving a Task

```
User clicks Archive button in TaskDetail
  → updateTask(id, { archived: true })
    → UPDATE tasks SET archived = true
    → INSERT task_history: { event_type: 'archived' }
  → Task disappears from active list
  → Archive count increments in ProjectPanel
```

---

## 10. Configuration Reference

### Frontend `.env`

```env
VITE_SUPABASE_URL=https://{ref}.supabase.co
VITE_SUPABASE_ANON_KEY={anon-key}
```

Found in: Supabase dashboard → Settings → API

### Backend `appsettings.json`

```json
{
  "ConnectionStrings": {
    "Tamelo.ApiDb": "Server=127.0.0.1;Port=5432;Database=Tamelo.ApiDb;Username=admin;Password=password;"
  },
  "Supabase": {
    "Url": "https://{ref}.supabase.co",
    "JwtSecret": "{jwt-secret}"
  },
  "Cors": {
    "AllowedOrigins": [ "http://localhost:8080" ]
  }
}
```

- **JWT Secret**: Supabase dashboard → Settings → API → JWT Secret
- **Supabase URL**: Same page — Project URL

### Backend Package Versions (`Directory.Packages.props`)

All .NET package versions are centrally managed here. Do **not** add `Version="..."` to individual `.csproj` files — only reference packages by name.

Key versions:
- `AspnetVersion`: `10.0.3`
- `EfcoreVersion`: `10.0.3`
- `MediatR`: `14.0.0`
- `FluentValidation`: `12.1.1`
- `AutoMapper`: `16.0.0`

---

## 11. Development Setup

### Frontend

**Prerequisites:** Node.js 20+, npm

```bash
cd tameloapp
npm install
npm run dev          # http://localhost:8080
npm run build        # Production build → dist/
npm run lint         # ESLint (flat config, ESLint 9)
npm test             # Vitest (once)
npm run test:watch   # Vitest (watch mode)
```

### Backend

**Prerequisites:** .NET SDK 10.0.103 (pinned via `Tamelo.Api/global.json`), PostgreSQL

```bash
# Build (must run from src/Web — solution file references missing Aspire projects)
cd Tamelo.Api/src/Web
dotnet build -tl

# Run with hot reload
dotnet watch run

# Run all tests (skip Playwright acceptance tests)
cd Tamelo.Api
dotnet test --filter "FullyQualifiedName!~AcceptanceTests"
```

> **Important:** Do not run `dotnet build` from `Tamelo.Api/` root — the `.slnx` file references `AppHost` and `ServiceDefaults` (Aspire) projects that are not yet present. Always build from `src/Web/`.

### Database

**Supabase (Frontend):** Apply migrations via Supabase CLI:

```bash
supabase db push
# or apply manually via Supabase SQL editor
```

**PostgreSQL (API):** Run locally with Docker or use the API's `DbInitialiser` (auto-runs EF migrations on startup in Development mode).

---

## 12. Testing Strategy

### Frontend

Tests live in `tameloapp/src/**/__tests__/` or alongside components as `*.test.tsx`. Run with **Vitest**.

Coverage targets:
- `useTaskStore` — state transitions, marker cycling logic
- `TaskDetail` — history recording on blur/change events
- `KanbanBoard` — column assignment logic

### Backend

| Project | Type | Tools |
|---|---|---|
| `Domain.UnitTests` | Unit | xUnit |
| `Application.UnitTests` | Unit | xUnit, Moq |
| `Infrastructure.IntegrationTests` | Integration | xUnit, Testcontainers (real PostgreSQL) |
| `Application.FunctionalTests` | Functional | xUnit |
| `Web.AcceptanceTests` | E2E | Playwright |

**Run without E2E tests:**
```bash
dotnet test --filter "FullyQualifiedName!~AcceptanceTests"
```

**Integration tests** spin up a real PostgreSQL container via Testcontainers — no manual DB setup required.

---

*Documentation generated for Tamelo v1 — March 2026*
