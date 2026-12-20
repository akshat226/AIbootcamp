# Requirements Verification Questions

## Question 1: Date comparison for the 30-day deadline
When comparing if an expense is 30 days old or less, should we:
- **A) Count calendar days inclusively (30 days old means today minus expense_date equals exactly 30 days)** — Recommended because the test shows `expense_date="2026-11-09"` passes when today is `2026-12-09`, which is exactly 30 days.
- B) Count business days only (excluding weekends)
- C) Use a less-than comparison (expense must be strictly under 30 days)
- D) Other (please describe)

[Answer]: A

## Question 2: When a claim fails multiple rules
If a claim is both over-limit (FIN-001 fails) and past the deadline (FIN-003 fails), which decided_by should we return?
- **A) Return "manager_review" with decided_by "" (empty), because we only return a rule_id for outright refusal** — Recommended because the docstring says refused claims return a rule_id, but over-limit claims go to manager_review.
- B) Return the first rule that failed (FIN-001)
- C) Return both rule IDs
- D) Other (please describe)

[Answer]: A

## Question 3: Date string parsing
The expense_date arrives as a string "YYYY-MM-DD". Should we:
- **A) Parse it with `date.fromisoformat()` which handles ISO format directly** — Recommended for simplicity and correctness.
- B) Parse it manually with strptime
- C) Assume it's already a date object (contradicts the docstring)
- D) Other (please describe)

[Answer]: A

## Question 4: Vendor normalization for duplicate detection
"Cafe  Aroma" should match "CAFE AROMA". Should we normalize by:
- **A) Convert to lowercase and collapse all runs of whitespace to single spaces** — Recommended because the test shows this exact case.
- B) Remove all spaces completely
- C) Use fuzzy matching (Levenshtein distance)
- D) Other (please describe)

[Answer]: A

## Question 5: Order of checks when multiple rules fail
The test `test_a_duplicate_wins_over_the_deadline` shows that if a claim is both a duplicate (FIN-008) and past deadline (FIN-003), FIN-008 should win. Should we:
- **A) Check rules in reverse order (FIN-008, then FIN-003, then FIN-001) so the most serious issue is returned** — Recommended because duplicates should be caught first.
- B) Check in the order listed in the docstring (FIN-001, FIN-003, FIN-008)
- C) Return all failing rules
- D) Other (please describe)

[Answer]: A

## Assumptions
1. The `rules` dict always contains both "meal_limit" (a dict mapping grade strings to floats) and "max_age_days" (an integer).
2. An empty grade string ("") means we have no limit for that employee, so the claim goes to manager review.
3. All dates in `earlier_claims` are already in "YYYY-MM-DD" string format, matching the claim's expense_date format.
4. The "checked" field in each check should describe what specific values were compared, not just the rule description.
5. We build the duplicate set once at the start, before any checks, for efficiency.
