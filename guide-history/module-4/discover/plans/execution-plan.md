# Execution Plan: Module 4

## Files to change
1. **`claim_rules.py`**: Fill in the `decide_claim()` function body (currently raises `NotImplementedError`).

## What I will build

### In `decide_claim()`
1. **Parse the expense date** from the ISO string to a `datetime.date` object.
2. **Build the duplicate detection set** once at the start: normalize each earlier claim's vendor (lowercase, collapse whitespace), then create a set of `(normalized_vendor, expense_date)` tuples.
3. **Check FIN-001 (meal limit)**: Look up the employee's grade in `rules["meal_limit"]`. If the grade is not found or is empty, fail this check. If the amount is over the limit, fail this check. Record what was compared in the check's `checked` field.
4. **Check FIN-003 (deadline)**: Calculate `(today - expense_date).days`. If it's more than `rules["max_age_days"]`, fail this check. Record what was compared.
5. **Check FIN-008 (duplicate)**: Normalize the claim's vendor, then look up `(normalized_vendor, expense_date)` in the set. If found, fail this check. Record what was compared.
6. **Decide the outcome** based on which checks passed:
   - If FIN-008 failed (duplicate): return `{"decision": "refused", "decided_by": "FIN-008", "checks": [...]}`
   - Else if FIN-003 failed (deadline): return `{"decision": "refused", "decided_by": "FIN-003", "checks": [...]}`
   - Else if FIN-001 failed (over limit or no known limit): return `{"decision": "manager_review", "decided_by": "", "checks": [...]}`
   - Else (all pass): return `{"decision": "approved", "decided_by": "AUTO-001", "checks": [...]}`

## Tests I will run
1. `uv run pytest tests/test_module4.py` — all 11 tests must pass.
2. `uv run pytest` — all tests from earlier modules must still pass.
3. `uv run ask.py --receipt receipts/RC-14.png --as E012` then `uv run ask.py "Yes, file it" --as E012` — must show "Approved automatically (AUTO-001)".
4. `uv run check.py` — no errors.

## What I will not do
- Change any other files (the given files already work).
- Change `tests/test_module4.py` (it's locked).
- Add AUTO-001 logic to `decide_claim()` (that's already in `claim_decision.py`'s wrapper function).
- Add validation for missing arguments or malformed data (the tests assume well-formed inputs).
