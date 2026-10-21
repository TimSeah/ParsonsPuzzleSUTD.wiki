Base URL: `http://localhost:5001/api` in development. Requests and responses are JSON.

## Authentication

Reading puzzles, generating and sending feedback are open. Creating, editing and deleting puzzles, and the educator routes, need the educator key:

```
Authorization: Bearer <EDUCATOR_KEY>
```

| Response | Meaning |
| --- | --- |
| `401 EDUCATOR_AUTH_REQUIRED` / `EDUCATOR_AUTH_INVALID` | No key, or the wrong key |
| `429 EDUCATOR_AUTH_RATE_LIMITED` | Too many wrong keys from this IP (10 per 15 min by default); this blocks the right key too until the window ends |
| `503 EDUCATOR_AUTH_NOT_CONFIGURED` | `EDUCATOR_KEY` is unset, or in production is the default or shorter than 16 characters |

## Health

| Request | Response |
| --- | --- |
| `GET /health` | `200 {"status": "OK", "database": "connected", ...}` when ready, `503 {"status": "STARTING", ...}` while the database connects |

## Puzzles

| Request | Purpose |
| --- | --- |
| `GET /puzzles` | Active puzzles that aren't waiting for review or rejected. Query: `category`, `difficulty`, `tags`, `search`, `source` (`local`, `educator` or `llm-generated`; anything else is `400 INVALID_SOURCE`), `limit` (default 50), `offset`. Returns `{ puzzles, pagination }`. |
| `GET /puzzles/:id` | One puzzle, or `404` |
| `GET /puzzles/category/:category` | Puzzles in a category. Query: `difficulty`, `limit`, `offset`. |
| `GET /puzzles/stats/summary` | Total and per-category counts |
| `POST /puzzles` | **Educator key.** Create a puzzle. Requires `id`, `title`, `displayTitle`, `statement`, `category`, `blocks` (at least 2, unique ids) and `solutionOrder` (every block id once). A duplicate `id` returns `409`. |
| `PUT /puzzles/:id` | **Educator key.** Update a puzzle. The result must still be a valid puzzle. Changing `statement`, `blocks` or `solutionOrder` marks it unverified and drops its Lean proof. |
| `DELETE /puzzles/:id` | **Educator key.** Mark a puzzle inactive (it stays in the database) |

`POST` and `PUT` only accept `title`, `displayTitle`, `statement`, `category`, `difficulty`, `tags`, `blocks` and `solutionOrder` (plus `id` on create). Fields such as `source`, `verification` and `review` are set by the server. `search` is matched as plain text.

Categories: `big-o`, `induction`, `set-theory`, `recursion`, `logic`, `combinatorics`, `graph-theory`, `data-structures`. Difficulties: `easy`, `medium`, `hard`. The data format is on [Puzzle format](Puzzle-Format).

## Generation

`POST /generate` returns an unseen verified puzzle, or generates one (see [Generation and verification](Generation-and-Verification)).

```json
{ "userId": "anon_…", "requestId": "…", "difficulty": "medium", "topics": ["induction"] }
```

A reused puzzle can be a verified AI puzzle or one an educator published. The response is the puzzle plus `source` (`"cache"` for a reused puzzle or `"generated"` for a new one) and `review` (`"pending"` for a new puzzle no educator has approved yet, otherwise `"approved"`).

`POST /generate/:puzzleId/tried` with `{ "userId": "…", "completed": true }` records an attempt, or a completion when `completed` is `true`. Returns `204`.

## Educator

All need the educator key.

| Request | Purpose |
| --- | --- |
| `GET /educator/session` | `204` if the key is accepted. Used by the sign-in form. |
| `GET /educator/review` | Generated puzzles waiting for review, oldest first (up to 100): `{ puzzles, total }`. Each has the statement, blocks, `solutionOrder`, `lean.source`, `lean.theoremName`, `verification.axioms` and the model. |
| `POST /educator/review/:id` | `{ "decision": "approve" \| "reject", "note": "optional reason" }`. Only works on a puzzle that is still pending; otherwise `404 NOT_IN_QUEUE`. An unknown decision returns `400 INVALID_DECISION`. |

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
| Wrong educator keys per IP | 10 per 15 min | `429 EDUCATOR_AUTH_RATE_LIMITED` |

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
| `POST /verify` | Check `{ "source", "theoremName", "timeoutMs" }`. Returns `status` (`verified`, `rejected`, `timeout`, `infrastructure_error`), `diagnostics`, `axioms`, `policyChecks` (including `kernelChecked`) and `policyVersion`. |

The worker returns `422` for a source that breaks the policy, `413` for a body that is too large, and `503` with `Retry-After` when its queue is full.
