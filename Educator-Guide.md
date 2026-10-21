## Dashboard

Open **Educator** in the header. The dashboard shows how many puzzles exist, split by category and difficulty, and whether the server is **Online**. Anyone can browse it.

![Educator dashboard with the review queue](images/educator-dashboard.png)

## Sign in

Publishing and reviewing need the educator key, which the course team sets as `EDUCATOR_KEY` on the server (see [Configuration](Configuration#backend-backendenv)). Press **Sign in** and enter it. It is kept until you close the tab or press **Sign out**.

If you publish without signing in, or the key has changed on the server, the sign-in box opens and the puzzle is saved once you sign in. Ten wrong keys in 15 minutes block sign-in from that network for a while.

## Review AI-generated puzzles

Lean checks that a generated proof is correct, not that it proves what the puzzle says. A new AI-generated puzzle goes only to the student who asked for it until an educator approves it. These puzzles wait in the **Review queue**.

For each puzzle, compare the statement with the Lean theorem. Open **Steps in the intended order** to read the proof as students will, and **Lean theorem** for the formal statement and the axioms it uses.

- **Approve**: other students can now get the puzzle.
- **Reject…**: the puzzle is never served again. You can add a short reason.

Puzzles generated before the queue existed count as approved.

## Create a puzzle

Start a puzzle with **Create puzzle**, or pick a category under **Quick create** to start with that category selected.

The form has three sections. If something is missing when you publish, the message appears under the field that needs fixing.

**Details**

- **Category**: Big O Notation, Mathematical Induction, Recursion, Set Theory, Logic, Combinatorics, Graph Theory or Data Structures.
- **Difficulty**: Easy, Medium or Hard.
- **Title (LaTeX)**, for example `\text{Prove } n^2 + n^3 = \Theta(n^3)`.
- **Display title**: the same title as plain text, used where LaTeX isn't rendered.
- **Statement (LaTeX)**: what the student proves.

**Tags**: pick at least one. Click suggested tags for the category or type your own. Tags are lower-cased and duplicates are blocked.

**Proof steps**: add at least two, in the correct order. Students get them shuffled.

1. Type a step in LaTeX. A preview appears under the box.
2. Press **Add step** or Ctrl+Enter.
3. Reorder by dragging the grip, or with **↑** and **↓**. The bin icon deletes a step.

![Proof steps with a live LaTeX preview](images/puzzle-creator.png)

Switch to **Preview** to see the puzzle as students will and try solving it. Then press **Publish puzzle**.

Puzzles created here are not checked by Lean and skip the review queue. Only AI-generated puzzles are (see [Generation and verification](Generation-and-Verification)).

## LaTeX tips

- Wrap words in `\text{...}`: `\text{For all } n \ge 1`
- Fractions and sums: `\frac{a}{b}`, `\sum_{i=1}^{n}`
- Relations: `\le`, `\ge`, `\neq`, `\in`, `\notin`, `\subseteq`
- Type one backslash in the form. Double backslashes are only needed when editing JSON files directly.

To make students choose a symbol, put a placeholder in a step with the correct symbol after a colon. It renders as a button that students click to cycle through the choices, and the symbol is graded with the step:

```
0 {{op:\leq}} f(n)              n {{op:\geq|>}} 1              f(n) = {{complexity:O}}(g(n))
```

Use `|` when more than one symbol makes the step true. The form rejects a placeholder without an answer, or with an answer that isn't one of its choices. In **Preview** and in the step list the answers are filled in.

| Placeholder | Choices |
| --- | --- |
| `{{op:…}}` | `<` `\leq` `=` `\geq` `>` `\neq` (`\le`, `\ge` and `\ne` also work) |
| `{{complexity:…}}` | `O` `\Omega` `\Theta` |
| `{{quantifier:…}}` | `\forall` `\exists` `\exists!` `\nexists` |
| `{{logic:…}}` | `\land` `\lor` `\neg` |
| `{{setop:…}}` | `\in` `\notin` `\subseteq` `\subset` `\supseteq` `\supset` |
| `{{cupcap:…}}` | `\cap` `\cup` `\setminus` |

## Publishing and backups

Publishing saves the puzzle to the course database. Students get it from **New puzzle**, with either **Bundled** or **AI generated** selected, if it matches their difficulty and topics. A copy is also kept in your browser.

If the server can't be reached, the puzzle is saved in your browser only and a category JSON file is downloaded. The dialog tells you students can't see it yet. Publish again once the server is back, or give the file to the project maintainer to import. Don't replace a bundled puzzle file with it: it only contains the puzzles saved in your browser.

If the server rejects the puzzle, the error appears above **Publish puzzle** and your form is kept.

**Export all** downloads `all-puzzles-export.json` with up to 1,000 puzzles from the server, or the puzzles in your browser if the server is offline. It is not a full database backup.

## Good puzzles

- Each step should follow from the ones before it.
- Split long arguments into small steps; a step should be one idea.
- Use specific tags such as `asymptotic-analysis` rather than `analysis`.
- Solve your puzzle in **Preview** before publishing.

To practise with ready-made content, see [Sample puzzles](Sample-Puzzles).
