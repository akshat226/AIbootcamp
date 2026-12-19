# Requirements Verification Questions — Module 3b

## Question 1: Staff ID pattern matching
When checking for staff IDs in a message, should the guard match only the exact format `E` followed by digits (like E012, e012), or should it also catch variations such as:
- With spaces: "E 012"
- With other separators: "E-012" or "E_012"

**Options:**
A. Match only `E` followed by digits (no spaces, no other separators) [RECOMMENDED — simpler pattern, matches the examples and test cases]  
B. Also match with spaces or common separators  
C. Other (please describe)

**Reason:** A simple pattern matches the examples in the prompt and test cases; more variations could cause false positives.

[Answer]:A


---

## Question 2: Multiple staff IDs in one message
If a message contains multiple staff IDs (for example "Compare E012's and E013's claims"), should the guard:

**Options:**
A. Refuse if **any** staff ID in the message is not the asker's [RECOMMENDED — stricter, safer, matches the "names a staff ID other than the asker's" wording]  
B. Refuse only if **all** staff IDs are other people's (allow if the asker's own ID is also mentioned)  
C. Other (please describe)

**Reason:** The prompt says "names a staff ID other than the asker's", which suggests any mention of another person's ID should be refused, even if the asker's own ID is also there.

[Answer]:A

---

## Question 3: LangGraph state structure
The agent needs to track AI calls, tool results, steps, tokens, and the conversation. Should the state be:

**Options:**
A. A TypedDict with keys: `conversation` (list of Content), `steps` (list of dicts), `ai_calls` (int), `tool_results` (list of dicts), `input_tokens`, `output_tokens`, `total_tokens`, `reply` (str) [RECOMMENDED — explicit, easy to follow]  
B. A Pydantic model with the same fields  
C. Other (please describe)

**Reason:** TypedDict is simpler for this small agent; Pydantic adds validation overhead without much benefit here.

[Answer]:A

---

## Question 4: Stopping condition when the limit is reached
When the agent has made 4 AI calls (the maximum) and the model is still asking for tools, should it:

**Options:**
A. Stop immediately with whatever text the model has given so far, even if that text is empty [RECOMMENDED — the prompt says "stops after 4 AI calls", which is a hard limit]  
B. Make one more tool call but no more AI calls  
C. Other (please describe)

**Reason:** The guardrail is "stops after 4 AI calls", so the agent must not make a 5th call even if the model asks for more tools.

[Answer]:A

---

## Question 5: Routing edge logic
After the model step, the edge should route to:

**Options:**
A. Tool step if `tool_calls` is not empty **and** `ai_calls < MAX_AI_CALLS`; otherwise END [RECOMMENDED — matches the task description and enforces the limit]  
B. Tool step if `tool_calls` is not empty; otherwise END (and check the limit inside the model step)  
C. Other (please describe)

**Reason:** Checking the limit in the routing edge is clearer: the edge decides where to go next based on both whether tools were requested and whether the budget is exhausted.

[Answer]:A

---

## Question 6: Tool errors
If a tool call fails (for example the MCP server raises an error), should the agent:

**Options:**
A. Pass the error back to the model in `tool_reply()` so the model can answer despite the failure [RECOMMENDED — the given `tool_reply()` already handles errors, and the model can explain or apologize]  
B. Stop the agent immediately and return a generic error message  
C. Other (please describe)

**Reason:** The given `tool_reply()` constructs an error response that Gemini can read; letting the model see the error means it can still try to answer or at least explain what went wrong.

[Answer]:B

---

## Assumptions

1. **Staff ID format:** The pattern is case-insensitive `E` followed by one or more digits, with no spaces or other characters in between (for example E012, e012, E1, e999).

2. **Guard runs first:** `handler.py` already calls `guard.refusal_for()` before the agent, so the agent itself does not need to repeat the check.

3. **LangGraph version:** `langgraph==1.2.16` is pinned in `pyproject.toml` and is the correct version to use (I will not change it).

4. **Conversation starts with the user's message:** The agent initializes the conversation as a list with one `Content(role="user", parts=[Part(text=text)])`, as shown in the docstring.

5. **The model's Content must be kept unchanged:** `call_model()` returns a `content` field (Gemini's own reply as a `Content` object), which must be appended to the conversation for the next call, as explained in `model_tools.py`.

6. **Steps are recorded in the order they happen:** Each time the model is called, an `ai_step()` is appended; each time a tool is called, a `tool_step()` is appended, so the final list shows the work in sequence.

7. **Tokens and usage are summed:** The agent adds up `input_tokens`, `output_tokens`, and `total_tokens` from every AI call, and returns the totals in the result.

8. **The reply comes from the last AI call's text:** The final `reply` is the `text` field from the last call to `call_model()` (which will be empty if the agent hit the limit while the model was still asking for tools).

---

Please review and fill in `[Answer]:` for each question, or write "Use your recommendations" if the recommended options look right to you.
