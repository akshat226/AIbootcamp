# Requirements: Module 4 — Deciding a claim in code

## Goal
Implement `decide_claim()` in `claim_rules.py` to enforce three business rules (FIN-001, FIN-003, FIN-008) in plain Python. The function decides whether a claim is approved, refused, or needs manager review, based only on the data passed as arguments. No AI, no files, no database, no clock—everything arrives as arguments, which makes it testable and impossible for an attacker to fool through prompt injection.

## Functional Requirements

### FR1: FIN-001 Meal limit by grade
The claim's amount must be at or under the meal limit for the employee's grade. Grades 1, 2, and 3 have limits of ₹1500, ₹2000, and ₹2500 respectively (from the rule card). A claim exactly at the limit passes; one rupee over goes to manager review. If the employee's grade is empty or not in the rule card, the claim goes to manager review (we don't approve when we don't know the limit).

**Test:** `test_exactly_at_the_meal_limit_passes`, `test_one_rupee_over_the_meal_limit_goes_to_the_manager_not_approval`, `test_no_known_limit_for_the_grade_goes_to_the_manager`.

### FR2: FIN-003 Deadline (30 days)
The expense must be at most 30 calendar days old (today minus expense_date ≤ 30). An expense exactly 30 days old passes; 31 days old is refused with decided_by "FIN-003". Dates are compared as `datetime.date` objects, never as text, by parsing the ISO format string "YYYY-MM-DD" with `date.fromisoformat()`.

**Test:** `test_thirty_days_old_passes`, `test_thirty_one_days_old_is_refused_by_fin_003`.

### FR3: FIN-008 Duplicate detection
A claim is a duplicate if an earlier claim from the same employee has the same vendor and the same expense date. Vendor matching ignores capitals and extra whitespace: "Cafe  Aroma" matches "CAFE AROMA". Build a set of (normalized_vendor, date) pairs once from `earlier_claims` at the start of the function, so each duplicate check is a single set lookup. A duplicate is refused with decided_by "FIN-008".

**Test:** `test_a_duplicate_is_refused_by_fin_008`, `test_same_vendor_on_another_day_is_not_a_duplicate`.

### FR4: Decision priority when multiple rules fail
Check the rules in reverse order: FIN-008 (duplicates), then FIN-003 (deadline), then FIN-001 (meal limit). If a claim is both a duplicate and past deadline, return "refused" with decided_by "FIN-008" (duplicates win). If a claim fails only FIN-001 (over the limit or no known limit), return "manager_review" with decided_by "" (empty string), because we only return a rule_id for outright refusal, not for cases that need human judgment.

**Test:** `test_a_duplicate_wins_over_the_deadline`.

### FR5: Return structure
Return a dict with three keys:
- `"decision"`: "approved" (all three rules pass), "refused" (duplicate or past deadline), or "manager_review" (over limit, no known limit, or any other unclear case).
- `"decided_by"`: "AUTO-001" when approved, "FIN-008" or "FIN-003" when refused, or "" (empty) for manager review.
- `"checks"`: a list of three dicts, one per rule, each with `rule_id`, `name`, `checked` (what specific values were compared), and `passed` (boolean).

**Test:** `test_a_claim_that_passes_all_three_rules_is_approved`, `test_each_check_says_what_was_compared`.

## Guardrails

### G1: Pure function (no side effects)
`decide_claim()` must not call an AI, read files, touch the database, or check the system clock. Everything it needs arrives as arguments. This makes the function easy to test with mock data, and impossible for an attacker to manipulate through prompt injection in a receipt photo (the AI only reads; code decides).

**Enforcement:** The function signature accepts only `claim`, `rules`, `earlier_claims`, and `today`. No imports of `genai`, file I/O modules, database clients, or `datetime.datetime.now()`.

**Test:** All tests in `test_module4.py` pass with no keys, no files, and no database.

### G2: Anything unclear goes to manager review, never to approval
A claim is approved only if the employee's grade has a known meal limit, the amount is at or under that limit, the expense is within 30 days, and it is not a duplicate. Any other case (over limit, unknown grade, etc.) goes to "manager_review" with decided_by "". We never approve when we're not certain the claim is fine.

**Enforcement:** The only path to `"approved"` is when all three checks pass. Any failing check routes to either "refused" (for FIN-003 or FIN-008) or "manager_review" (for FIN-001 or unknown cases).

**Test:** `test_no_known_limit_for_the_grade_goes_to_the_manager`, `test_one_rupee_over_the_meal_limit_goes_to_the_manager_not_approval`.

## Testing
- **Unit tests:** `uv run pytest tests/test_module4.py` must pass all tests (11 tests covering each rule, edge cases, and decision priority).
- **Integration test:** Filing receipt RC-14 as employee E012 through `ask.py` returns "Approved automatically (AUTO-001)".
- **Regression:** `uv run pytest` passes all earlier modules' tests.
- **Code quality:** `uv run check.py` passes every line (no style or type errors).
