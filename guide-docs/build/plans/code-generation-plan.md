# Code Generation Plan: Module 5

## Implementation steps

### Step 1: Implement `sign()`
- [x] Import `hmac` and `hashlib` at the top of `links.py`
- [x] Encode the payload as UTF-8 bytes
- [x] Compute HMAC-SHA256 using `hmac.new(key, payload_bytes, hashlib.sha256)`
- [x] Return the digest as lowercase hexadecimal using `.hexdigest()`
- [x] Verify: test that `sign("EXP-0035.approve.1800172800", KEY)` returns the expected 64-character hex string

### Step 2: Implement `make_token()`
- [x] Join claim_id, decision, and expires_at with dots to form the payload
- [x] Call `sign(payload, key)` to get the signature
- [x] Return the payload with the signature appended: `f"{payload}.{signature}"`
- [x] Verify: test that the token has exactly three dots and starts with the claim_id

### Step 3: Implement `check_token()`
- [x] Import `re` at the top of `links.py` for the claim_id pattern check
- [x] Split the token by dots and check it has exactly 4 parts
- [x] Extract claim_id, decision, expiry_str, and provided_signature from the parts
- [x] Validate the form: claim_id matches `EXP-\d+`, decision is "approve" or "reject", expiry_str is 1-12 digits, signature is 64 hex characters
- [x] If form validation fails, return `("invalid", "", "")`
- [x] Reconstruct the payload from the first three parts
- [x] Compute the expected signature using `sign(payload, key)`
- [x] Compare signatures using `hmac.compare_digest(expected, provided_signature)`
- [x] If signatures don't match, return `("invalid", "", "")`
- [x] Convert expiry_str to int and check if `now >= expiry`
- [x] If expired, return `("expired", claim_id, decision)`
- [x] Otherwise return `("ok", claim_id, decision)`
- [x] Verify: test with a good token (returns "ok"), a changed token (returns "invalid"), and an expired token (returns "expired")

### Step 4: Implement `record_decision()`
- [x] Execute an UPDATE statement with WHERE clause: `UPDATE claims SET status = ?, decided_by = 'manager' WHERE claim_id = ? AND status = 'manager_review'`
- [x] Get the row count from the cursor: `cursor.rowcount`
- [x] Return `True` if rowcount is 1 (first click), `False` if 0 (second click or not waiting)
- [x] Do not call `conn.commit()` (the caller owns the transaction)
- [x] Verify: test that the first call returns True and updates the row, second call returns False and changes nothing

### Step 5: Run all tests
- [x] Run `uv run pytest tests/test_module5.py` and verify all tests pass
- [x] Run `uv run pytest` and verify all earlier module tests still pass
- [x] Run `uv run check.py` and verify all style checks pass

### Step 6: Test with the terminal commands
- [x] Run `uv run approvals.py list` to see a waiting claim with links (file RC-10 as E013 first if needed)
- [x] Copy an Approve link from the output
- [x] Run `uv run approvals.py decide "<approve_link>"` and verify it prints "Decision recorded: approved"
- [x] Run the same command again and verify it prints "Decision already recorded"

## Key constraints

- **Use `hmac.compare_digest` for signature comparison** (never `==`) to prevent timing attacks
- **One guarded UPDATE** for record_decision: no separate read, the WHERE clause includes `status = 'manager_review'`
- **No commit in record_decision**: approvals.py manages the transaction
- **Return empty strings** for claim_id and decision when outcome is "invalid"
- **Expiry boundary**: `now >= expiry` means expired (the boundary case is expired)
