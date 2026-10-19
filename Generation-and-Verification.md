# Generation and verification

When a student asks for an **AI generated** puzzle, the backend (`backend/services/generationService.js`) either reuses a verified puzzle or creates a new one.

## Flow

1. **Reuse first.** Look for an active puzzle that matches the difficulty and topics, passed Lean under the current policy version, and this user hasn't seen. If one exists, return it. This doesn't touch OpenAI and doesn't count against the limits.
2. **Check limits.** One fresh generation per user at a time, a cap per backend process, and daily caps per user and per IP (see [API reference](API-Reference#limits)).
3. **Ask OpenAI** for a puzzle as structured JSON: the statement, the student-facing steps, and a complete Lean theorem. Easy puzzles have 4–7 steps, Medium 7–10, Hard 9–12.
4. **Check the contract** (`puzzleContract.js`): required fields, unique step IDs, a valid solution order, and that each step's `leanFragment` appears in the Lean source in solution order. This ties the steps students arrange to the proof Lean checks.
5. **Compile with Lean.** Send the proof to the Lean worker.
6. **Repair.** If the JSON is malformed or Lean rejects the proof, send the errors back to OpenAI and try again, up to `OPENAI_REPAIR_ATTEMPTS` more times.
7. **Save and return.** Store the puzzle with its verification result (axioms used, policy version), model details and a fingerprint to spot duplicates.

If every attempt fails, the API returns `422 LEAN_VERIFICATION_FAILED`, or `503` if the worker itself was unavailable.

## What counts as verified

The worker accepts a proof only if all of these hold:

- It compiles with no errors and no warnings. Lint warnings such as unused variables are allowed.
- The named theorem exists, and `#print axioms`, which the worker appends, shows it uses only `propext`, `Classical.choice` and `Quot.sound`. This rules out `sorry`, `native_decide` and custom axioms.
- It imports only Mathlib.
- It passes the source policy, which rejects `sorry`/`admit`, `axiom`, `unsafe`, commands such as `#eval` and `#exit`, macros, notation and other metaprogramming, string literals, IO and `debug.*` options.

The backend also rejects any result that doesn't report every check, so an older worker can't pass a proof by leaving checks out. The full policy is in [`lean-worker/README.md`](https://github.com/TimSeah/ParsonsPuzzleSUTD/blob/main/lean-worker/README.md).

## Limits of the check

- Lean proves the Lean theorem. Nothing proves that the English text of a step, or the puzzle statement, means the same thing. That still needs a person to review it.
- Students' answers are compared with `solutionOrder` in the browser, not compiled.
- Bundled and educator-created puzzles are not checked by Lean.
- The axioms report comes from compiling the untrusted file itself, so the source policy is what stops a proof from faking it. Checking a compiled `.olean` in a separate process would be stronger (issue #13).

## Policy versions

Each verified puzzle stores the policy version it passed (`LEAN_POLICY_VERSION` in `backend/services/leanClient.js`). Only puzzles at the current version are reused. Raise the version when the rules get stricter, and older puzzles stop being served.
