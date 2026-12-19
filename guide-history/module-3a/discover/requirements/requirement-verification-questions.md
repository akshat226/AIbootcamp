# Requirement Verification Questions: Module 3a

## Question 1: Date sorting for "newest first"
When sorting claims newest first, should we sort by `expense_date` (when the expense happened) or `submitted_on` (when the claim was filed)?

A. Sort by `expense_date` (when the money was spent)
B. Sort by `submitted_on` (when the claim was filed)
C. Sort by `expense_date`, and use `submitted_on` as a tiebreaker if two claims have the same expense_date
D. Other (please describe)

**Recommended:** A - The tests check EXP-0031 before EXP-0027 for E012. EXP-0031 has expense_date 2026-12-02, EXP-0027 has 2026-11-20. This confirms expense_date ordering.

[Answer]: A

---

## Question 2: Error message when asker is missing
When a tool call comes with no asker_id in the metadata, what should the error message say?

A. "No asker_id in request metadata"
B. "Authentication required"
C. "Missing employee identification"
D. Other (please describe)

**Recommended:** A - Direct and technical, matches the test's check for "asker" in the error message.

[Answer]: A

---

## Question 3: Return format for unknown employees
When an employee ID exists but has no claims (like E999 in the tests), or when an employee ID doesn't exist in employees.csv, should the tool return an empty list or raise an error?

A. Return an empty list []
B. Raise an error "Employee not found"
C. Return an empty list, but log a warning
D. Other (please describe)

**Recommended:** A - The test `test_an_unknown_employee_gets_no_claims` expects an empty list for E999.

[Answer]: A

---

## Question 4: Amount field format
The CSV has amounts like 650, 900, 1840. Should these be returned as integers, floats, or strings?

A. Integer (650)
B. Float (650.0)
C. String ("650")
D. Other (please describe)

**Recommended:** A - Keeps the data as it appears in the CSV, and the description will state "amounts in rupees" (whole numbers).

[Answer]: A

---

## Question 5: Status field values
The CSV shows status values like "approved" and "pending". Should we validate these or return them as-is from the CSV?

A. Return as-is from the CSV
B. Validate against a list of allowed statuses (approved, pending, rejected)
C. Capitalize them (Approved, Pending)
D. Other (please describe)

**Recommended:** A - The tool reads existing data; validation belongs in the system that writes the CSV.

[Answer]: A

---

## Question 6: Logging level for successful calls
When the tool successfully returns claims, should we log this event?

A. Yes, log at INFO level with the asker_id and claim count (like search_handbook does)
B. Yes, log at DEBUG level
C. No, only log errors
D. Other (please describe)

**Recommended:** A - Matches the existing pattern in `search_handbook`, useful for auditing who accessed what data.

[Answer]: A

---

## Assumptions

1. **CSV file location:** The expense_claims.csv file will be in `data/expense_claims.csv` relative to the project root.

2. **CSV format is stable:** The CSV has headers and uses standard comma separation. We'll use Python's csv.DictReader.

3. **All CSV dates are valid:** The CSV contains valid YYYY-MM-DD dates in expense_date and submitted_on fields. We won't add date validation.

4. **Field names match exactly:** The tool will return field names exactly as they appear in the CSV (lowercase with underscores).

5. **No concurrent access issues:** Since this is a learning project running on a laptop, we won't add file locking for the CSV read.

6. **Empty decided_by is normal:** The decided_by field can be empty for pending claims, and we'll return it as an empty string.
