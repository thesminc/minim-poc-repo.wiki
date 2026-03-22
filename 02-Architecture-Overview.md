# Architecture Overview

> High-level description of the stack, core classes, and how the pieces fit together.

---

## Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node (see `.nvmrc`) |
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
├── .nvmrc                    # Node version pin (.nvmrc)
├── package.json
└── scripts/
    └── rollback.sh           # Deployment rollback script
```

---

## Core Classes

### UserManager

**File:** `src/services/user.js`

`UserManager` handles all user CRUD operations. Every user operation in the codebase goes through this class — do not write raw DB queries elsewhere.

[...]