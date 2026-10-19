# Troubleshooting

| Problem | What to check |
| --- | --- |
| "Can't load puzzles from the server" | The backend isn't reachable. Check it is running on port 5001 and that `VITE_API_BASE_URL` matches. Restart Vite after changing `frontend/.env`. |
| `/api/health` returns 503 | MongoDB isn't connected. Check the service is running, or for Atlas, your IP allowlist, user and password. The backend retries on its own. |
| No puzzles on a new database | Import the bundled puzzles (`npm --prefix backend run migrate`) or publish one from the Educator page. |
| No bundled puzzle matches | Clear the topic filters or pick another difficulty. |
| `lake` not found | Install Elan and open a new terminal so its `bin` folder is on PATH. |
| Lean or Mathlib import fails | Run `npm run setup` in `lean-worker/`. Keep `lean-toolchain` and `lake-manifest.json` in step. |
| Generation fails straight away | Check `OPENAI_API_KEY`, `OPENAI_MODEL` and the worker's `/health`. |
| Generation times out | Check worker health and backend logs. The OpenAI, Lean and frontend timeouts are separate settings (see [Configuration](Configuration)). |
| 429 from `/api/generate` | A generation limit was hit. The `error` field says which one (see [API reference](API-Reference#limits)). |
| CORS error in the browser | In development only `localhost` and `127.0.0.1` origins are allowed. In production, `FRONTEND_URL` must match the site's origin exactly. |
| Published puzzle is missing | Reload the Student page. If the publish dialog said the server was unavailable, the puzzle is only in your browser. |
| Port already in use | Stop the other process, or change the port and the URL that points to it. |
