# Code Generation Plan - Module 2

## Step 1: Implement `split_into_rules()` in build_index.py
- [x] Use `RULE_ID_PATTERN.finditer(text)` to find all rule headings
- [x] For each match, extract rule_id from group(1) and title from group(2)
- [x] Calculate text start position (end of current match) and end position (start of next match or end of text)
- [x] Extract and strip the text content between headings
- [x] Build full_content string as `f"{rule_id} {title}\n\n{text}"`
- [x] Append dict with all four fields to results list
- [x] Return the list of rule dicts

## Step 2: Implement `search()` in handbook_search.py
- [x] Call `embed_question(question)` to get the query embedding
- [x] Call `open_collection()` to get the Chroma collection
- [x] Execute `collection.query(query_embeddings=[embedding], n_results=TOP_K)`
- [x] Extract ids[0], distances[0], and metadatas[0] from query results
- [x] Loop through results using zip to combine parallel lists
- [x] For each result, calculate score as `max(0.0, min(1.0, 1 - distance))`
- [x] Build passage dict with rule_id, title, text, source from metadata, plus score
- [x] Return list of passage dicts (already in best-first order from Chroma)

## Step 3: Implement `found_rule_ids()` in handbook_search.py
- [x] Create set of passage_ids from passages list (p["rule_id"] for each)
- [x] Use `RULE_ID.findall(reply)` to extract all rule IDs mentioned in reply
- [x] Initialize empty result list and seen set
- [x] Loop through found IDs in order
- [x] If ID is in passage_ids and not in seen, add to result and mark as seen
- [x] Return result list

## Step 4: Run unit tests
- [x] Execute `uv run pytest tests/test_module2.py -v`
- [x] Verify all non-live tests pass
- [x] Fix any failures before proceeding

## Step 5: Build the index
- [x] Execute `uv run build_index.py`
- [x] Verify it completes with "Rules indexed: 12"
- [x] Check that chroma_data/ directory is created

## Step 6: Run integration tests
- [x] Execute `uv run ask.py "What is my meal limit?" --as E012`
- [x] Verify response cites FIN-001 in citations
- [x] Execute `uv run ask.py "What does rule FIN-099 say?" --as E012`
- [x] Verify no citation for FIN-099 appears

## Step 7: Run validation checks
- [x] Execute `uv run check.py`
- [x] Verify all checks pass (8/8)
- [x] Fix any failures

## Step 8: Write test report
- [x] Document all test results with actual output
- [x] Quote the pytest summary line
- [x] Quote the "Rules indexed" line
- [x] Include ask.py output showing citations
- [x] Include check.py final results line
