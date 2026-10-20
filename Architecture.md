```text
Browser (React + Vite)
  ├── bundled puzzles (offline fallback)
  └── Express API ──── MongoDB
        └── Astra generation ── OpenAI (writes the puzzle and a Lean proof)
                             └── Lean worker (compiles the proof, then re-checks it in the kernel)
```

## Repository layout

```text
frontend/      React app (Vite, Vitest)
backend/       Express API, Mongoose models, generation service
lean-worker/   HTTP service that compiles and re-checks Lean proofs
scripts/       npm start / npm run doctor launcher (dev.mjs)
.devcontainer/ Dev container for Codespaces and VS Code
docker-compose.yml, package.json (repo scripts), eslint.config.js, start.cmd, start.sh
```

Each service has its own `package.json`. The root `package.json` only has shared scripts and the lint setup.

## Frontend

**Routes** (`src/App.jsx`): `/student`, `/educator` and `/feedback`. Anything else redirects to `/student`.

| Folder | Contents |
| --- | --- |
| `pages/` | `StudentPage`, `EducatorPage`, `FeedbackPage` |
| `components/puzzle/` | `PuzzleDisplay` (the board, drag and tap controls, practice and challenge rules), `ProofBlock`, `ProofValidationDisplay` |
| `components/educator/` | `PuzzleCreator`, `ReviewQueue`, `EducatorSignInDialog`, `CustomTagInput`, `PuzzleSuccessModal`, category data |
| `components/layout/` | `PuzzleSettings` (source, difficulty, topics) |
| `components/navigation/` | Header and the mobile tab bar |
| `components/renderers/` | `KatexRenderer`: renders LaTeX and turns placeholders into symbol buttons |
| `components/ui/` | `Dialog`, `DictionaryModal`, `StatusIndicator`, `ThemeToggle`, `LoadingState` |
| `hooks/` | `useAppState` (API or bundled puzzles), `usePuzzles` / `useApiHealth`, `useTheme`, `useMediaQuery` |
| `services/` | `puzzleService` (the only API client), `puzzleManagerService` (educator saving, stats and offline fallback), `puzzleLoader` (bundled JSON), `educatorSession` (educator key), `userIdentity` |
| `utils/` | `ProofValidator` scores an arrangement against `solutionOrder` and builds hints; `placeholders` parses, cycles and grades symbol placeholders |
| `data/` | Dictionary terms and the bundled puzzles (`data/puzzles/*.json`) |
| `styles/`, `index.css` | Theme colours and spacing tokens (`index.css`) and shared classes such as `.btn`, `.card` and `.notice` (`styles/ui.css`) |

**How the student page gets puzzles.** The app polls `/api/health`. While the API is healthy it lists puzzles from the database; otherwise it falls back to the bundled JSON and shows a notice. With **Bundled** selected, **New puzzle** picks a bundled puzzle matching the difficulty and topic tags. With **AI generated** it calls `POST /api/generate`, and records attempts and completions with `POST /api/generate/:id/tried`.

**Checking answers** happens in the browser. `ProofValidator` compares the student's order with the puzzle's `solutionOrder`, and each step's symbols with the answers written in its placeholders. Lean is not involved at this point (see [Generation and verification](Generation-and-Verification)).

**Educator saving.** `puzzleManagerService.savePuzzle` posts to `/api/puzzles` with the educator key and keeps a copy in the browser. If the request can't reach the server, it saves locally and downloads a JSON file. A `401` opens the sign-in box and retries once.

**Browser storage**

| Key | Holds |
| --- | --- |
| `pp_theme` | Light or dark theme |
| `parsons-puzzle-anonymous-user-id` | Anonymous user ID sent with generation requests and feedback |
| `student_submode` | Practice or Challenge, whichever was used last |
| `challenge_lockout:<puzzle id>` | Lockout state for a puzzle |
| `puzzles_<category>` | Educator puzzles saved in this browser |
| `educator_key` (session storage) | The educator key, until the tab is closed or the educator signs out |

## Backend

| Path | Contents |
| --- | --- |
| `server.js` | Express setup: security headers, CORS, rate limits, routes, `/api/health` |
| `routes/` | `puzzles.js`, `generation.js`, `feedback.js`, `educator.js` (sign-in check and review queue; see [API reference](API-Reference)) |
| `services/generationService.js` | The Astra flow: reuse a verified puzzle or generate and verify a new one |
| `services/openaiPuzzleService.js`, `promptBuilder.js` | OpenAI requests and prompts |
| `services/puzzleContract.js` | Validates generated puzzles and ties each step to the Lean proof |
| `services/leanClient.js` | Calls the Lean worker and only accepts complete, passing results |
| `services/generationLimits.js` | Per-IP, per-user and daily generation limits |
| `services/educatorAuth.js` | Educator key check and the failed-attempt limit |
| `services/review.js` | Which puzzles may be served (not pending or rejected) and the review queue view |
| `services/database.js` | MongoDB connection and reconnects |
| `models/` | `Puzzle`, `PuzzleHistory`, `GenerationUsage`, `Feedback` (see [Database](Database)) |
| `scripts/` | Import bundled puzzles; export feedback; re-check stored Lean proofs |

## Lean worker

A small Node HTTP server with no npm dependencies. `server.js` receives a proof, compiles it with `lake env lean`, then runs `Checker.lean` in a separate process to replay it through the kernel. `verifier.js` applies the source policy and turns the results into policy checks, and `limiter.js` queues checks so only a few run at once. Mathlib is pinned in `lake-manifest.json`. Details are on [Generation and verification](Generation-and-Verification) and in [`lean-worker/README.md`](https://github.com/TimSeah/ParsonsPuzzleSUTD/blob/main/lean-worker/README.md).
