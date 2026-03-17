# Setup & Installation

> This guide gets you from zero to a running local dev environment. See the [Architecture Overview](Architecture-Overview) once you're up and running.

---

## Prerequisites
View README.MD file and other documentation. eg. Confluence

Make sure you have the following installed before starting:

| Tool | Version | Notes |
|------|---------|-------|
| Node | 22 | Install via nvm — see below |
| npm | 6+ | Comes with Node 22 |
| Git | Any recent | `git --version` to check |
| Azure CLI | Latest | Required for cloud access |

### Install Node 22 via nvm

We pin to **Node 22** in production and development. Install nvm first if you don't have it:

```bash
# Install nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# Install and use Node 22
nvm install 22
nvm use 22

# Verify
node --version  # v22.x.x
npm --version   # 6.x or higher
```

The repo includes an `.nvmrc` file pinned to `22`. After installing Node 22, you can just run `nvm use` in the project directory.

[...]