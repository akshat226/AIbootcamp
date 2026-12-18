# Code Generation Plan - Module 1: The Gemini Call

## Steps to Implement call_gemini()

### Step 1: Add the retry decorator
- [x] Add `@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=1, max=4))` above the function body, right after the `@traceable` line
- This decorator will catch any exception and retry up to 3 times total, waiting 1s, 2s, 4s between attempts

### Step 2: Wrap the function body in try-except
- [x] Add a try block to catch all exceptions after retries are exhausted
- [x] In the except block, raise `GeminiAPIError("Gemini API failed after 3 attempts")`
- This converts any final failure into the custom error that handler.py expects

### Step 3: Record start time for duration measurement
- [x] At the start of the try block, capture `start_time = time.time()`
- This will be used to calculate total duration including all retries

### Step 4: Create Gemini client and make the API call
- [x] Create client: `client = genai.Client(api_key=os.getenv("GEMINI_API_KEY"))`
- [x] Build config: `config = types.GenerateContentConfig(system_instruction=system_instruction)`
- [x] Call API: `response = client.models.generate_content(model=MODEL_NAME, contents=message_text, config=config)`
- This follows the exact call structure specified in the requirements

### Step 5: Extract reply text from response
- [x] Get reply text: `reply_text = response.text`
- If Gemini returns no text, this will be an empty string, which is valid per our requirements

### Step 6: Extract token counts from usage_metadata
- [x] Read `response.usage_metadata.prompt_token_count` as `input_tokens`
- [x] Read `response.usage_metadata.candidates_token_count` as `output_tokens`
- [x] Read `response.usage_metadata.total_token_count` as `total_tokens`
- These are the real counts Gemini charges for, never estimated

### Step 7: Calculate total duration
- [x] Calculate `duration = time.time() - start_time`
- This includes the time for all retry attempts and waits

### Step 8: Return the result dictionary
- [x] Return a dict with three keys:
  - `"reply"`: the reply_text
  - `"usage_metadata"`: dict with `"input_tokens"`, `"output_tokens"`, `"total_tokens"`
  - `"duration"`: the duration in seconds
- This structure matches what the @traceable decorator expects and what handler.py uses

## Verification After Implementation
- Run `uv run pytest tests/test_module1.py` - all tests must pass
- Run `uv run ask.py "What is FinnacleDesk?" --as E012` - must print reply and token counts
- Run `uv run check.py` - all checks must pass
