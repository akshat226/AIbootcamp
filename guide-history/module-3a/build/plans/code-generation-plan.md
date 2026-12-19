# Code Generation Plan: Module 3a

## Steps

- [x] **Step 1:** Add `import csv` and `from pathlib import Path` at the top of `server.py` (after existing imports)

- [x] **Step 2:** Create the Pydantic input model `GetMyExpenseClaimsInput` with no fields (just `pass` in the class body) to enforce zero inputs

- [x] **Step 3:** Write the tool function signature: `@mcp.tool()` decorator, function name `get_my_expense_claims`, parameter `ctx: Context`, return type `str`

- [x] **Step 4:** Write the docstring describing what the tool returns: JSON list of the caller's expense claims, newest first, with all eight fields listed and their formats (dates YYYY-MM-DD, amounts in rupees), stating it takes no input

- [x] **Step 5:** Read the asker_id using `getattr(ctx.request_context.meta, "asker_id", None)` and store in a variable

- [x] **Step 6:** Check if asker_id is None, and if so raise a RuntimeError with message "No asker_id in request metadata"

- [x] **Step 7:** Get the path to the CSV file using `Path(__file__).parent.parent / "data" / "expense_claims.csv"` (server.py is in finnacle_mcp_server/, data/ is at project root)

- [x] **Step 8:** Open and read the CSV file using `csv.DictReader`, collecting all rows into a list

- [x] **Step 9:** Filter the claims list to keep only rows where `claim["employee_id"] == asker_id`

- [x] **Step 10:** Sort the filtered claims by `expense_date` in descending order using `sorted()` with a lambda key and `reverse=True`

- [x] **Step 11:** Log the call using `logger.info("get_my_expense_claims called by %s, returned %d claims", asker_id, len(sorted_claims))`

- [x] **Step 12:** Return `json.dumps(sorted_claims, ensure_ascii=False)` to match the pattern in search_handbook

- [x] **Step 13:** Run `uv run pytest tests/test_module3a.py` and verify all tests pass

- [x] **Step 14:** Run `uv run tools_check.py --as E017` and verify only EXP-0033 is listed

- [x] **Step 15:** Run `uv run tools_check.py --as E012` and verify EXP-0031 and EXP-0027 appear in that order

- [x] **Step 16:** Run `uv run check.py` and verify all checks pass
