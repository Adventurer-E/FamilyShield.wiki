# Step 1 · Request ("Ask for support")

<img src="https://raw.githubusercontent.com/wiki/Adventurer-E/FamilyShield/images/request.png" width="300" align="right" alt="Request screen">

The borrower describes what happened, how much they need and how they'd like
to repay, then sends it to their trusted circle.

**Drawn by:** `packages/sdk/src/ui/screens/Request.tsx` (component `Request`).

<br clear="right">

## What's on it → where it comes from

| Part | Code (in `Request.tsx`) | Data / rule |
| --- | --- | --- |
| Step bar "Step 1 of 4 · Request" | `<Screen … step={1}>` | Step names in `STEP_LABELS`, `packages/sdk/src/ui/kit.tsx` |
| **What happened?** chips (Car repair, Medical bill…) | `REASONS`, read from `data.config.reasons` | `data/reasons.csv`: one row per chip, in order. Each has a `label` and a `template`, the text pre-filled in "What it's for" |
| **How much do you need?** − $1,500 + | the `fs-stepper` block | Starts at `default_request`; limits from `min_request`, `max_request`, `request_step`, all in `data/settings.csv` |
| "In steps of $250, from $500 to $5,000" | below the stepper | same settings |
| **What it's for** text box | `<textarea id="fs-purpose">` | Pre-filled from the reason's `template` in `reasons.csv`; once the user types, it stops changing. What they send is saved as `purpose` in `loans.csv` |
| **Preferred repayment** (6 / 10 / 12 months, $/month) | `rules.terms.map(...)` | `terms_months` in `settings.csv`; the one selected at first is `default_term_months`. The monthly amount **includes the fee**: `estimateMonthly()` in `packages/core/src/selectors.ts` |
| Grey privacy note with the fee | `<Notice>` | `fee_rate_percent` in `settings.csv`; `feeFor()` in `packages/core/src/config.ts` |
| **Send to my trusted circle** | `send()` | see below |

## What "Send" does

1. `api.createRequest({ reason, purpose, amount, months })`
2. → `createRequest` in `packages/service/src/service.ts`: refuses if you
   already have an open request, then asks the rules to create one.
3. → `createLoanCase` in `packages/core/src/loan.ts`: checks the amount and
   term against the settings and creates one *pending* offer per circle member.
4. → saved as a new row in `loans.csv`, plus one row per family member in `offers.csv`.
5. The screen switches to [Offers](Screen-Offers). Relatives listed in
   `data/auto_replies.csv` answer by themselves a few seconds later.

If a check fails (say, an amount out of range), the error message from
`loan.ts` appears in a red box at the top of the screen.

## Common changes

- **Reword, reorder or hide a reason:** edit `label` or `template` in
  `data/reasons.csv`, move its row, or delete it. No code. Lenders see the same
  label. Keep the `id` (`car`, `medical`, `job` or `other`), because loans
  already in `loans.csv` refer to it.
- **Add a new kind of reason** (e.g. "Home repair"):
  1. Add a row `home,Home repair,…` to `data/reasons.csv`.
  2. Add `'home'` to the `Reason` type in `packages/core/src/types.ts`.
  3. Add `'home'` to `REASONS` in `packages/core/src/loan.ts` and in `packages/service/src/database.ts`.
  4. Optionally add it to `DEFAULT_REASONS` in `packages/core/src/reasons.ts` (used only if `reasons.csv` is missing).
  5. Run `npm run check`. Type errors will point at anything you missed.
- **Change the default amount ($1,500) or term (10 months):** `default_request`
  and `default_term_months` in `data/settings.csv`, no code. The amount must be
  between `min_request` and `max_request`, and the term one of `terms_months`.
- **Change limits, step or terms:** `data/settings.csv`, no code.
- **Reword the privacy note:** the text inside `<Notice>`.
