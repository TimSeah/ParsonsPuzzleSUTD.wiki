## Scripts

Run these from the repository root.

| Command | Does |
| --- | --- |
| `npm start` | Asks to install missing dependencies, then starts everything that is set up (see [Getting started](Getting-Started#quick-start)) |
| `npm run doctor` | Checks Node, dependencies, `backend/.env`, MongoDB, OpenAI and Lean without changing anything |
| `npm run setup` | Install root tooling, frontend and backend (`npm ci`) |
| `npm run dev` | Frontend dev server |
| `npm run dev:backend` | Backend with auto-restart |
| `npm run dev:lean` | Lean worker |
| `npm run dev:fullstack` | Same as `npm start` |
| `npm run build` | Production build in `frontend/dist/` |
| `npm run preview` | Serve the production build |
| `npm run dev:demo`, `npm run build:demo` | Run or build the in-browser demo (see [Deployment](Deployment#demo-site)) |
| `npm run lint` | ESLint for all three packages |
| `npm test` | Frontend, backend, Lean worker and launcher tests |
| `npm run test:frontend`, `test:backend`, `test:lean`, `test:scripts` | One suite |
| `npm run test:watch` | Frontend tests in watch mode |

Extra arguments are passed through, for example `npm run dev -- --port 5180` or `npm run test:frontend -- src/hooks`.

Backend-only scripts: `npm --prefix backend run migrate` (import bundled puzzles), `npm --prefix backend run feedback:export`, and `npm --prefix backend run reverify` (re-check stored Lean proofs after the policy changes; see [Generation and verification](Generation-and-Verification#policy-versions)).

## Tests

| Package | Runner | Where |
| --- | --- | --- |
| Frontend | Vitest + React Testing Library (jsdom) | Next to the code, `*.test.js(x)`. Setup in `frontend/src/test/`. |
| Backend | `node:test` | `backend/test/` |
| Lean worker | `node:test` | `lean-worker/test/`. Tests the source policy, result parsing and queue; no Lean install needed. |
| Launcher | `node:test` | `scripts/dev.test.mjs` |

The tests mock OpenAI, MongoDB and Lean. They don't prove those services work; use the checks on [Getting started](Getting-Started#6-check-it-works) for that.

Frontend tests need Node 22.22+ or 24.15+.

## CI

GitHub Actions runs on every pull request and on pushes to `main`:

| Workflow | Jobs |
| --- | --- |
| `ci.yml` | Lint, build (including the demo) and all tests on Node 22 and 24, then `npm run doctor`. Builds the frontend and backend Docker images. Validates `docker-compose.yml` and the dev container. |
| `lean-worker-image.yml` | When `lean-worker/` changes: builds the Lean image, then checks it accepts a correct proof (with the kernel re-check), rejects a wrong one, rejects `sorry` and `native_decide`, and that the kernel re-check catches a forged theorem (about 12 minutes) |
| `pages.yml` | On pushes to `main` that touch `frontend/`, or on demand: builds the demo and publishes it to GitHub Pages |

## Conventions

- Use the theme tokens in `frontend/src/index.css` (for example `var(--color-fg-default)`) and the shared classes in `frontend/src/styles/ui.css` instead of hard-coded colours, so both themes work.
- Mobile layout starts below 768px (`MOBILE_QUERY` in `useMediaQuery.js`).
- Keep secrets in `backend/.env`. Never add them to a `VITE_` variable.
- Keep `lean-toolchain` and `lake-manifest.json` pinned together.
- Don't commit `node_modules/`, `frontend/dist/` or `lean-worker/.lake/`.

## Contributing

1. Branch from `main`. See [`CONTRIBUTING.md`](https://github.com/TimSeah/ParsonsPuzzleSUTD/blob/main/CONTRIBUTING.md).
2. Make the change with tests.
3. Run `npm run lint`, `npm test` and `npm run build`.
4. Update this wiki if behaviour changes.
5. Open a pull request; CI must pass before merging.
