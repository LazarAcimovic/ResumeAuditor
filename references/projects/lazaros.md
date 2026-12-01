# LazarOS — Project Reference

**Type:** Personal productivity / task tracker (full-stack, built with Claude Code)

## Technology Stack

| Layer | Technology |
|---|---|
| **Frontend** | React, TypeScript, Vite |
| **Styling** | Vanilla CSS (BEM methodology), CSS custom properties (theming, dark mode) |
| **State Management** | Zustand |
| **HTTP Client** | Axios (async/await + AbortController) |
| **Validation** | Zod (client + server) |
| **Backend** | Node.js, Express.js |
| **Database** | Microsoft SQL Server (MSSQL) |
| **DB Access** | `mssql` driver (`msnodesqlv8`) — raw parameterized T-SQL, no ORM |
| **Authentication** | JWT in httpOnly cookie, bcrypt password hashing |

## Implicit Skills & Concepts Demonstrated

- **Raw SQL / T-SQL** — no ORM by design; all queries are parameterized T-SQL through a shared connection pool
- **SQL Server (MSSQL)** — `UNIQUEIDENTIFIER` UUIDs, `CHECK` constraints for enums, composite indexes `(user_id, is_deleted, status, due_date)`
- **JWT authentication** — signed JWT in httpOnly cookie (never in localStorage), `withCredentials: true` on Axios client, server-side `protect` middleware reads and verifies cookie
- **bcrypt** — password hashing on signup, verification on login
- **httpOnly cookie** — XSS-resistant token storage, cleared on logout server-side
- **SQL injection prevention** — all queries use parameterized inputs via `mssql` driver
- **Soft delete pattern** — `is_deleted` flag; Archive view with restore; rows never physically deleted
- **Zod validation** — schemas for auth and task payloads on both client and server
- **Zustand** — global state management for React
- **AbortController** — cancels in-flight Axios requests on component unmount (custom hooks)
- **Feature-Sliced Design (FSD)** — frontend organized by feature (`auth`, `tasks`), each with `api/`, `components/`, `hooks/`, `models/`, `pages/`, `utils/` and barrel files
- **Express layered architecture** — Route → Middleware (auth/validation) → Controller → SQL Server
- **Vite** — frontend build tool and dev proxy
- **Local-date awareness** — client computes `YYYY-MM-DD` and passes to backend; avoids UTC timezone drift
- **Connection pool** — single shared pool created on startup, reused across requests
- **BEM CSS methodology** — structured CSS class naming convention
- **CSS custom properties** — theming and dark mode support
- **AuthGuard** — React component that gates routes by calling `GET /api/auth/me`
- **asyncHandler + errorHandler middleware** — centralized async error handling in Express
- **CRUD REST API** — tasks: create, read (dashboard/upcoming/all/archive), update, complete/uncomplete, soft-delete, restore

## Architecture Notes

- No ORM — raw T-SQL gives full control over queries and indexing
- JWT never exposed to client-side JS (httpOnly cookie)
- `user_id` always derived from verified session cookie, never from request body
- "Today" classification: `due_date < @today` (overdue), `= @today` (today), completed stamp cast to DATE
- All queries scoped with `is_deleted = 0` and `user_id = @user_id`
- Built fully with Claude Code (AI-assisted development with precise specifications and review)
