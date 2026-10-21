When a student asks for an **AI generated** puzzle, the backend (`backend/services/generationService.js`) either reuses a verified puzzle or creates a new one.

## Flow

1. **Reuse first.** Look for an active puzzle that matches the difficulty and topics and isn't waiting for review or rejected: either an AI puzzle that passed Lean under the current policy version, or a puzzle an educator published (trusted, not Lean-checked), and this user hasn't seen. If one exists, return it. This doesn't touch OpenAI and doesn't count against the limits.
2. **Check limits.** One fresh generation per user at a time, a cap per backend process, and daily caps per user and per IP (see [API reference](API-Reference#limits)).
3. **Ask OpenAI** for a puzzle as structured JSON: the statement, the student-facing steps, and a complete Lean theorem. Easy puzzles have 4–7 steps, Medium 7–10, Hard 9–12.
4. **Check the contract** (`puzzleContract.js`): required fields, unique step IDs, a valid solution order, and that each step's `leanFragment` appears in the Lean source in solution order. This ties the steps students arrange to the proof Lean checks.
5. **Check with Lean.** Send the proof to the Lean worker (see below).
6. **Repair.** If the JSON is malformed or Lean rejects the proof, send the errors back to OpenAI and try again, up to `OPENAI_REPAIR_ATTEMPTS` more times.
7. **Save and return.** Store the puzzle with its verification result (axioms used, policy version), model details and a fingerprint to spot duplicates, marked `pending` [review](#educator-review). The student who asked gets it straight away. If the same statement and proof already exist and were rejected or are still pending, the model is asked for a different puzzle instead.

If every attempt fails, the API returns `422 LEAN_VERIFICATION_FAILED`, or `503` if the worker itself was unavailable.

## What counts as verified

The worker checks a proof in three steps:

1. **Source policy.** Before Lean runs, `verifier.js` rejects `sorry`/`admit`, `axiom`, `unsafe`, commands such as `#eval` and `#exit`, macros, notation and other metaprogramming, string literals, IO, `debug.*` options, `private` theorems, `module` headers and imports outside Mathlib.
2. **Compile.** The proof is compiled to an `.olean` file. It must have no errors and no warnings; lint warnings such as unused variables are allowed.
3. **Trusted re-check.** `Checker.lean` runs in a separate process. It loads the compiled declarations without running any of the proof's code, replays every one through the Lean kernel on top of Mathlib (as `leanchecker` does), confirms the named theorem is a theorem from that file, and reads the axioms it uses. Only `propext`, `Classical.choice` and `Quot.sound` are allowed, which rules out `sorry`, `native_decide` and custom axioms.

Because the axioms come from the re-check, a proof can't fake them, and a declaration that never went through the kernel is caught. Each of steps 2 and 3 is capped at 30 seconds. A warm check takes about 25 seconds.

The backend also rejects any result that doesn't report every check (including `kernelChecked`), so an older worker can't pass a proof by leaving checks out. The full policy is in [`lean-worker/README.md`](https://github.com/TimSeah/ParsonsPuzzleSUTD/blob/main/lean-worker/README.md).

## Educator review

Lean proves the Lean theorem. Nothing proves that the English statement or the steps mean the same thing, so a person checks that.

New generated puzzles are saved with `review.status: "pending"`. The student who generated one sees it with a note that it hasn't been reviewed. Nobody else gets it, and it doesn't appear in the public puzzle routes, until an educator approves it in the review queue on the Educator page (see the [Educator guide](Educator-Guide#review-ai-generated-puzzles)). Rejected puzzles are never served again. Puzzles without a review status, including ones generated before the queue existed, count as approved.

## Limits of the check

- Students' answers are compared with `solutionOrder` in the browser, not compiled.
- Bundled and educator-created puzzles are not checked by Lean.
- Compiling still runs the proof's elaboration inside the worker. The source policy keeps code out of it, and the worker should run in its own locked-down container (see [Deployment](Deployment)).

## Policy versions

Each verified puzzle stores the policy version it passed (`LEAN_POLICY_VERSION` in `backend/services/leanClient.js`). Only puzzles at the current version are reused. Raise the version when the rules get stricter, and older puzzles stop being served.

The current version is 3 (kernel re-check). To re-check puzzles verified under an older version so they can be reused, run with the Lean worker up:

```bash
npm --prefix backend run reverify -- --dry-run   # report only
npm --prefix backend run reverify
```

It checks one puzzle at a time. A puzzle that times out or hits a worker error is left as it was.
