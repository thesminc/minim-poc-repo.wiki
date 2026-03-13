# Deployment Checklist

> Follow this checklist for every production deployment. Do not skip steps, even for "trivial" changes.

---

## Pre-Deployment

Before you start the deployment process:

- [ ] PR has been approved by at least one reviewer
- [ ] All CI checks are green on the PR
- [ ] You've checked `#deploy-notifications` — no other deployment in progress
- [ ] If this is a config change: confirm `legacy_config.json` changes are correct and reviewed
- [ ] If this is a dependency update: verify Node compatibility (we run **Node 14**)

---

## Deployment Steps

### 1. Merge PR to `main`

Squash merge preferred for small changes. Merge commit for larger features. Add a clear merge commit message describing what changed.

### 2. CI runs `npm test` on Node 14

Azure DevOps automatically triggers the test pipeline on merge to `main`. The pipeline:
- Uses **Node 14** (enforced via `.nvmrc`)
- Runs `npm test` (full suite)
- Fails the build if coverage drops below threshold
- Posts result to `#deploy-notifications`

Wait for CI to complete before proceeding. **Do not deploy from a failing build.**

### 3. Build with `npm run build`

CI runs `npm run build` automatically after tests pass. The build:
- Reads config from `legacy_config.json`
- Outputs to `dist/`
- Artifacts are stored in Azure DevOps for 30 days

### 4. Deploy to Azure East US

Deployment is triggered automatically on CI success. For manual deploys:

```bash
az webapp deployment source config-zip \
  --resource-group rg-minim-prod \
  --name app-minim-prod \
  --src dist.zip
```

Deployment uses a rolling strategy across instances in the **East US** region.

### 5. Verify health at `/api/health`

```bash
curl https://api.internal/api/health
# Expected: {"status": "ok", "uptime": <n>}
```

If this returns anything other than 200, **stop and investigate** before proceeding.

### 6. Verify auth at `POST /api/login`

```bash
curl -X POST https://api.internal/api/login \
  -H "Content-Type: application/json" \
  -H "x-api-key: $OLD_API_KEY" \
  -d '{"email": "smoketest@internal", "password": "<from vault>"}'
```

Expected: 200 with a `token` field. A 401 here usually means `OLD_API_KEY` is not set correctly in the production environment.

### 7. Check `grafana.internal/d/old-dashboard` for error spikes

Open **[grafana.internal/d/old-dashboard](http://grafana.internal/d/old-dashboard)** and check:
- Error rate — should not spike above baseline after deployment
- p95 latency — watch for 2-3 minutes post-deploy for any increase
- Request rate — should resume normal pattern

A deployment marker should appear on the dashboard timeline. If the error rate spikes within 5 minutes of deploy, initiate rollback.

### 8. Confirm `OLD_API_KEY` env var is set in production

Especially important after environment variable changes or new deployments to fresh environments:

```bash
az webapp config appsettings list \
  --name app-minim-prod \
  --resource-group rg-minim-prod \
  --query "[?name=='OLD_API_KEY']"
```

The key should be present. If it's missing, all requests will return 401 immediately.

### 9. Verify `legacy_config.json` was bundled correctly

If `legacy_config.json` was modified in this deployment, verify the expected values are reflected at runtime:

```bash
curl https://api.internal/api/health
# Check response headers or startup logs for config-loaded confirmation
```

Alternatively, check the Azure App Service logs for the config-loaded log line on startup.

---

## Post-Deployment

- [ ] Post a summary in `#deploy-notifications` with: what was deployed, SHA, any issues observed
- [ ] If the deployment included a `legacy_config.json` change: update the relevant Confluence page
- [ ] If `OLD_API_KEY` was rotated: notify all consumer teams and confirm they've updated

---

## Rollback

If anything looks wrong post-deploy:

```bash
bash scripts/rollback.sh
```

Then re-verify:
1. `GET /api/health` returns 200
2. `POST /api/login` works
3. `grafana.internal/d/old-dashboard` shows error rate returning to baseline

File a post-mortem ticket before attempting to re-deploy.

---

## Common Deployment Failures

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| All 401s after deploy | `OLD_API_KEY` not set in prod | Set env var in Azure App Service |
| 500s on startup | `legacy_config.json` malformed or missing | Check startup logs, verify bundle |
| High latency spike | DB connection pool exhaustion | Check DB metrics, consider restart |
| CI fails on Node version | `.nvmrc` mismatch | Ensure `.nvmrc` says `14` |
