# Code Generation Plan: Module 4

## Steps

- [x] **Step 1:** Parse the expense_date from ISO string to `datetime.date` using `date.fromisoformat()`.

- [x] **Step 2:** Build the duplicate detection set from `earlier_claims`:
  - Define a helper function `normalize_vendor(vendor)` that converts to lowercase and collapses whitespace to single spaces using `" ".join(vendor.split())`.
  - Create a set of `(normalize_vendor(claim["vendor"]), claim["expense_date"])` tuples for all earlier claims.

- [x] **Step 3:** Check FIN-001 (meal limit):
  - Look up `claim["grade"]` in `rules["meal_limit"]` to get the limit (handle missing grade).
  - Compare `claim["amount"]` to the limit.
  - Create the check dict with `rule_id="FIN-001"`, `name="Meal limit for grade"`, `checked` describing the amount vs limit for the specific grade, and `passed` boolean.

- [x] **Step 4:** Check FIN-003 (deadline):
  - Calculate age in days: `(today - expense_date).days`.
  - Compare to `rules["max_age_days"]`.
  - Create the check dict with `rule_id="FIN-003"`, `name="Within 30 days"`, `checked` describing the age vs max_age_days, and `passed` boolean.

- [x] **Step 5:** Check FIN-008 (duplicate):
  - Normalize the claim's vendor.
  - Look up `(normalized_vendor, claim["expense_date"])` in the duplicate set.
  - Create the check dict with `rule_id="FIN-008"`, `name="Not a duplicate"`, `checked` describing whether a match was found, and `passed` boolean.

- [x] **Step 6:** Determine the decision based on which checks passed:
  - If FIN-008 failed: return `{"decision": "refused", "decided_by": "FIN-008", "checks": [check1, check2, check3]}`
  - Else if FIN-003 failed: return `{"decision": "refused", "decided_by": "FIN-003", "checks": [check1, check2, check3]}`
  - Else if FIN-001 failed: return `{"decision": "manager_review", "decided_by": "", "checks": [check1, check2, check3]}`
  - Else all passed: return `{"decision": "approved", "decided_by": "AUTO-001", "checks": [check1, check2, check3]}`

- [x] **Step 7:** Run `uv run pytest tests/test_module4.py` and verify all 11 tests pass.

- [x] **Step 8:** Run `uv run pytest` and verify all tests (including earlier modules) pass.

- [x] **Step 9:** Run the integration test: `uv run ask.py --receipt receipts/RC-14.png --as E012`, then `uv run ask.py "Yes, file it" --as E012`, verify "Approved automatically (AUTO-001)" appears.

- [x] **Step 10:** Run `uv run check.py` and verify no errors.
