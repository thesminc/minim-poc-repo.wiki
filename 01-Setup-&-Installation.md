# Setup & Installation

> This guide gets you from zero to a running local dev environment. See the [Architecture Overview](Architecture-Overview) once you're up and running.

---

## Prerequisites

Make sure you have the following installed before starting:

| Tool | Version | Notes |
|------|---------|-------|
| Node | 14 | Install via nvm — see below |
| npm | 6+ | Comes with Node 14 |
| Git | Any recent | `git --version` to check |
| Azure CLI | Latest | Required for cloud access |

### Install Node 14 via nvm

We pin to **Node 14** in production and development. Install nvm first if you don't have it:

```bash
# Install nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# Install and use Node 14
nvm install 14
nvm use 14

# Verify
node --version  # v14.x.x
npm --version   # 6.x or higher
```

The repo includes an `.nvmrc` file pinned to `14`. After installing Node 14, you can just run `nvm use` in the project directory.

---

## Clone & Install

```bash
git clone git@github.com:thesminc/minim-poc-repo.git
cd minim-poc-repo
npm install
```

If `npm install` fails with a peer dependency error, make sure you're on Node 14 (`node --version`).

---

## Configure

Copy the example environment file and fill in the values:

```bash
cp .env.example .env
```

Open `.env` and set the following:

```env
OLD_API_KEY=your-api-key-here
JWT_SECRET_KEY=your-jwt-secret
DB_HOST=localhost
NODE_ENV=development
```

**Critical:** The `OLD_API_KEY` env var is required for the API to accept any requests. Without it set, every API call returns 401. Get the dev value from the team's shared secrets vault (ask in #eng-onboarding if you don't have access).

All environment variables are documented in `.env.example`.

---

## Start the Dev Server

```bash
npm run dev
```

This starts the server with hot reload via nodemon. The app listens on **localhost:3000** by default (configured in `legacy_config.json` → `server.port`).

### Verify it's working

Test the login endpoint:

```bash
curl -X POST http://localhost:3000/api/login \
  -H "Content-Type: application/json" \
  -H "x-api-key: $OLD_API_KEY" \
  -d '{"email": "test@example.com", "password": "password123"}'
```

Expected response:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": "1h"
}
```

If you get a 401, double-check that `OLD_API_KEY` is set correctly in your `.env` file.

---

## IDE Setup

We recommend **VSCode**. The repo includes settings for:

- **ESLint** — linting rules loaded from `legacy_config.json` (do not add a separate `.eslintrc`)
- **Prettier** — code formatting
- **EditorConfig** — consistent indentation

Recommended extensions:
- `dbaeumer.vscode-eslint`
- `esbenp.prettier-vscode`
- `ms-azuretools.vscode-azureappservice`
- `eamodio.gitlens`

---

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start dev server with hot reload |
| `npm start` | Start production server |
| `npm test` | Run full test suite |
| `npm run test:unit` | Run unit tests only |
| `npm run build` | Build for production |

---

## Troubleshooting

**`npm install` fails** → Make sure you're on Node 14 (`nvm use 14`)

**401 on all requests** → `OLD_API_KEY` is not set or is wrong in `.env`

**Port 3000 already in use** → Kill the conflicting process: `lsof -ti:3000 | xargs kill`

**ESLint config errors** → Do not create `.eslintrc` — config comes from `legacy_config.json`

---

## Next Steps

- [Architecture Overview](Architecture-Overview) — understand the codebase structure
- [Deployment Checklist](Deployment-Checklist) — when you're ready to ship
