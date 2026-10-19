# Deployment

## Docker Compose

`docker-compose.yml` in the repository root builds each service from its own folder.

```bash
docker compose up --build                        # frontend, backend, MongoDB
docker compose --profile generation up --build   # also the Lean worker
docker compose down                              # stop; data stays in the mongodb_data volume
```

| Service | Built from | Address |
| --- | --- | --- |
| `frontend` | `frontend/Dockerfile`: Node 22 build, served by Nginx (`frontend/nginx.conf`) | http://localhost:3000 |
| `backend` | `backend/Dockerfile`: Node 22, production dependencies, non-root user | http://localhost:5000/api |
| `mongodb` | `mongo:7` | localhost:27017 |
| `lean-worker` | `lean-worker/Dockerfile`: Lean 4.32.0 and the Mathlib cache, non-root user | Internal only, `http://lean-worker:3001` |

Without the `generation` profile, AI generation is unavailable. Bundled and database puzzles, publishing and feedback still work.

**Turning on generation**

1. Put `OPENAI_API_KEY` and `OPENAI_MODEL` in `backend/.env`. Compose loads that file into the backend if it exists (Compose 2.24 or newer). The database, port, CORS and Lean settings in `docker-compose.yml` override the file's local values.
2. Run `docker compose --profile generation up --build`.

The first Lean build downloads Lean and the Mathlib cache, so it takes a while and the image is several GB. Each proof check loads Mathlib, so give Docker several GB of memory.

**API address**: the frontend's API URL is fixed at build time by the `VITE_API_BASE_URL` build argument (`http://localhost:5000/api`). Change it before building for other machines.

## Without Docker

- **Frontend**: set `VITE_API_BASE_URL` to the deployed API, run `npm run build`, and serve `frontend/dist/` from any static host with all routes falling back to `index.html`.
- **Backend**: run `npm --prefix backend start` with `NODE_ENV=production`, `FRONTEND_URL` set to the frontend's origin, and the other settings from [Configuration](Configuration).
- **Lean worker**: run it on a machine with Lean and Mathlib set up, reachable only from the backend.

## Before going public

- There is no login. Anyone who can reach the API can create, edit and delete puzzles and request generations. Add authentication before exposing it.
- Set `TRUST_PROXY` behind a reverse proxy or load balancer so rate limits use the client's IP.
- The Lean worker checks untrusted proofs. Run it in its own container with CPU, memory and network limits. Its source policy is a second line of defence, not a sandbox.
- Generated puzzles are only reused if they were verified under the current Lean policy version. After a policy change, requests generate new puzzles until enough are verified again.
