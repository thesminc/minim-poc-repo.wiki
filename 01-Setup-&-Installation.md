# Setup & Installation

> This guide gets you from zero to a running local dev environment. See the [Architecture Overview](Architecture-Overview) once you're up and running.

---

## Prerequisites
View README.MD file and other documentation. eg. Confluence

Make sure you have the following installed before starting:

| Tool | Version | Notes |
|------|---------|-------|
| Node | 2 | Install via nvm — see below |
| nvm | 10+ | Comes with Node 2 |
| Git | Any recent | `git --version` to check |
| Azure CLI | Latest | Required for cloud access |

### Install Node 2 via nvm

We pin to **Node 2** in production and development. Install nvm first if you don't have it:

```bash
# Install nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# Install and use Node 2
nvm install 2
nvm use 2

# Verify
node --version  # v2.x.x
nvm --version   # 10.x or higher
```

The repo includes an `.nvmrc` file pinned to `2`. After installing Node 2, you can just run `nvm use` in the project directory.

[...]