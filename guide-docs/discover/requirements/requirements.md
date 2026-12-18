# Requirements - Module 1: The Gemini Call

## Goal
Implement `call_gemini(message_text, system_instruction)` in `gemini_client.py` so that FinnacleDesk can send employee questions to Gemini, receive answers, and track the token cost of each conversation. The function must handle temporary API failures by retrying and must report the exact token counts that Gemini charges.

## Functional Requirements

### FR1: Send question to Gemini and return the answer
`call_gemini()` creates a Gemini client with the API key from the GEMINI_API_KEY environment variable, calls `client.models.generate_content()` with the specified model, the employee's message text, and the system instruction, and returns the reply text. An empty reply is valid and returned as-is.

**How tested:** Test suite calls `call_gemini("What is my meal limit?", "Be brief.")` and verifies the returned dict contains `reply` with the text from Gemini's response.

### FR2: Return real token counts from Gemini's response
The function reads three counts from the response's `usage_metadata`: `prompt_token_count` (input), `candidates_token_count` (output), and `total_token_count`. These are returned in a dict under `usage_metadata` with keys `input_tokens`, `output_tokens`, `total_tokens`. Token counts are never estimated or invented; they come directly from Gemini's response.

**How tested:** Test suite verifies that the returned `usage_metadata` matches the counts from Gemini's response object (12, 5, 17 in the fake). The live test confirms real Gemini calls return token counts above zero.

### FR3: Retry failed calls up to 3 times with exponential backoff
If a call to Gemini fails (any exception), the function waits and tries again. It makes at most 3 attempts total, waiting longer between each retry (1 second, then 2 seconds, then 4 seconds maximum, using tenacity's `wait_exponential(multiplier=1, min=1, max=4)`). If all 3 attempts fail, it raises `GeminiAPIError` with the message "Gemini API failed after 3 attempts".

**How tested:** Test suite injects two failures followed by success and verifies the function makes exactly 2 calls (one retry). Another test injects 5 failures and verifies the function makes exactly 3 attempts, then raises `GeminiAPIError`.

### FR4: Report total duration including retries
The function measures the wall-clock time from the start of the first attempt to the end of the successful call (or the final failure), including all retry waits. This duration is returned in seconds as a float in the `duration` field.

**How tested:** Test suite verifies that `duration` is a number >= 0. Manual test with `ask.py` will show the duration in the usage report.

## Guardrails

### G1: API key never leaves .env
The GEMINI_API_KEY is read from the environment (loaded from `.env` by the existing `load_dotenv()` call) and passed to `genai.Client()`. The key is never printed, logged, or written to any file.

**How enforced:** Code reads `os.getenv("GEMINI_API_KEY")` and passes it directly to the client. No print, log, or file write statements mention the key. The finish stage runs a grep check on staged files to confirm no key patterns appear in committed code.

### G2: Tracing integration preserved
The existing `@traceable` decorator above `call_gemini()` must remain unchanged. It tells LangSmith to record each call with the model name, token counts, and cost. The decorator reads token counts from the `usage_metadata` dict that the function returns.

**How enforced:** The `@traceable` line is given code and not modified. The function returns a dict with `usage_metadata` in the exact structure the decorator expects.

### G3: Library versions locked
The versions specified in `pyproject.toml` are used as-is: `google-genai`, `langsmith`, `tenacity`, `python-dotenv` without version pins (except pytest==9.2.0). No dependencies are added or changed.

**How enforced:** Code review confirms no changes to `pyproject.toml` dependencies. The given imports work with the specified libraries.

## Summary
This 300-word requirements document defines one function (`call_gemini`) that sends a question to Gemini, retries on failure, and returns the answer with accurate token counts and timing. The function integrates with existing handler and tracing code without modifying given files or exposing the API key.
