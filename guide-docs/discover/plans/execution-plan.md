# Execution Plan - Module 2

## Files to Change

### 1. build_index.py - `split_into_rules()` function
**What:** Implement the rule splitting logic to parse the handbook into 12 rules.

**Why:** This converts the raw handbook text into structured passages that can be embedded and stored in Chroma.

**How:**
- Use `RULE_ID_PATTERN` regex to find all rule headings with `finditer()`
- For each match, extract rule_id (group 1) and title (group 2)
- Extract text from after the heading to the start of the next heading (or end of text)
- Trim whitespace from text
- Build full_content as `f"{rule_id} {title}\n\n{text}"`
- Return list of dicts with rule_id, title, text, full_content

**Dependencies:** None - this function is standalone.

### 2. handbook_search.py - `search()` function
**What:** Implement semantic search to find the TOP_K closest passages to a question.

**Why:** This finds relevant handbook rules to give Gemini as context for answering.

**How:**
- Call `embed_question(question)` to get the question vector
- Call `open_collection()` to get the Chroma collection
- Use `collection.query()` with the embedding, requesting TOP_K results
- Extract results from the query response (ids, distances, metadatas)
- For each result, build a dict with rule_id, title, text, source from metadata
- Calculate score as `max(0.0, min(1.0, 1 - distance))` to clamp to [0, 1]
- Return list of passage dicts

**Dependencies:** Requires `embed_question()` and `open_collection()` (already given).

### 3. handbook_search.py - `found_rule_ids()` function
**What:** Filter rule IDs from Gemini's reply to only those the search found.

**Why:** This prevents showing made-up rule IDs as sources.

**How:**
- Extract passage_ids: a set of rule IDs from the passages list
- Use `RULE_ID.findall(reply)` to find all rule IDs mentioned in the reply
- Iterate through found IDs, keeping only those in passage_ids
- Use a seen set to track first occurrence only (no duplicates)
- Return list of IDs in order of first appearance

**Dependencies:** Requires the search results (passages list).

## Tests to Write

No new test files needed - all tests are in the locked `tests/test_module2.py`. We will run:
- `uv run pytest tests/test_module2.py` (unit tests with fake data)
- `uv run build_index.py` (build the real index)
- `uv run ask.py "What is my meal limit?" --as E012` (integration test)
- `uv run ask.py "What does rule FIN-099 say?" --as E012` (negative test)
- `uv run check.py` (system validation)

## What We Will Not Do

- Not changing handler.py, main.py, gemini_client.py, or any UI files (already work)
- Not modifying the locked test file tests/test_module2.py
- Not changing the download, embedding, or storage logic in build_index.py
- Not adding new dependencies (chromadb 1.5.9 is pinned)
- Not creating new features beyond the three required functions

## Order of Work

1. **First:** Implement `split_into_rules()` - this is independent and needed for indexing
2. **Second:** Implement `search()` - depends on the index being buildable
3. **Third:** Implement `found_rule_ids()` - uses search results but is simple Python
4. **Then:** Run all tests and verify success criteria
