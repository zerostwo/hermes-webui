# duansq Docker deployment

This directory contains the minimal deployment file for the personal image published to Docker Hub as `duansq/hermes-webui`.

## GitHub → Docker Hub publishing

The fork has a GitHub Actions workflow at `.github/workflows/dockerhub-publish.yml`.

Required repository secrets on `zerostwo/hermes-webui`:

- `DOCKERHUB_USERNAME`: `duansq`
- `DOCKERHUB_TOKEN`: a Docker Hub access token with permission to push `duansq/hermes-webui`

The workflow publishes on:

- pushes to `duansq/main`
- `v*` tags
- manual `workflow_dispatch`

Tags include `latest` for the default branch, a branch tag, a short SHA tag, and semver tags for `v*` releases.

## `/srv/hermes-webui` deployment

Copy `compose.yaml` into `/srv/hermes-webui/compose.yaml`, create `/srv/hermes-webui/.env` with at least `HERMES_WEBUI_PASSWORD=...`, then run:

```bash
cd /srv/hermes-webui
docker compose pull
docker compose up -d
curl -fsS http://127.0.0.1:${HERMES_WEBUI_HOST_PORT:-18787}/health
```

Routine upgrade:

```bash
cd /srv/hermes-webui
docker compose pull && docker compose up -d
curl -fsS http://127.0.0.1:${HERMES_WEBUI_HOST_PORT:-18787}/health
```

Keep secrets in `/srv/hermes-webui/.env`; do not commit that file.
