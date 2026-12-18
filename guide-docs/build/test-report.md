# Test Report - Module 2

## Unit Tests (pytest)

**Command:** `uv run pytest tests/test_module2.py -v`

**Result:** All tests passed ✓

```
============================ 6 passed, 1 skipped in 2.84s ============================
```

**Details:**
- 6 tests passed (all unit tests with fake data)
- 1 test skipped (live test marked with @pytest.mark.live)
- Tests verified:
  - Handbook splits into 12 rules
  - Each rule has correct structure (rule_id, title, text, full_content)
  - FIN-001 text contains "2,500" but not "FIN-003" (proves text boundaries work)
  - Search returns passages in score order
  - Scores are in [0, 1] range
  - Citation filtering excludes made-up rule IDs

## Index Build

**Command:** `uv run build_index.py`

**Result:** Index built successfully ✓

```
  - Rules indexed: 12
```

**Details:**
- Downloaded handbook from Google Docs (3,916 characters)
- Generated 12 embeddings using Gemini
- Stored 12 passages in ChromaDB collection 'finance_handbook'
- Index saved to: chroma_data/

## Integration Test 1: Real Question

**Command:** `uv run ask.py "What is my meal limit?" --as E012`

**Result:** Correctly cites FIN-001 ✓

**Citations returned:**
```json
"citations": [
  {
    "id": "FIN-001",
    "title": "Meals",
    "text": "A meal for FinWorks staff only...",
    "source": "FinWorks Finance Policy",
    "score": 0.71
  }
]
```

**Confidence:** verified (score: 0.71)

**Details:**
- Search found 5 passages, best match 0.71
- Reply mentioned FIN-001 and HR-017
- Only FIN-001 appeared in citations (search found it)
- HR-017 not in citations (search didn't find it - correct behavior)

## Integration Test 2: Made-up Rule

**Command:** `uv run ask.py "What does rule FIN-099 say?" --as E012`

**Result:** No citation for FIN-099 ✓

**Reply:** "The handbook passages provided do not cover rule FIN-099. Please ask the Finance team."

**Citations:** None (citations field not present)

**Confidence:** unsure (score: 0.75, note: "The answer cites no handbook rule.")

**Details:**
- Search ran and found 5 passages (best match 0.75)
- Reply correctly stated FIN-099 is not covered
- No citations shown because reply didn't cite any real rule IDs

## System Validation

**Command:** `uv run check.py`

**Result:** All checks passed ✓

```
Results: 8/8 checks passed

✓ All checks passed! FinnacleDesk is ready to use.
```

**Checks passed:**
1. All .env settings have values
2. GET / returns the chat page
3. GET /api/employees returns staff list
4. POST /api/chat returns reply, steps, usage
5. Gemini answers test question
6. LangSmith tracing is configured
7. handle() returns a reply
8. Handbook index exists

## Summary

All success criteria met:
- ✓ Unit tests pass with fake data (no API key needed)
- ✓ Index builds with 12 rules
- ✓ Real questions cite correct rule IDs (FIN-001)
- ✓ Made-up rule IDs are never shown as sources (FIN-099)
- ✓ All system checks pass

The RAG implementation correctly:
1. Splits the handbook into 12 structured rules
2. Searches by semantic similarity using embeddings
3. Filters citations to only real rule IDs found by search
