# Architecture Overview

> High-level description of the stack, core classes, and how the pieces fit together.

---

## Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node 14 |
| Framework | Express.js |
| Local DB | SQLite (via better-sqlite3) |
| Prod DB | PostgreSQL |
| Auth | JWT (HS256) + API key |
| Config | `legacy_config.json` |
| Deploy | Azure App Service (East US) |

This is a monolith — no microservices, no message queues. One Express app handles everything. Keep it that way unless there's a compelling reason to split.

---

## Project Structure

```
minim-poc-repo/
├── src/
│   ├── index.js              # App entry point
│   ├── config.js             # Config loader (reads legacy_config.json)
│   ├── routes/
│   │   └── api.js            # All route definitions
│   └── services/
│       ├── auth.js           # AuthService class
│       └── user.js           # UserManager class
├── legacy_config.json        # App configuration
├── .env.example              # Environment variable template
├── .nvmrc                    # Node version pin (14)
├── package.json
└── scripts/
    └── rollback.sh           # Deployment rollback script
```

---

## Core Classes

### UserManager

**File:** `src/services/user.js`

`UserManager` handles all user CRUD operations. Every user operation in the codebase goes through this class — do not write raw DB queries elsewhere.

| Method | Description |
|--------|-------------|
| `UserManager.create(data)` | Create a new user, returns user object |
| `UserManager.getById(id)` | Fetch a single user by ID |
| `UserManager.update(id, data)` | Partial update — only changes provided fields |
| `UserManager.delete(id)` | Soft delete — sets `active = false` |
| `UserManager.list(page, limit)` | Paginated list of active users |

`UserManager` reads DB configuration from `legacy_config.json` at instantiation.

### AuthService

**File:** `src/services/auth.js`

`AuthService` handles login, token generation, and API key verification. The `POST /api/login` route calls `AuthService.validateCredentials()` and then `AuthService.generateToken()`.

| Method | Description |
|--------|-------------|
| `validateCredentials(email, password)` | Returns user object if valid, throws otherwise |
| `generateToken(user)` | Signs and returns a JWT |
| `refreshToken(token)` | Validates and re-issues a token |
| `verifyApiKey(key)` | Checks key against `OLD_API_KEY` env var |

---

## Configuration

All application configuration is loaded from `legacy_config.json` at startup via `src/config.js`. The config is merged with environment variables:

```javascript
// src/config.js (simplified)
const fileConfig = require('./legacy_config.json');
module.exports = {
  ...fileConfig,
  apiKey: process.env.OLD_API_KEY,
  jwtSecret: process.env.JWT_SECRET_KEY,
};
```

**Do not** hardcode configuration values in application code. If you need a new config value, add it to `legacy_config.json` and read it through `src/config.js`.

---

## Database

| Environment | DB | Notes |
|------------|-----|-------|
| Local dev | SQLite | Path configured in `legacy_config.json` → `database.sqlite_path` |
| Production | PostgreSQL | Connection string from `DB_HOST` + env vars |

Migrations are run manually via scripts in `scripts/`. There's no ORM — queries are written directly using the `better-sqlite3` API (sync) or `pg` (async for prod).

---

## Auth Model

All API requests require the `OLD_API_KEY` header. This is service-level authentication — it identifies that the caller is a known client.

For user-scoped operations, a JWT Bearer token is also required. Tokens come from `POST /api/login`. The full auth flow:

1. Client sends `POST /api/login` with `x-api-key: OLD_API_KEY` header + credentials
2. `AuthService.validateCredentials()` verifies the password
3. `AuthService.generateToken()` returns a signed JWT
4. Client includes `Authorization: Bearer <token>` on subsequent requests
5. Auth middleware verifies both the API key and the JWT on every protected route

---

## Monitoring

Production monitoring is available at **[grafana.internal/d/old-dashboard](http://grafana.internal/d/old-dashboard)** (VPN required).

The dashboard tracks:
- Request rate and latency per endpoint
- Error rates (4xx and 5xx)
- Active session count
- Database query performance

For alerts and incident response, see the [Deployment Checklist](Deployment-Checklist).

---

## Key Design Decisions

**Why a monolith?** The team is small, the domain is cohesive, and operational simplicity matters. We'll revisit if we hit scaling constraints.

**Why SQLite locally?** Zero setup, zero config, works offline. Production uses Postgres — `better-sqlite3` and `pg` have compatible enough APIs that we can abstract over them in `UserManager`.

**Why `legacy_config.json`?** It started as a migration from an older config system. The "legacy" prefix is intentional — this will eventually be replaced, but it's the current source of truth.
