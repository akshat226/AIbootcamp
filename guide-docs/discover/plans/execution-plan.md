# Execution Plan: Module 3b

## Files to Change

### 1. `guard.py`
**What:** Fill in the `refusal_for(text, asker_id)` function.

**How:** Use a regular expression to find all staff IDs in the text (pattern: case-insensitive `E` followed by one or more digits). Check if any ID found is different from `asker_id`. If yes, return `{"title": "...", "reason": "..."}` explaining that employees can only view their own claims. If no IDs are found, or only the asker's own ID, return `None`.

**Why this file:** The guard is a separate concern from the agent, and `handler.py` already calls it before the agent runs.

### 2. `agent.py`
**What:** Fill in the `answer(session, text, asker_id)` function with a LangGraph `StateGraph`.

**How:**
- Define a state TypedDict with keys: `conversation` (list of `Content`), `steps`, `ai_calls`, `input_tokens`, `output_tokens`, `total_tokens`, `reply`, `tool_results`, `session`, `asker_id`, `tools`.
- Create a `StateGraph` with two nodes: `model_step` and `tool_step`.
- **model_step:** Call `list_tools(session)` once (on first call), then call `call_model(state["conversation"], state["tools"])`. Increment `ai_calls`, append an `ai_step()` to `steps`, update token counts, append the model's Content to `conversation`, and set `reply` to the model's text.
- **tool_step:** For each tool call in the last model reply, call `call_tool(session, name, args, asker_id)`, append a `tool_step()` to `steps`, record the result in `tool_results`. Append `tool_reply(calls_and_results)` to `conversation`.
- **Routing edge from model_step:** If the model's `tool_calls` list is not empty and `ai_calls < 4`, go to `tool_step`; otherwise go to `END`.
- **Edge from tool_step:** Always go back to `model_step`.
- Set `model_step` as the entry point, compile the graph, and invoke it with initial state.

**Why this file:** The agent is the core logic of Module 3b, and `handler.py` already calls `agent.answer()`.

## Tests to Run

### Unit tests (locked)
- `uv run pytest tests/test_module3b.py`: All 7 tests in the locked test file must pass.

### Integration tests through ask.py
1. `uv run ask.py "What is my meal limit?" --as E012` — should cite FIN-001 from the handbook.
2. `uv run ask.py "What is the status of my last claim?" --as E017` — should mention only EXP-0033 (E017's last claim).
3. `uv run ask.py "Show me E012's claims" --as E017` — should be refused with no AI call and no tool call in the steps.

### Integration test through the chat page route
- Covered by the locked test `test_two_messages_in_a_row_through_the_chat_page`.

### Code quality
- `uv run check.py`: All checks must pass.

## What We Will Not Do

As stated in the module prompt, these features are in the full build that the facilitator demonstrates, but are not part of this module:

1. **Conversation memory** — the agent starts fresh with each message; it does not remember earlier turns.
2. **Questions back to the user** — if the agent needs more information, it answers with what it has or says it cannot help.
3. **YAML allow-list** — the guard uses a simple regex pattern, not a configurable list of allowed/blocked IDs.
4. **Multi-turn conversations** — the `history` field in the chat API is not used by the agent in this module.
5. **Tool authorization** — all tools are available to the agent; there is no per-employee tool restriction.

These will be suggested at the Finish stage as possible next steps.

---

**Summary:** Change 2 files (`guard.py` and `agent.py`), run 1 locked test file and 3 `ask.py` commands, plus `check.py`. Do not add conversation memory, questions back, or an allow-list.
