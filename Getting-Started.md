## Quick start

```bash
git clone https://github.com/TimSeah/ParsonsPuzzleSUTD.git
cd ParsonsPuzzleSUTD
npm start
```

On Windows you can double-click `start.cmd`; on macOS or Linux run `./start.sh`. Both only run `npm start`.

`npm start` runs `scripts/dev.mjs`, a dependency-free script you can read first. It asks before installing anything (`npm ci` from the lockfiles), starts the frontend, and also starts the API when `backend/.env` points at a MongoDB and the Lean worker when Lean and Mathlib are installed. If a usual port is busy it picks the next free one. Ctrl+C stops everything.

Without a backend the app shows a notice and uses the bundled puzzles: choose **Bundled** in the puzzle settings and press **New puzzle**.

`npm run doctor` checks your setup without changing anything and says how to enable the rest.

**No local installs:** open the repository in GitHub Codespaces or in VS Code with the Dev Containers extension. You get Node 22 and MongoDB, dependencies are installed, and `npm start` runs the frontend and API. The Lean worker isn't included because it needs several GB.

## Full stack

The full app has three services plus MongoDB:

| Service | Address | Needed for |
| --- | --- | --- |
| Frontend (Vite) | http://localhost:5173 | Everything |
| Backend (Express) | http://localhost:5001/api | Database puzzles, publishing, feedback, generation |
| Lean worker | http://127.0.0.1:3001 | AI generation |
| MongoDB | local or Atlas | Backend storage |

### 1. Prerequisites

- Node.js 22.12 or newer, and Git
- MongoDB running locally, or an Atlas cluster
- [Elan](https://lean-lang.org/install/manual/) (Lean's toolchain manager), with `lake` on your PATH
- An OpenAI API key with access to a model that supports structured output
- A few GB of free disk space for Mathlib

### 2. Install

```bash
npm run setup
```

This installs the root tooling, `frontend/` and `backend/` (`npm start` offers to do the same). The Lean worker has no npm dependencies.

### 3. Configure

```bash
cp frontend/.env.example frontend/.env
cp backend/.env.example backend/.env
```

In PowerShell use `Copy-Item` instead of `cp`. The frontend defaults already point at `http://localhost:5001/api`. In `backend/.env`, set at least:

```env
MONGODB_URI=mongodb://127.0.0.1:27017/parsonspuzzle
OPENAI_API_KEY=your-key
OPENAI_MODEL=a-model-your-account-can-use
EDUCATOR_KEY=educator
```

`EDUCATOR_KEY` is the key educators enter to publish and review puzzles. `educator` is fine locally; production needs a long random key (see [Configuration](Configuration#backend-backendenv)).

Never put secrets in a `VITE_` variable; those are bundled into the browser. All settings are listed on [Configuration](Configuration).

### 4. Set up Lean and Mathlib

```bash
cd lean-worker
elan toolchain install leanprover/lean4:v4.32.0
npm run setup
lake env lean --version
cd ..
```

`npm run setup` runs `lake update` and `lake exe cache get`, which downloads prebuilt Mathlib files. The first run takes a while. Review any change to `lake-manifest.json` before committing it.

### 5. Run

```bash
npm start
```

This starts the frontend, backend and Lean worker together and prints their addresses. Start MongoDB separately. To run them in separate terminals instead, use `npm run dev`, `npm run dev:backend` and `npm run dev:lean`.

### 6. Check it works

1. http://localhost:5001/api/health returns `"database": "connected"`, and http://127.0.0.1:3001/health returns `"status": "ok"`.
2. A new database is empty. Import the bundled puzzles with `npm --prefix backend run migrate` (see [Database](Database)) or publish one from the Educator page.
3. On the Educator page, press **Sign in** and enter your `EDUCATOR_KEY`.
4. On the Student page, choose **AI generated**, pick a difficulty and press **New puzzle**. A fresh generation can take a few minutes. The new puzzle then appears in the Educator page's review queue.

To check Lean and Mathlib directly, run this from `lean-worker/`:

```bash
printf 'import Mathlib\nexample (n : Nat) : n + 0 = n := by simp\n' | lake env lean --stdin
```

The first `import Mathlib` after a restart reads several GB and can take minutes; later checks take about 25 seconds.

To run everything in containers instead, see [Deployment](Deployment).
