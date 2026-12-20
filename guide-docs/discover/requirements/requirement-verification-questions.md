# Requirements Verification Questions: Module 5

## Questions

### 1. Token expiry boundary: at the expiry timestamp
When a token's expiry is exactly the same as the current timestamp (now == expiry), should the token be considered expired or still valid?

**Options:**
- A. Expired (treat the boundary as past the deadline)
- B. Valid (the deadline hasn't been crossed yet)
- C. Other (please describe)

**Recommended:** A. Expired

**Why:** The tests show `check_token(make_token("EXP-0035", "reject", NOW, KEY), KEY, NOW)[0] == "expired"`, meaning when now equals expiry, it's expired. This is a common "greater than or equal" boundary: once the clock reaches the expiry, the link is no longer valid.

[Answer]: A

---

### 2. Invalid token return values: claim_id and decision fields
When a token is invalid (wrong form, bad signature, etc.), `check_token()` returns `("invalid", "", "")`. Should we always return empty strings for claim_id and decision, even if we could parse those parts before detecting the invalidity?

**Options:**
- A. Always return empty strings for invalid tokens (consistent, reveals nothing)
- B. Return parsed values if available (helps debugging)
- C. Other (please describe)

**Recommended:** A. Always return empty strings

**Why:** The docstring says "For 'invalid', return '' for claim_id and decision." Revealing nothing about an invalid token is the safest approach and prevents potential information leakage to an attacker trying different forgeries.

[Answer]: A

---

### 3. Database row count interpretation
When `record_decision()` runs its UPDATE with the WHERE clause checking `status = 'manager_review'`, if the row count is 1, it means the update succeeded (first click). If the row count is 0, it means either the claim doesn't exist, or its status is not 'manager_review' anymore. Should we distinguish between these cases?

**Options:**
- A. No, return False for row count 0 (second click or missing claim both mean "not first")
- B. Yes, check if the claim exists and return different values
- C. Other (please describe)

**Recommended:** A. No distinction needed

**Why:** The function signature returns bool, and the docstring says "Return True if this click was first." A missing claim or already-decided claim both mean "this click was not first," so False is the correct answer for both. The caller (approvals.py) handles the messaging.

[Answer]: A

---

### 4. Token validation: claim_id format
The docstring says "claim IDs look like EXP-0035". Should we enforce this format strictly (EXP- followed by digits) or accept any claim_id string?

**Options:**
- A. Enforce EXP-\d+ format strictly
- B. Accept any non-empty string as a claim_id
- C. Other (please describe)

**Recommended:** A. Enforce strict format

**Why:** The docstring explicitly says "claim IDs look like EXP-0035" as part of "wrong form" checks, and the token pattern in approvals.py uses `(EXP-\d+)`. This is a security layer: only valid claim IDs should pass validation.

[Answer]: A

---

### 5. Token validation: decision values
The docstring says "the decision is approve or reject". Should we accept exactly these two strings, or should we also accept variations like "approved", "rejected", or other values?

**Options:**
- A. Accept only "approve" and "reject" exactly
- B. Accept variations and normalize them
- C. Other (please describe)

**Recommended:** A. Only "approve" and "reject"

**Why:** The docstring is explicit: "the decision is approve or reject." The code in approvals.py uses these exact strings (`DECISIONS = {"approve": "approved", "reject": "rejected"}`), and the tests use "approve" and "reject". Accepting anything else would violate the contract.

[Answer]: A

---

## Assumptions

1. **HMAC encoding:** The payload for HMAC signing is encoded as UTF-8 bytes before signing.

2. **Hexadecimal case:** The signature is returned in lowercase hexadecimal (the docstring says "64 lower-case hexadecimal characters").

3. **Token structure:** The token has exactly four parts separated by dots: `claim_id.decision.expiry.signature`. Any other structure (fewer or more parts) is invalid.

4. **Expiry digits:** The expiry is a string of digits representing seconds since Unix epoch (1970), with 1 to 12 digits as shown in the TOKEN_PATTERN regex in approvals.py.

5. **Signature length:** The signature is exactly 64 hexadecimal characters. HMAC-SHA256 always produces 32 bytes, which is 64 hex characters.

6. **Database field updates:** The `record_decision()` function updates exactly two fields: `status` to the new_status parameter, and `decided_by` to the literal string 'manager'.

7. **Thread safety:** The guarded UPDATE with row count check is sufficient for "first click wins" because SQLite handles concurrent writes by serializing them (one transaction at a time).
