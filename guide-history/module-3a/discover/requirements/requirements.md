# Requirements: Module 3a - Employee Expense Claims Tool

## Goal

Add a secure tool to the MCP server that allows employees to retrieve their own expense claims. The tool prevents any employee from seeing another employee's data, enforcing data privacy at the tool level rather than relying on the AI model.

## Functional Requirements

**FR1: Tool declaration**
The tool is named `get_my_expense_claims` and is declared in `finnacle_mcp_server/server.py` using the `@mcp.tool()` decorator. It has zero input parameters.

*Test:* `test_the_tool_exists()` confirms the tool is registered. `test_the_tool_takes_no_inputs()` confirms the input schema has no properties.

**FR2: Identity from system only**
The tool reads who is asking from `ctx.request_context.meta.asker_id` using `getattr()`. If no asker_id is present, the tool raises an error with a message containing "asker".

*Test:* `test_a_call_with_no_asker_is_refused()` confirms the error is raised and the message mentions the missing asker.

**FR3: Return only the asker's claims**
The tool reads `data/expense_claims.csv` and returns only rows where `employee_id` matches the asker_id. Unknown employee IDs return an empty list.

*Test:* `test_an_employee_sees_only_their_own_claims()` confirms E017 sees only EXP-0033. `test_an_unknown_employee_gets_no_claims()` confirms E999 gets an empty list.

**FR4: Claims sorted newest first**
Claims are sorted by `expense_date` in descending order (newest date first).

*Test:* `test_claims_come_newest_first()` confirms E012's claims are returned as [EXP-0031, EXP-0027], where EXP-0031 has expense_date 2026-12-02 and EXP-0027 has 2026-11-20.

**FR5: Complete claim data**
Each claim includes all eight CSV fields: claim_id, employee_id, expense_date, vendor, category, amount, status, decided_by, submitted_on. Dates are returned as YYYY-MM-DD strings, amounts as integers.

*Test:* `test_each_claim_has_the_described_fields()` confirms all fields are present and expense_date is in YYYY-MM-DD format.

**FR6: JSON return format**
The tool returns a JSON string (using `json.dumps()`) containing a list of claim dictionaries. The AI model's description states this format.

*Test:* All tests parse the result as JSON and access it as a list of dictionaries.

## Guardrails

**G1: No cross-employee data leak**
The tool has zero input parameters. The AI model cannot request another employee's claims because it has no way to specify an employee_id. The asker_id comes from the system infrastructure (`mcp_runtime.py` puts it in `_meta`), never from the model's arguments.

*Enforcement:* Pydantic input model with no fields. Test coverage in `test_the_tool_takes_no_inputs()` and `test_an_employee_sees_only_their_own_claims()`.

**G2: Authentication required**
Every call must have an asker_id. Calls without one fail immediately with a clear error.

*Enforcement:* Check `asker_id` at the start of the tool function. Test coverage in `test_a_call_with_no_asker_is_refused()`.

**G3: No output stream corruption**
The MCP server communicates over stdout using JSON-RPC. Any print() statement breaks the connection. All logging goes to stderr using `logger.info()`.

*Enforcement:* Use `logger.info()` for audit logs, following the pattern in `search_handbook`.

## How Requirements Will Be Tested

1. Run `uv run pytest tests/test_module3a.py` - all seven tests must pass
2. Run `uv run tools_check.py --as E017` - must show EXP-0033 only
3. Run `uv run tools_check.py --as E012` - must show EXP-0031 and EXP-0027 in that order
4. Run `uv run check.py` - all style and format checks must pass
