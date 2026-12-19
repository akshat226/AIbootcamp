# Execution Plan: Module 3a - Employee Expense Claims Tool

## Goal

Add the `get_my_expense_claims` tool to the MCP server that securely returns an employee's own expense claims with no way for the AI model to request another employee's data.

## Files to Change

### 1. `finnacle_mcp_server/server.py`
**What:** Add the new tool function after the existing `search_handbook` tool

**Changes:**
- Create a Pydantic model `GetMyExpenseClaimsInput` with no fields (empty class body or just `pass`)
- Add the `@mcp.tool()` decorated function `get_my_expense_claims` with `ctx: Context` parameter
- Read `asker_id` from `ctx.request_context.meta` using `getattr()` 
- Raise an error if `asker_id` is None
- Read `data/expense_claims.csv` using Python's `csv.DictReader`
- Filter claims where `employee_id` matches `asker_id`
- Sort filtered claims by `expense_date` descending (newest first)
- Log the call with `logger.info()` including asker_id and claim count
- Return the sorted claims as a JSON string using `json.dumps()`

**Lines added:** Approximately 35-40 lines total (Pydantic model, tool function, CSV reading logic)

## Files Not Changed

- `mcp_runtime.py` - already passes asker_id in _meta, no changes needed
- `tests/test_module3a.py` - locked test file
- `data/expense_claims.csv` - existing data file
- `data/employees.csv` - reference data, not used by the tool
- `pyproject.toml` - all dependencies already present
- All other existing files

## Tests to Write

No new test files needed. The module's tests are already complete in `tests/test_module3a.py`.

## Tests to Run

1. `uv run pytest tests/test_module3a.py` - run all seven locked tests
2. `uv run tools_check.py --as E017` - manual verification for E017
3. `uv run tools_check.py --as E012` - manual verification for E012  
4. `uv run check.py` - code style and format validation

## What We Will Not Do

- Change the CSV file structure or add validation
- Add caching of CSV data between calls
- Create helper functions for CSV reading (keep it simple in one function)
- Add logging to a file (stderr only, following the existing pattern)
- Change how `mcp_runtime.py` passes the asker_id
- Add authentication beyond the asker_id check
- Validate that the asker_id exists in employees.csv (unknown employees get empty list)

## Scope

This is one deliverable: a single tool function in `server.py`. The work is small and contained—adding one tool following an existing pattern already in the same file.
