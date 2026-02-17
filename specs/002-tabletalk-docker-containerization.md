# 002 TableTalk Docker Containerization Spec

## Objective
Containerize the static TableTalk app in `/app` using Nginx so it can run behind the host reverse proxy already targeting `127.0.0.1:25009`.

## Scope
### In Scope
- Docker image definition for static hosting.
- Nginx runtime config inside container.
- Host-to-container port mapping contract (`25009:80`).
- Health endpoint for runtime checks.
- Build/run/verify/rollback runbook.

### Out of Scope
- Docker Compose.
- Changes to host Nginx configuration.
- TLS certificate management inside container.
- Backend services.

## Files to Add During Implementation
- `Dockerfile`
- `.dockerignore`
- `docker/nginx.conf`

## Runtime Contract
- Base image: `nginx:alpine`
- App source copied from `/app` to `/usr/share/nginx/html`
- Nginx listens on container port `80`
- Host mapping is fixed: `25009:80`
- Container name: `tabletalk-web`
- Restart policy: `unless-stopped`

## Required Nginx Config Behavior
1. Static app routing
- `location /` must use fallback:
  - `try_files $uri $uri/ /index.html;`

2. Health check endpoint
- `location = /healthz` must return HTTP `200` and a short body like `ok`.

3. Static asset caching
- Cache long-lived assets (`/assets/*`) with cache headers.
- Keep `index.html` non-aggressively cached so updates are visible.

4. Security baseline
- Disable server tokens.
- Do not enable directory listing.

## Docker Build and Run Commands
```powershell
docker build -t tabletalk-web:latest .
docker run -d --name tabletalk-web -p 25009:80 --restart unless-stopped tabletalk-web:latest
```

## Operational Runbook
### Inspect and logs
```powershell
docker ps --filter "name=tabletalk-web"
docker logs --tail 200 tabletalk-web
```

### Restart
```powershell
docker restart tabletalk-web
```

### Stop and remove
```powershell
docker rm -f tabletalk-web
```

## Verification Steps
1. Container runtime check
```powershell
docker ps --filter "name=tabletalk-web"
```

2. App endpoint check
```powershell
curl -i http://127.0.0.1:25009/
```
- Expected: HTTP 200 and HTML payload containing `TableTalk`.

3. Health check
```powershell
curl -i http://127.0.0.1:25009/healthz
```
- Expected: HTTP 200.

4. Asset check
```powershell
curl -I http://127.0.0.1:25009/assets/tabletalk-poster.png
```
- Expected: HTTP 200 and content-type image.

5. Reverse proxy check
- Verify the host Nginx front door resolves and serves the same app content via its existing public endpoint.

## Failure Modes and Recovery
1. Port collision on `25009`
- Symptom: container fails to start with bind error.
- Recovery: stop conflicting process/container on `25009`, then re-run container.

2. Invalid Nginx config
- Symptom: container exits quickly, logs show config error.
- Recovery: fix `docker/nginx.conf`, rebuild image, redeploy container.

3. Bad release image
- Symptom: endpoint returns error or stale/missing assets.
- Recovery:
  - Keep prior tag (example `tabletalk-web:previous`).
  - Stop failing container.
  - Run previous tag with same port mapping.

## Acceptance Criteria
1. Docker image builds successfully with no errors.
2. Container starts and remains healthy under `--restart unless-stopped`.
3. `http://127.0.0.1:25009/` serves the TableTalk page.
4. `http://127.0.0.1:25009/healthz` returns HTTP 200.
5. Static assets load correctly from `/assets/`.
6. Existing host Nginx reverse-proxy path works end-to-end without host config changes.

## Process and Governance Requirements
- Commit immediately after creating/approving this spec (constitution rule).
- Commit each completed implementation task separately.
- Follow commit message format in `templates/git-commit-message.md`.
- Record each implementation step in simple language in `changelog.md`.
