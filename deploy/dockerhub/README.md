# Docker Hub deployment

This directory contains deployment assets for the maintained Docker Hub image:

```text
duansq/hermes-webui
```

## GitHub → Docker Hub publishing

The fork has a GitHub Actions workflow at `.github/workflows/dockerhub-publish.yml`.

Required repository secrets on `zerostwo/hermes-webui`:

- `DOCKERHUB_USERNAME`: `duansq`
- `DOCKERHUB_TOKEN`: a Docker Hub access token with permission to push `duansq/hermes-webui`

The workflow publishes on:

- pushes to `main`
- `v*` tags
- manual `workflow_dispatch`

Tags include:

- `latest` — current default-branch image
- `stable` — same default-branch image, intended for production compose files
- `sha-<short-sha>` — immutable commit image
- `X.Y.Z` and `X.Y` — release images for `v*` git tags

The workflow also publishes `deploy/dockerhub/DOCKERHUB_README.md` to the Docker Hub repository overview when Docker Hub credentials are configured.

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

Keep secrets in `/srv/hermes-webui/.env`; do not commit that file. For general user-facing instructions, use `DOCKERHUB_README.md`.
