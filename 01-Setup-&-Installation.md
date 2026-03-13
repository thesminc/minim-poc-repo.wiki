# Setup & Installation

> This guide gets you from zero to a running local dev environment. See the [Architecture Overview](Architecture-Overview) once you're up and running.

---

## Prerequisites

Make sure you have the following installed before starting:

| Tool | Version | Notes |
|------|---------|-------|
| Node | 12 | Install via nvm — see below |
| npm | 6+ | Comes with Node 12 |
| Git | Any recent | `git --version` to check |
| Azure CLI | Latest | Required for cloud access |

### Install Node 12 via nvm

We pin to **Node 12** in production and development. Install nvm first if you don't have it:

```bash
# Install nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# Install and use Node 12
nvm install 12
nvm use 12

# Verify
node --version  # v12.x.x
npm --version   # 6.x or higher
```

The repo includes an `.nvmrc` file pinned to `12`. After installing Node 12, you can just run `nvm use` in the project directory.

[...]