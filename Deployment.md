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

The backend runs with `NODE_ENV=production`, so publishing and reviewing need an `EDUCATOR_KEY` of at least 16 characters in `backend/.env`; the `educator` development key is refused.

**Turning on generation**

1. Put `OPENAI_API_KEY`, `OPENAI_MODEL` and `EDUCATOR_KEY` in `backend/.env`. Compose loads that file into the backend if it exists (Compose 2.24 or newer). The database, port, CORS and Lean settings in `docker-compose.yml` override the file's local values.
2. Run `docker compose --profile generation up --build`.

The first Lean build downloads Lean and the Mathlib cache, so it takes a while and the image is several GB. Each proof check loads Mathlib, so give Docker several GB of memory.

**API address**: the frontend's API URL is fixed at build time by the `VITE_API_BASE_URL` build argument (`http://localhost:5000/api`). Change it before building for other machines.

## Demo site

[timseah.github.io/ParsonsPuzzleSUTD](https://timseah.github.io/ParsonsPuzzleSUTD/) is a static build of the frontend on GitHub Pages, published by `.github/workflows/pages.yml` whenever `frontend/` changes on `main`.

Pages can only serve files, so `npm run build:demo` (`vite build --mode demo`) swaps the API client for `frontend/src/demo/demoApi.js`, which keeps everything in the browser's `localStorage`:

| Feature | In the demo |
| --- | --- |
| Bundled puzzles, practice and challenge | Same as the full app |
| AI generated | A fixed set of sample puzzles (`demo/samplePuzzles.js`) whose Lean proofs were checked with the real worker |
| Educator sign-in | Not needed |
| Publishing, review queue | Work, but only in that browser |
| Feedback | Accepted, not sent |

A banner on every page says this. To try the demo locally, run `npm run dev:demo`. Normal builds don't include the demo code. If you add sample puzzles, check their Lean proofs with the worker first.

## Without Docker

- **Frontend**: set `VITE_API_BASE_URL` to the deployed API, run `npm run build`, and serve `frontend/dist/` from any static host with all routes falling back to `index.html`.
- **Backend**: run `npm --prefix backend start` with `NODE_ENV=production`, `FRONTEND_URL` set to the frontend's origin, a strong `EDUCATOR_KEY`, and the other settings from [Configuration](Configuration).
- **Lean worker**: run it on a machine with Lean and Mathlib set up, reachable only from the backend.

## Before going public

- Educators share one key. Use a long random `EDUCATOR_KEY`, give it only to course staff, and change it if it leaks. Students don't sign in, so anyone who can reach the site can request generations within the rate limits and daily quotas.
- Serve the site and API over HTTPS so the educator key isn't sent in plain text.
- Set `TRUST_PROXY` behind a reverse proxy or load balancer so rate limits use the client's IP.
- The Lean worker compiles untrusted proofs before re-checking them. Run it in its own container with CPU, memory and network limits. Its source policy is a second line of defence, not a sandbox.
- Generated puzzles are only reused if they were verified under the current Lean policy version and approved by an educator. After a policy change, run `npm --prefix backend run reverify` (see [Database](Database#re-check-stored-proofs)); until then, requests generate new puzzles.
