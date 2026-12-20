# Requirements: Module 5

## Goal
Implement four functions in `links.py` that create cryptographically signed approval links for the manager, validate those links, and record decisions with "first click wins" logic. The manager can approve or reject claims that failed automatic checks, using links that cannot be forged and that work only once.

## Functional Requirements

### FR1: Create a cryptographic signature
The `sign()` function takes a payload string and a secret key, and returns the HMAC-SHA256 signature as 64 lowercase hexadecimal characters.

**How it will be tested:** Call `sign("EXP-0035.approve.1800172800", KEY)` and verify it returns the expected 64-character hex string. Verify that changing the payload or key produces a different signature.

### FR2: Create a signed token
The `make_token()` function takes a claim_id, decision, expiry timestamp, and key, and returns a token in the format `claim_id.decision.expiry.signature`, where the signature covers the first three parts joined by dots.

**How it will be tested:** Call `make_token("EXP-0035", "approve", LATER, KEY)` and verify the token starts with "EXP-0035.approve." and has exactly three dots. Verify that `check_token()` accepts it.

### FR3: Validate a token's structure and signature
The `check_token()` function validates that a token has the correct form (claim_id matches EXP-\d+, decision is "approve" or "reject", expiry is 1-12 digits, signature is 64 hex characters), that the signature is correct, and that the current time is before the expiry. It returns `(outcome, claim_id, decision)` where outcome is "ok", "invalid", or "expired".

**How it will be tested:** Create a valid token and verify it returns `("ok", claim_id, decision)`. Change one character in any part and verify it returns `("invalid", "", "")`. Create a token with expiry in the past and verify it returns `("expired", claim_id, decision)`.

### FR4: Record the first decision only
The `record_decision()` function updates a claim's status to the new_status and sets decided_by to 'manager', but only if the claim's current status is 'manager_review'. It returns True if the update changed a row (first click) or False if nothing changed (second click or claim not waiting). It uses one UPDATE with a WHERE clause checking both claim_id and status.

**How it will be tested:** Insert a claim with status 'manager_review', call `record_decision()` and verify it returns True and the status changed. Call it again and verify it returns False and the status didn't change. Try it on a claim with a different status and verify it returns False.

## Guardrails

### G1: Signatures cannot be forged
An attacker who doesn't have the secret key cannot create a valid signature. Changing any character in the payload produces a completely different signature (the avalanche property of cryptographic hashes). We enforce this by using HMAC-SHA256, a standard cryptographic algorithm that is considered secure for message authentication.

**Code enforcement:** The `sign()` function uses Python's `hmac` module with SHA256. The `check_token()` function recomputes the signature and compares it with `hmac.compare_digest()`, which prevents timing attacks (the comparison time doesn't reveal how many characters matched).

### G2: A changed token is always rejected
If an attacker alters any part of a token—the claim ID, the decision, the expiry, or even one character of the signature—the signature check fails. We enforce this by including all three parts (claim_id, decision, expiry) in the signed payload.

**Code enforcement:** The `check_token()` function reconstructs the payload from the first three parts of the token, computes what the signature should be, and compares it to the provided signature using `hmac.compare_digest()`. Any mismatch returns "invalid".

### G3: Only the first click counts
If the manager clicks Approve twice, or Approve and then Reject, or two tabs race to submit at the same moment, only the first decision is recorded. The database guarantees this atomically: one UPDATE statement that checks the status is still 'manager_review' before changing it.

**Code enforcement:** The `record_decision()` function runs one UPDATE with `WHERE claim_id = ? AND status = 'manager_review'`. The row count tells us whether a row changed: 1 means this click was first, 0 means someone already decided. No separate read-then-write, so there's no race condition.

### G4: Expired links cannot be used
A link with an expiry in the past is refused, even if its signature is correct. We check `now >= expiry` and return "expired" before attempting to record anything.

**Code enforcement:** The `check_token()` function compares the now parameter (seconds since epoch) to the expiry extracted from the token. If `now >= expiry`, it returns `("expired", claim_id, decision)` and the caller never calls `record_decision()`.

### G5: The secret key never leaves the system
The key in `data/approval.key` is never printed, logged, or committed to version control. It stays inside `approvals.py` and is passed to the functions in `links.py` as a parameter.

**Code enforcement:** The key is loaded by `approvals._load_key()` and passed as a bytes parameter to `sign()`, `make_token()`, and `check_token()`. Those functions use it only for the HMAC computation and never print or return it. The file `data/approval.key` is already in `.gitignore`.

## Summary
This module makes manager approval safe and reliable. A link is a signed token that proves the desk created it; the signature prevents forgery. The "first click wins" logic prevents double-decisions. Together, these ensure that only legitimate approval actions are recorded, and they're recorded exactly once.
