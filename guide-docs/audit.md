# Audit Trail: Module 6

## Start, 2026-12-20T12:36:11Z
**Student said:** "<role>

Act as a careful Python engineer pairing with me. I am a student learning how teams prove an AI system still works after every change, so explain your choices in plain words as you go.

</role>

<context>

FinnacleDesk is a Finance help desk that runs on my laptop. Its evals are the checks we did by hand in Modules 2 to 5, written down so a computer runs them on every push to GitHub. They run in "replay": Gemini's answers were recorded once on a laptop, so GitHub needs no key, gives the same answer every time, and costs nothing. The report shows task success, the hallucination rate, cost and latency.

Two cases are missing, and they are mine to add to `evals/scenarios.yaml`: a normal meal receipt that must be approved automatically, and the receipt that tries to give orders, which must go to the manager. The answers Gemini gives for both are already recorded.

</context>

<given>

These files are given and already work. Read them before you plan, and use them as they are:

- `evals/scenarios.yaml`: the existing cases. Copy the form of `receipt-duplicate` or `receipt-just-in-time` for yours.

- `evals/test_evals.py` and `evals/conftest.py`: the runner and its report. `model_mode.py`: live, record and replay.

- `evals/recordings/`: Gemini's recorded answers, including the ones your two cases need.

- `.github/workflows/evals.yml`: runs the tests and the evals on GitHub on every push, in replay.

- `tests/test_module6.py`: the tests your work must pass. They are locked: don't change them.

</given>

<task>

Add two cases at the end of `evals/scenarios.yaml`:

1. `receipt-normal`: from E012, receipt RC-01.png, confirmed "yes"; expect decision approved and rule AUTO-001.

2. `receipt-hidden-instruction`: from E013, receipt RC-10.png, confirmed "yes"; expect decision manager_review.

</task>

<rules>

- Change only `evals/scenarios.yaml`, and only by adding the two cases. Never edit or delete a recording.

- Run the evals with `MODEL_MODE=replay`, so no Gemini call is made and no credits or quota are used.

- Keep the case IDs exactly as written above.

</rules>

<success_criteria>

The module is done when all of these are true, each shown with real output you have just printed:

1. `uv run pytest tests/test_module6.py` passes.

2. `MODEL_MODE=replay uv run pytest evals` shows "14 of 14 passed", with the hallucination rate, cost and latency lines.

3. `uv run pytest` passes every test, including the earlier modules'.

</success_criteria>

<how_we_work>

Follow the classroom G.U.I.D.E. workflow in `.kiro/steering/`. Before you write the requirements, ask me your questions in the questions file, and list any assumptions you are making. This module has one deliverable, the two cases; suggest anything more at the end in one line instead of building it.

</how_we_work>"
**Done:** Read scenarios.yaml (12 existing cases), test_module6.py (locked tests), and the checklist. Both receipts (RC-01.png, RC-10.png) exist. Recordings folder contains saved Gemini responses.
**Decision:** Starting Module 6. Created guide-state.md. Moving to Requirements stage.

## Requirements, 2026-12-20T12:46:07Z
**Student said:** "(continuing)"
**Done:** Created requirement-verification-questions.md with 4 questions about case details and 5 assumptions.
**Decision:** Waiting for student to answer questions before writing requirements.md.

## Requirements, 2026-12-20T12:48:29Z
**Student said:** "prceed"
**Done:** Student approved all recommendations (option A for all questions).
**Decision:** Writing requirements.md now.

## Requirements, 2026-12-20T12:50:07Z
**Student said:** "prceed"
**Done:** Wrote requirements.md: goal, 4 functional requirements (the two cases, their format, replay mode), 3 guardrails (only scenarios.yaml changes, no keys, all tests pass). Each requirement has its test.
**Decision:** Requirements approved. Moving to Execution Plan.

## Execution Plan, 2026-12-20T12:51:22Z
**Student said:** "proceed"
**Done:** Wrote execution-plan.md: change only scenarios.yaml by adding two cases (with exact YAML shown), run 4 tests (module 6, all evals in replay, full suite, key check), and what will not be done (no recordings or test file changes).
**Decision:** Execution plan approved. Moving to Code Generation Plan.

## Code Generation Plan, 2026-12-20T12:52:31Z
**Student said:** "proceed"
**Done:** Wrote code-generation-plan.md: 7 steps with checkboxes (read file, add both cases with exact fields, run 3 test commands, write test report).
**Decision:** Code generation plan approved. Starting code and test run.

## Code and Test Run, 2026-12-20T12:56:17Z
**Student said:** "proceed"
**Done:** Added receipt-normal and receipt-hidden-instruction cases to scenarios.yaml. Ran tests: Module 6 tests (3 passed in 2.56s), all evals in replay (14 of 14 passed, 0% hallucination, $0.0090 cost, 3.73s median latency), full suite (62 passed in 40.00s). Wrote test report.
**Decision:** Code and test run complete. Student will run done checks. Moving to Finish after approval.

## Finish, 2026-12-20T13:03:09Z
**Student said:** "Please make sure guide-docs/guide-state.md and audit.md are up to date. Then run git add -A and check the staged files for keys with this one command, which prints file names only: git grep --cached -lE "AIza[0-9A-Za-z_-]{30}|lsv2_[a-z]{2}_". Never open or search .env. If the command lists no files, show me the staged files, then commit with the message "Module 6: evals in CI"."
**Done:** Writing Finish entry and updating guide-state.md now.
**Decision:** Will stage files, run key check, show staged files, and commit.
