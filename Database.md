The backend stores everything in MongoDB. Use a local MongoDB server or an Atlas cluster.

## Connect

Set `MONGODB_URI` in `backend/.env`:

```env
MONGODB_URI=mongodb://127.0.0.1:27017/parsonspuzzle
```

For Atlas, create a database user, allow your IP under network access, and paste the connection string Atlas gives you, including the database name. URL-encode special characters in the password.

Start the backend with `npm run dev:backend` and open http://localhost:5001/api/health. It returns `200` with `"database": "connected"` once connected, and `503` until then. The backend keeps retrying in the background.

## Collections

| Collection | Contents |
| --- | --- |
| `puzzles` | Puzzle content. Generated puzzles also store their Lean proof, verification result, model details, a content fingerprint and a review status (`pending`, `approved`, `rejected`). Deleting a puzzle through the API only marks it inactive. |
| `puzzlehistories` | Which puzzles each anonymous user has seen, tried and completed, so AI-generated requests don't repeat puzzles |
| `generationusages` | Daily counters for the generation limits. Old entries expire automatically. |
| `feedbacks` | Student feedback |

Students are identified by an anonymous ID stored in the browser. There are no student accounts, so history doesn't follow a student between browsers. Educators share one key (see [Configuration](Configuration#backend-backendenv)).

## Import the bundled puzzles

A new database is empty. To copy the puzzles that ship with the app into it:

```bash
npm --prefix backend run migrate
```

The script reads `frontend/src/data/puzzles/` and connects using `backend/.env`; the API doesn't need to be running.

- Puzzles with an existing ID are **overwritten** and marked active again. Back up any edited puzzles first.
- Imported puzzles are stored with `source: "local"`, so they aren't served as educator puzzles. Databases imported before October 2026 stored them as `educator`; run the import again to fix that.
- Other puzzles are left alone.
- If it can't connect, it says so and exits with an error. A single puzzle that fails is reported and skipped, so read the output.

Check the result at http://localhost:5001/api/puzzles (the response includes `pagination.total`) or http://localhost:5001/api/puzzles/category/big-o. The app also has the bundled puzzles built in, so seeing a puzzle on the Student page doesn't prove the import worked.

## Re-check stored proofs

After the Lean policy version goes up, generated puzzles verified under the old version are no longer reused. To re-check them with the running Lean worker:

```bash
npm --prefix backend run reverify -- --dry-run   # report only
npm --prefix backend run reverify
```

Puzzles that pass are reused again. Puzzles that fail are marked rejected by Lean. Timeouts and worker errors leave a puzzle as it was, so you can run it again.

## Export feedback

There is no admin screen for feedback yet. Export it as JSON:

```bash
npm --prefix backend run feedback:export > feedback.json
```
