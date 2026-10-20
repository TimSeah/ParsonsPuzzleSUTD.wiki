The puzzles that ship with the app live in `frontend/src/data/puzzles/`, one file per category:

| File | Category key |
| --- | --- |
| `big-o-proofs.json` | `big-o` |
| `induction-proofs.json` | `induction` |
| `recursion-proofs.json` | `recursion` |
| `set-theory-proofs.json` | `set-theory` |
| `logic-proofs.json` | `logic` |
| `combinatorics-proofs.json` | `combinatorics` |
| `graph-theory-proofs.json` | `graph-theory` |
| `data-structures-proofs.json` | `data-structures` |

Each file has a category name, a description and a `puzzles` array:

```json
{
  "category": "Mathematical Induction",
  "description": "Example proof collection",
  "puzzles": [
    {
      "id": "example-nonnegative",
      "title": "n \\ge 0",
      "displayTitle": "Natural numbers are nonnegative",
      "statement": "\\text{For } n \\in \\mathbb{N}, n \\ge 0",
      "difficulty": "easy",
      "tags": ["natural-numbers"],
      "blocks": [
        { "id": "step-1", "latex": "n \\in \\mathbb{N}" },
        { "id": "step-2", "latex": "\\therefore n {{op:\\geq}} 0" }
      ],
      "solutionOrder": ["step-1", "step-2"]
    }
  ]
}
```

| Field | Notes |
| --- | --- |
| `id` | Unique across all puzzles |
| `title`, `statement` | LaTeX |
| `displayTitle` | Plain text |
| `difficulty` | `easy`, `medium` or `hard` |
| `tags` | Used by the topic filters on the Student page |
| `blocks` | The steps. `id` must be unique within the puzzle. |
| `solutionOrder` | Block IDs in the correct order. Grading compares against this exact order, so a puzzle needs exactly one valid order: label steps ("Case 1", "First", "Similarly") where two could swap. |

Backslashes are doubled inside JSON strings (`\\frac`), but typed once in the educator form.

## Placeholders

A placeholder in a block's LaTeX becomes a symbol button on the Student page. Students click it to cycle through the choices, and it is graded with the block. Write the correct symbol after a colon, and separate alternatives with `|`:

```
"0 {{op:\\leq}} f(n)"      "n {{op:\\geq|>}} 1"      "f(n) = {{complexity:O}}(g(n))"
```

| Placeholder | Choices |
| --- | --- |
| `{{op:…}}` | `<` `\leq` `=` `\geq` `>` `\neq` |
| `{{complexity:…}}` | `O` `\Omega` `\Theta` |
| `{{quantifier:…}}` | `\forall` `\exists` `\exists!` `\nexists` |
| `{{logic:…}}` | `\land` `\lor` `\neg` |
| `{{setop:…}}` | `\in` `\notin` `\subseteq` `\subset` `\supseteq` `\supset` |
| `{{cupcap:…}}` | `\cap` `\cup` `\setminus` |

`\le`, `\ge` and `\ne` are accepted for `\leq`, `\geq` and `\neq`, and `{{set:…}}` for `{{setop:…}}`. A test (`puzzleLoader.test.js`) checks that every bundled placeholder has a valid answer.

## Database puzzles

Puzzles in MongoDB use the same fields plus `category` (one of the keys above). Generated puzzles also carry their Lean proof, the verification result and a review status (`pending`, `approved` or `rejected`; see [Generation and verification](Generation-and-Verification#educator-review)).

Editing the JSON files changes the bundled puzzles only. To copy them into the database, run the import on [Database](Database#import-the-bundled-puzzles).
