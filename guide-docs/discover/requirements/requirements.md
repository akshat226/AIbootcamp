# Module 2 Requirements: RAG over the Finance Handbook

## Goal
Enable FinnacleDesk to answer Finance questions using the company handbook instead of Gemini's general knowledge. The desk searches the handbook for relevant rules, gives them to Gemini as context, and shows only real rule IDs as sources—never made-up ones.

## Functional Requirements

### FR1: Split handbook into rule passages
The handbook must be parsed into 12 individual rules, each containing:
- `rule_id`: The rule identifier (e.g., "FIN-001")
- `title`: The rule's title (e.g., "Meals")
- `text`: The rule's content from after its heading to before the next heading, whitespace trimmed
- `full_content`: The embedded text in format `"{rule_id} {title}\n\n{text}"`

**Testing:** Test that `split_into_rules()` returns exactly 12 rules with distinct IDs, and that FIN-001's text contains "2,500" but not "FIN-003" (proving it stops at the next heading).

### FR2: Search by semantic similarity
Given a question, return the TOP_K (5) most relevant handbook passages, ranked best-first by cosine similarity:
- Each passage includes: rule_id, title, text, source, and score
- Score is calculated as `max(0, min(1, 1 - cosine_distance))` to ensure [0, 1] range
- Uses Gemini embeddings with task type RETRIEVAL_QUERY for questions

**Testing:** Test that the closest matching rule comes first, scores are descending, all scores are in [0, 1], and the returned passage has all required fields.

### FR3: Filter citations to real rule IDs only
Extract rule IDs that Gemini mentions in its reply, keeping only those that the search actually found:
- Rule IDs are extracted using the pattern `\b[A-Z]+-\d{3}\b` (case-sensitive)
- Only IDs present in the search passages are kept
- Order matches the reply's first mention of each ID (no duplicates)
- Made-up IDs like "FIN-099" are excluded

**Testing:** Test that when a reply mentions "FIN-099 and FIN-001", only FIN-001 appears in citations (if search found FIN-001). Verify the desk's response has FIN-001 in citations but not FIN-099.

## Guardrails

### G1: No data fabrication
The system must never show a rule ID as a source unless the search found that exact rule. This prevents Finance teams from being misled by hallucinated references.

**Enforcement:** `found_rule_ids()` filters the reply's IDs against the passages list. Handler.py builds citations only from filtered IDs.

### G2: No modification of given code
The download, embedding, and storage logic must remain unchanged. Handler.py and the test file are locked.

**Enforcement:** Code review before commit. Only `split_into_rules()`, `search()`, and `found_rule_ids()` are modified.

### G3: No secrets in code or logs
API keys must stay in `.env` and never appear in output, commits, or printed text.

**Enforcement:** Key check command run before commit: `git diff --cached --name-only | xargs grep -lsE "AIza[0-9A-Za-z_-]{30}|lsv2_[a-z]{2}_"`

## Testing Strategy

1. **Unit tests** (tests/test_module2.py): Use fake embedder and throwaway Chroma collection—no API key needed
   - Test rule splitting produces 12 rules with correct structure
   - Test search returns passages in score order with all fields
   - Test citation filtering excludes made-up IDs

2. **Integration tests** (ask.py CLI):
   - Verify "What is my meal limit?" cites FIN-001
   - Verify "What does rule FIN-099 say?" shows no citation for FIN-099

3. **System validation** (check.py):
   - Verify all endpoints work
   - Verify handbook index exists
   - Verify Gemini and LangSmith are configured

4. **Build verification** (build_index.py):
   - Verify index build completes with "Rules indexed: 12"
