Add "Tiered discount". Work red → green,
and apply Open/Closed along the way.

## Step 1 — Refactor toward OCP
- Replace the if/elif on discount type with a
  `DiscountStrategy` Protocol with implementations
  per existing variant (Percentage, FixedAmount)
- Per variant, first write a test that captures
  the current outcome
- pytest → red, refactor, pytest → green
- Don't change any other behaviour

## Step 2 — Add Tiered
- `Tiered(threshold: int, percentage: Decimal)`
- Above threshold: quantity × price × percentage
- Test first: threshold=10, pct=5%, quantity=12 → 60.00
- pytest → red, implement, pytest → green
- Edge cases: exact threshold, quantity below

## Step 3 — Wire via DI
- Register the strategies so QuoteService can pull
  them via Depends()
- Don't touch other endpoints

## Step 4 — End-to-end with Playwright
- Generate a Playwright test in `e2e/tiered-discount.spec.ts`
- Login → new quote → pick Tiered (threshold=10, pct=5%)
  → add line with quantity=12 → assert that the UI shows
  €60.00 discount, total adds up, status stays "draft"
- Run `npx playwright test` — make it green
- Edge case: same flow with quantity=9 → discount €0.00
