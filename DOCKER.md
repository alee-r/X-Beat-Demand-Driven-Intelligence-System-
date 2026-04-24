# Dockerized FYP Stack

## Services

- `mongo` - shared MongoDB database
- `xbeat-backend` - main API (`/api/v1`)
- `xbeat-conductor` - crawler/background job
- `xbeat-price-settler` - price settler/background job
- `bachat-bazaar-frontend` - Vite app (served by Nginx)
- `xbeat-frontend` - CRA app (served by Nginx)
- `shophub-frontend` - Next.js app (standalone runtime)

## One-command startup

```bash
cp .env.example .env
docker compose up --build
```

This default startup assumes MongoDB Atlas (or any external Mongo URI) from `xbeat/backend/.env`.

## Published ports (defaults)

- `shophub-frontend`: `http://localhost:3000`
- `xbeat-frontend`: `http://localhost:3001`
- `bachat-bazaar-frontend`: `http://localhost:5173`
- `xbeat-backend`: `http://localhost:8000`
- `mongo`: `localhost:27017`

## Environment variable strategy

- Root `.env` is for Docker Compose interpolation (ports + frontend build API URL).
- Backend services load `xbeat/backend/.env` first (your development env), then `xbeat/backend/.env.docker` for Docker-only overrides.
- Frontend API URLs are injected at build time with Docker build args via `PUBLIC_API_URL`.
- This keeps container runtime behavior aligned with local development while still fixing container-specific differences.

## Optional local Mongo container

`mongo` is behind the `local-db` profile and is not required for Atlas usage.

Run with local Mongo:

```bash
docker compose --profile local-db up --build
```

## Notes

- The conductor is set to continuous mode in Docker (`CRAWLER_RUN_ONCE=false`).
- Update `JWT_SECRET` in `xbeat/backend/.env.docker` before production deployment.
