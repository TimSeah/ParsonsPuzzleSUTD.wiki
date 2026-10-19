# Puzzle format

The puzzles that ship with the app live in `frontend/src/data/puzzles/`, one file per category:

| File | Category key |
| --- | --- |
| `big-o-proofs.json` | `big-o` |
| `induction-proofs.json` | `induction` |
| `recursion-proofs.json` | `recursion` |
| `set-theory-proofs.json` | `set-theory` |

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
        { "id": "step-2", "latex": "\\therefore n {{op}} 0" }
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
| `solutionOrder` | Block IDs in the correct order |

Backslashes are doubled inside JSON strings (`\\frac`), but typed once in the educator form.

## Placeholders

A placeholder in a block's LaTeX becomes a dropdown on the Student page:

| Placeholder | Choices |
| --- | --- |
| `{{op}}` | <, ≤, =, ≥, >, ≠ |
| `{{complexity}}` | O, Ω, Θ |
| `{{quantifier}}` | ∀, ∃, ∃!, ∄ |
| `{{logic}}` | ∧, ∨, ¬ |
| `{{setop}}` | ∈, ∉, ⊂, ⊆, ⊃, ⊇, ∅ |

## Database puzzles

Puzzles in MongoDB use the same fields plus `category` (one of the keys above, or `logic`, `combinatorics`, `graph-theory`, `data-structures`). Generated puzzles also carry their Lean proof and verification result.

Editing the JSON files changes the bundled puzzles only. To copy them into the database, run the import on [Database](Database#import-the-bundled-puzzles).
