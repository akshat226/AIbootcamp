# Execution Plan - Module 1: The Gemini Call

## Files to Change

### 1. `gemini_client.py`
**What changes:** Fill the body of the `call_gemini(message_text, system_instruction)` function (currently raises NotImplementedError).

**Why:** This is the one piece of application code needed for Module 1. The function signature, imports, MODEL_NAME, GeminiAPIError class, and @traceable decorator are already given and correct.

**How:**
- Add a decorator `@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=1, max=4))` above the function body (below @traceable) to handle retries
- Inside the function, record the start time
- Create a Gemini client: `genai.Client(api_key=os.getenv("GEMINI_API_KEY"))`
- Call `client.models.generate_content()` with model=MODEL_NAME, contents=message_text, and config=types.GenerateContentConfig(system_instruction=system_instruction)
- Read the response text and usage_metadata
- Calculate duration from start time to now
- Return a dict with "reply", "usage_metadata" (with renamed keys), and "duration"
- Wrap the client and call in a try-except that converts any final exception (after 3 attempts) into GeminiAPIError

## Tests to Write
No new test files needed. The existing `tests/test_module1.py` is locked and complete. It covers:
- Returning the answer text
- Returning real token counts from usage_metadata
- Sending the question and system instruction correctly
- Reporting call duration
- Retrying on failure (1 failure + 1 success = 2 calls)
- Giving up after 3 attempts and raising GeminiAPIError

## Tests to Run
1. `uv run pytest tests/test_module1.py` - all tests pass (live test skipped)
2. `uv run ask.py "What is FinnacleDesk?" --as E012` - prints reply with token usage
3. `uv run check.py` - all checks pass

## What Will Not Be Done
- No changes to handler.py, main.py, ask.py, check.py, ui/, or pyproject.toml
- No changes to the locked test file tests/test_module1.py
- No new features beyond the requirements (logging enhancements, response caching, streaming, etc.)
- No extra error handling beyond what the tests require (the library's errors are good enough)
- No optimization of retry timing (the specified exponential backoff is sufficient)

## Work Estimate
This is one small unit of work: filling one function body in one file, approximately 20-30 lines of code.
