# API reference

Base URL: `http://localhost:5001/api` in development. Requests and responses are JSON. There is no authentication.

## Health

| Request | Response |
| --- | --- |
| `GET /health` | `200 {"status": "OK", "database": "connected", ...}` when ready, `503 {"status": "STARTING", ...}` while the database connects |

## Puzzles

| Request | Purpose |
| --- | --- |
| `GET /puzzles` | Active puzzles. Query: `category`, `difficulty`, `tags`, `search`, `limit` (default 50), `offset`. Returns `{ puzzles, pagination }`. |
| `GET /puzzles/:id` | One puzzle, or `404` |
| `GET /puzzles/category/:category` | Puzzles in a category. Query: `difficulty`, `limit`, `offset`. |
| `GET /puzzles/stats/summary` | Total and per-category counts |
| `POST /puzzles` | Create a puzzle. Requires `id`, `title`, `displayTitle`, `statement`, `category`, `blocks`, `solutionOrder`. A duplicate `id` returns `409`. |
| `PUT /puzzles/:id` | Update a puzzle |
| `DELETE /puzzles/:id` | Mark a puzzle inactive (it stays in the database) |

Categories: `big-o`, `induction`, `set-theory`, `recursion`, `logic`, `combinatorics`, `graph-theory`, `data-structures`. Difficulties: `easy`, `medium`, `hard`. The data format is on [Puzzle format](Puzzle-Format).

## Generation

`POST /generate` returns an unseen verified puzzle, or generates one (see [Generation and verification](Generation-and-Verification)).

```json
{ "userId": "anon_…", "requestId": "…", "difficulty": "medium", "topics": ["induction"] }
```

The response is the puzzle plus `source`: `"cache"` for a reused puzzle or `"generated"` for a new one.

`POST /generate/:puzzleId/tried` with `{ "userId": "…", "completed": true }` records an attempt, or a completion when `completed` is `true`. Returns `204`.

## Feedback

`POST /feedback` with `rating` (1–5), `comment` (1–2000 characters), and optional `email`, `page` and `userId`. Invalid input returns `400 INVALID_FEEDBACK`.

## Limits

| Limit | Default | Error |
| --- | --- | --- |
| All requests per IP | 100 per 15 min | `429` |
| `POST /generate` per IP | 10 per 15 min | `429 GENERATION_RATE_LIMITED` |
| Fresh generations per user per UTC day | 10 | `429 GENERATION_QUOTA_EXCEEDED` |
| Fresh generations per IP per UTC day | 30 | `429 GENERATION_QUOTA_EXCEEDED` |
| Fresh generations running per user | 1 | `429 GENERATION_IN_PROGRESS` |
| Fresh generations running per backend process | 4 | `503 GENERATION_BUSY` |
| Feedback per IP | 5 per 15 min | `429 FEEDBACK_RATE_LIMITED` |

Reused puzzles don't count against the generation limits. Settings are on [Configuration](Configuration#backend-backendenv). The user ID is chosen by the browser, so per-user limits aren't a security boundary.

## Other errors

| Error | Meaning |
| --- | --- |
| `503 DATABASE_STARTING` / `DATABASE_UNAVAILABLE` | MongoDB isn't connected yet |
| `422 LEAN_VERIFICATION_FAILED` | No attempt produced a proof Lean accepted |
| `OPENAI_NOT_CONFIGURED`, `OPENAI_AUTH_FAILED`, `OPENAI_RATE_LIMITED`, `OPENAI_TIMEOUT`, `OPENAI_INVALID_JSON`, … | OpenAI is not set up, refused the request or returned something unusable |
| `400 INVALID_DIFFICULTY`, `INVALID_TOPIC`, `INVALID_USER_ID`, `INVALID_REQUEST_ID` | Bad generation request |

## Lean worker

Internal service; only the backend should reach it.

| Request | Purpose |
| --- | --- |
| `GET /health` | Lean and Mathlib versions, and the compile queue |
| `POST /verify` | Check `{ "source", "theoremName", "timeoutMs" }`. Returns `status` (`verified`, `rejected`, `timeout`, `infrastructure_error`), `diagnostics`, `axioms` and `policyChecks`. |
| `POST /syntax-check` | Currently the same full check as `/verify` |

The worker returns `422` for a source that breaks the policy, `413` for a body that is too large, and `503` with `Retry-After` when its queue is full.
