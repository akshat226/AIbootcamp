# Requirements Verification Questions - Module 1

## Questions

### 1. How should call_gemini() handle an empty reply from Gemini?
If Gemini's response has no text (empty string), should the function:

A. Return an empty string in the "reply" field (the response is valid, just empty)  
B. Retry the call, treating it as a failure  
C. Raise GeminiAPIError  
D. Other (please describe)

**Recommended:** A - Return the empty string as-is, since it's a valid response from Gemini's API

**Reason:** The API succeeded; an empty text is different from a failed call.

[Answer]: AA

---

### 2. When all 3 retry attempts fail, what message should GeminiAPIError contain?
The error message text should be:

A. "Gemini API failed after 3 attempts"  
B. The last error's message from the exception that was raised  
C. A combined message showing all failures  
D. Other (please describe)

**Recommended:** A - A simple, consistent message

**Reason:** The handler already turns this into a friendly message for the employee; a short technical message is enough for logs.

[Answer]: AA

---

### 3. Should the duration field include only the successful call, or all retry attempts?
If the first two attempts fail and the third succeeds, the duration should be:

A. Only the time for the third (successful) call  
B. The total time including the waits between retries  
C. Other (please describe)

**Recommended:** B - Total time including retries

**Reason:** The employee waits for the whole operation; that's the real cost in time.

[Answer]: AB

---

### 4. If Gemini returns usage_metadata with zero token counts, should we return them as-is?
This is rare, but if the API returns all zeros:

A. Return the zeros as given (trust the API response)  
B. Raise GeminiAPIError because the response looks invalid  
C. Other (please describe)

**Recommended:** A - Return zeros as given

**Reason:** If the API says zero, we report zero; inventing numbers breaks trust.

[Answer]: AA

---

### 5. Should retry logic catch all exceptions or only specific ones?
When deciding whether to retry:

A. Retry on any exception (network errors, rate limits, server errors, etc.)  
B. Only retry on specific Gemini API errors (e.g., 503, 429)  
C. Other (please describe)

**Recommended:** A - Retry on any exception

**Reason:** The tests use a simple RuntimeError; a real Gemini call can fail in many ways, and retrying is safe.

[Answer]: A A

---

### 6. What should happen if GEMINI_API_KEY is missing or empty in .env?
If the key is not set:

A. Let genai.Client raise its own error (which becomes a GeminiAPIError after retries)  
B. Check the key first and raise GeminiAPIError immediately with a clear message  
C. Other (please describe)

**Recommended:** A - Let the client handle it

**Reason:** The client library knows best what a missing key means; we don't need to duplicate that logic.

[Answer]: AB

---

## Assumptions

1. **The @traceable decorator is already correct.** The given code has `@traceable(run_type="llm", name="gemini_call", metadata={...})` and reads token counts from the dict we return under "usage_metadata". I will not change this line.

2. **The retry decorator goes inside @traceable, not outside.** Putting @retry before @traceable would make LangSmith record each retry attempt separately; putting it after (closer to the function) makes LangSmith see one call with the total duration.

3. **Library versions in pyproject.toml are correct.** I will use the versions as given: `google-genai`, `langsmith`, `tenacity`, `python-dotenv` without pinned versions except pytest==9.2.0.

4. **The test file's FakeClient is the contract.** The tests show that `generate_content()` returns an object with `.text` and `.usage_metadata`, where `usage_metadata` has `.prompt_token_count`, `.candidates_token_count`, and `.total_token_count`. I will read these exact attribute names.

5. **handler.py already handles GeminiAPIError correctly.** I only need to raise it; the handler turns it into a friendly message for the employee.

6. **No logging of API key needed.** The existing logger is configured, but I won't log the key or the full request/response (which might contain it).
