# Execution Plan: Module 5

## Files to change

### 1. `links.py`
Fill in the four empty functions with their implementations:
- `sign()`: compute HMAC-SHA256 and return as hex
- `make_token()`: build the token string with signature
- `check_token()`: validate structure, signature, and expiry
- `record_decision()`: execute the guarded UPDATE and return the row count result

This is the only application file that changes.

## Tests to write

No new test files. The module provides `tests/test_module5.py` (locked), which we must pass. If we want additional tests during development, we can create a separate test file, but the locked tests are sufficient for the requirements.

## Tests to run

1. `uv run pytest tests/test_module5.py` — the locked tests for this module
2. `uv run pytest` — all tests including earlier modules
3. `uv run approvals.py list` — verify a waiting claim shows Approve and Reject links
4. `uv run approvals.py decide "<link>"` — verify the decision is recorded once
5. `uv run check.py` — the project's style and format checks

## What we will not do

- We will not change `approvals.py`, `approval_pages.py`, or `tests/test_module5.py` (they are given and locked)
- We will not add web routes or HTML templates (the pages already exist)
- We will not change the token format or add extra fields (the format is specified)
- We will not add logging or error messages to the four functions (they return structured data; callers handle messaging)
- We will not handle the secret key creation or storage (approvals.py owns that)

## Work breakdown

This module has one unit of work: implement the four functions in `links.py`. The functions are small and tightly related (each builds on the previous one), so they form a single deliverable.
