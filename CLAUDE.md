# BudgetCheck – engineering hours cross-check

## What this is
`Engineering hours cross-check cheat sheet.html` is a single-file, self-contained HTML tool (no build, no dependencies).
It cross-checks budgeted engineering hours in design-and-build offers of a Dutch construction contractor
serving industrial clients (industry, food & pharma, district heating, water treatment).
It works from an offer value and project choices: it splits the offer into a typical cost breakdown, takes the
engineering slice, converts it to benchmark hours and compares them with the discipline leads' own estimates.

Users: engineering discipline leads and the engineering department unit manager.

## Ground rules from the user
- Keep it a **high-level benchmark**. Do not add deliverable-level detail (P&ID hours, IO-list split between E&I and IA, etc.).
- Priority is **consistency and soundness**: no double counting (e.g. margin in both the sell rate and the AK/W lines),
  one clear cost basis, clear scope boundaries.
- Percentages in the lookup `DB` are public rules of thumb or judgement values; to be calibrated later with the
  company's own close-out data.

## Code map (all in the HTML file)
- `DB`: lookup values (engineering base % by size, type and brownfield factors, phase weights, discipline split,
  IA, indirects, supply & install profile, low/high range).
- `ITEMS` / `GROUPS`: cost items and categories.
- `model()`: computes typical and used percentages; `render()`: KPIs, table, Sankey; `verdict()`: user hours check.
- State is saved in `localStorage` under `ehc2`.

## Status
- 2026-12-16: review done, see `docs/review-2026-12.md`. No code changes made yet.
- Open question for the user: which are the department's **three disciplines**? The tool assumes
  Process / Piping & mech / E&I; the user's description suggests Process / E&I / IA. Settle this before restructuring.
- Next step offered: implement the cost-basis fix (review §1) and §2.2–2.4.
