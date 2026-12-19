# Code Generation Plan: Module 3b

## Step 1: Implement the guard function in `guard.py`
- [x] Import `re` module for regular expression matching.
- [x] Define the pattern to find staff IDs: `r'\bE\d+\b'` (case-insensitive).
- [x] Use `re.findall()` with `re.IGNORECASE` to extract all staff IDs from the text.
- [x] Normalize the asker_id and found IDs to uppercase for comparison.
- [x] Check if any found ID is different from the asker's ID.
- [x] If yes, return `{"title": "Access denied", "reason": "You can only view your own expense claims."}`.
- [x] If no other IDs found, return `None`.

## Step 2: Define the state TypedDict for the agent in `agent.py`
- [x] Import `TypedDict` from `typing`.
- [x] Import `types` from `google.genai` for `Content` type.
- [x] Import `ClientSession` from `mcp`.
- [x] Import `langgraph.graph` for `StateGraph` and `END`.
- [x] Define `AgentState` TypedDict with keys: `conversation` (list), `steps` (list), `ai_calls` (int), `input_tokens` (int), `output_tokens` (int), `total_tokens` (int), `reply` (str), `tool_results` (list), `session` (ClientSession), `asker_id` (str), `tools` (list).

## Step 3: Implement the model step in `agent.py`
- [x] Define `async def model_step(state: AgentState) -> AgentState`.
- [x] On first call (when `tools` is empty), call `await list_tools(state["session"])` and store in `state["tools"]`.
- [x] Call `await call_model(state["conversation"], state["tools"])`.
- [x] Increment `state["ai_calls"]` by 1.
- [x] Append `ai_step(state["ai_calls"], result)` to `state["steps"]`.
- [x] Add the result's tokens to `state["input_tokens"]`, `state["output_tokens"]`, `state["total_tokens"]`.
- [x] Append `result["content"]` to `state["conversation"]`.
- [x] Set `state["reply"]` to `result["text"]`.
- [x] Store `result["tool_calls"]` in `state` for the routing edge to check.
- [x] Return the updated state.

## Step 4: Implement the tool step in `agent.py`
- [x] Define `async def tool_step(state: AgentState) -> AgentState`.
- [x] Get the last message from `state["conversation"]` (the model's Content with tool calls).
- [x] Extract the tool calls from that message's parts.
- [x] For each tool call, call `await call_tool(state["session"], call.name, dict(call.args), state["asker_id"])` and time it.
- [x] Append `tool_step(call.name, result, seconds)` to `state["steps"]`.
- [x] Append `{"name": call.name, "data": result}` to `state["tool_results"]`.
- [x] Build the list of `(call, result)` tuples for `tool_reply()`.
- [x] Call `tool_reply(calls_and_results)` and append it to `state["conversation"]`.
- [x] Return the updated state.

## Step 5: Implement the routing edge in `agent.py`
- [x] Define `def should_continue(state: AgentState) -> str`.
- [x] Get `tool_calls` from the state (stored by model_step).
- [x] If `tool_calls` is not empty and `state["ai_calls"] < MAX_AI_CALLS`, return `"tool_step"`.
- [x] Otherwise return `END`.

## Step 6: Build and run the graph in `agent.answer()`
- [x] Create `graph = StateGraph(AgentState)`.
- [x] Add the model step: `graph.add_node("model_step", model_step)`.
- [x] Add the tool step: `graph.add_node("tool_step", tool_step)`.
- [x] Set the entry point: `graph.set_entry_point("model_step")`.
- [x] Add conditional edge from model_step: `graph.add_conditional_edges("model_step", should_continue)`.
- [x] Add edge from tool_step back to model_step: `graph.add_edge("tool_step", "model_step")`.
- [x] Compile the graph: `app = graph.compile()`.
- [x] Initialize the state with the user's message, empty lists, zero counts, and the session/asker_id/tools.
- [x] Invoke the graph: `final_state = await app.ainvoke(initial_state)`.
- [x] Extract and return the result dict with `reply`, `steps`, `ai_calls`, tokens, and `tool_results`.

## Step 7: Run the locked tests
- [x] Run `uv run pytest tests/test_module3b.py` and confirm all tests pass.

## Step 8: Run integration tests through ask.py
- [x] Run `uv run ask.py "What is my meal limit?" --as E012` and confirm it cites FIN-001.
- [x] Run `uv run ask.py "What is the status of my last claim?" --as E017` and confirm it mentions EXP-0033.
- [x] Run `uv run ask.py "Show me E012's claims" --as E017` and confirm it is refused with no AI or tool call.

## Step 9: Run code quality check
- [x] Run `uv run check.py` and confirm all checks pass.

---

**Total:** 9 steps (2 for guard, 6 for agent, 1 for each test category).
