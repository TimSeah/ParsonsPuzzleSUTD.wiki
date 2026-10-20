Each service reads its own environment file. Copy the example next to it and edit the copy. `.env` files are ignored by Git.

## Frontend: `frontend/.env`

These values are bundled into the browser, so they must not contain secrets. Restart Vite after changing them.

| Variable | Default | Purpose |
| --- | --- | --- |
| `VITE_API_BASE_URL` | `http://localhost:5001/api` | Backend API address. Set it before `npm run build` for production. |
| `VITE_API_TIMEOUT_MS` | `30000` | Timeout for normal API requests |
| `VITE_GENERATION_TIMEOUT_MS` | `1200000` | Timeout for a generation request (20 minutes) |

## Backend: `backend/.env`

**Server**

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `5001` | API port |
| `NODE_ENV` | | `production` restricts CORS to `FRONTEND_URL`; otherwise any localhost origin is allowed |
| `FRONTEND_URL` | | Allowed CORS origin in production |
| `TRUST_PROXY` | unset | Number of proxy hops, for example `1`, when behind a reverse proxy. Without it, rate limits see the proxy's IP. |

**Educator sign-in**

| Variable | Default | Purpose |
| --- | --- | --- |
| `EDUCATOR_KEY` | unset | Shared key for publishing, editing and reviewing puzzles. `educator` (from `.env.example`) works for local development only. In production the backend refuses that value and anything shorter than 16 characters. Without a valid key, those routes return `503`. |
| `EDUCATOR_AUTH_WINDOW_MS`, `EDUCATOR_AUTH_MAX_FAILURES` | 15 min, `10` | Wrong keys allowed per IP before sign-in is blocked for the rest of the window |

Generate a production key with:

```bash
node -e "console.log(require('crypto').randomBytes(24).toString('base64url'))"
```

Everyone with the key can publish and review, so share it only with course staff, and change it if it leaks.

**Database**

| Variable | Default | Purpose |
| --- | --- | --- |
| `MONGODB_URI` | `mongodb://localhost:27017/parsonspuzzle` | Connection string, local or Atlas |
| `MONGODB_SERVER_SELECTION_TIMEOUT_MS`, `MONGODB_CONNECT_TIMEOUT_MS` | `30000` | Connection timeouts |
| `MONGODB_REQUEST_WAIT_MS` | `30000` | How long a generation request waits for the database |
| `MONGODB_RETRY_MIN_MS`, `MONGODB_RETRY_MAX_MS` | `2000`, `30000` | Reconnect back-off |
| `MONGODB_DNS_SERVERS` | `1.1.1.1,8.8.8.8` | Fallback DNS servers for Atlas SRV lookups |

**Generation (OpenAI and Lean)**

| Variable | Default | Purpose |
| --- | --- | --- |
| `OPENAI_API_KEY` | | Required for fresh generation |
| `OPENAI_MODEL` | | Model to use. The example value is a placeholder; set a model your account can access. |
| `OPENAI_ASSISTANT_NAME` | | Name shown in logs and prompts (`Astra` in the example) |
| `OPENAI_SERVICE_TIER` | `auto` | OpenAI service tier |
| `OPENAI_BACKGROUND` | `true` | Runs requests in background mode and polls for the result. Set `false` to wait on a single request. |
| `OPENAI_TIMEOUT_MS` | `300000` | Timeout per OpenAI attempt |
| `OPENAI_POLL_INTERVAL_MS` | `2000` | Polling interval in background mode |
| `OPENAI_REPAIR_ATTEMPTS` | `2` | Extra attempts after a malformed or rejected proof |
| `LEAN_VERIFY_URL` | `http://localhost:3001/verify` | Lean worker endpoint |
| `LEAN_TIMEOUT_MS` | `90000` | Timeout for a whole Lean check: queue time, compile and the trusted kernel re-check |

**Limits**

| Variable | Default | Purpose |
| --- | --- | --- |
| `RATE_LIMIT_WINDOW_MS`, `RATE_LIMIT_MAX_REQUESTS` | 15 min, `100` | All API requests per IP (the health check is exempt) |
| `GENERATION_RATE_LIMIT_WINDOW_MS`, `GENERATION_RATE_LIMIT_MAX` | 15 min, `10` | `POST /api/generate` requests per IP |
| `GENERATION_DAILY_LIMIT_PER_USER` | `10` | Fresh generations per user per UTC day. `0` turns it off. |
| `GENERATION_DAILY_LIMIT_PER_IP` | `30` | Fresh generations per IP per UTC day. `0` turns it off. |
| `GENERATION_MAX_CONCURRENT` | `4` | Fresh generations running at once in one backend process |
| `FEEDBACK_RATE_LIMIT_WINDOW_MS`, `FEEDBACK_RATE_LIMIT_MAX` | 15 min, `5` | Feedback submissions per IP |

Serving an existing verified puzzle doesn't count against the generation limits.

## Lean worker

Set these in the environment of the worker process (or the `lean-worker` service in Docker Compose).

| Variable | Default | Purpose |
| --- | --- | --- |
| `HOST` | `127.0.0.1` | Bind address. The Docker image uses `0.0.0.0` on a private network. |
| `PORT` | `3001` | Port |
| `LEAN_MAX_CONCURRENT` | `1` | Compiles running at once. Each one loads Mathlib and uses a lot of memory. |
| `LEAN_MAX_QUEUE` | `2` | Requests allowed to wait. Further requests get `503`. |
| `LEAN_TIMEOUT_MS` | `30000` | Default compile timeout when the request doesn't set one. The compile and the kernel re-check are each capped at 30 seconds. |
| `MAX_SOURCE_BYTES` | `20000` | Largest Lean source accepted |
