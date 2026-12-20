# Audit Trail: Module 5

## Start, 2026-12-20T10:27:22Z
**Student said:** "<session_context>
Only the last <session_context> block is current; it remains current until a later block supersedes it.
The current model is Claude Sonnet 4.5.
</session_context>

<role>

Act as a careful Python engineer pairing with me. I am a student learning how a person stays in charge of an AI system's decisions, so explain your choices in plain words as you go.

</role>

<context>

FinnacleDesk is a Finance help desk that runs on my laptop. In Module 4, claims that can't be approved automatically are marked for the manager's review. In this module the manager decides them, by opening an Approve or a Reject link and pressing Confirm.

Two things must be true, and both are enforced in code. A link can't be forged or altered: each one carries an HMAC-SHA256 signature made with a secret key that only the desk holds, so changing a single character breaks it. And only the first decision counts: if the manager clicks Approve twice, or Approve and then Reject, the second click changes nothing, even if both arrive at the same moment.

Those two pieces are mine: four functions in `links.py`.

</context>

<given>

These files are given and already work. Read them before you plan, and use them as they are:

- `links.py`: the four empty functions, `sign()`, `make_token()`, `check_token()` and `record_decision()`. Their docstrings are the contract, including the token's exact form.

- `approvals.py`: holds the secret key in `data/approval.key`, stores each link's expiry, and calls your functions. Its commands `uv run approvals.py list` and `uv run approvals.py decide "<link>"` test the links from the terminal.

- `approval_pages.py`: the manager's pages, `/manager` and `/approve`.

- `tests/test_module5.py`: the tests your work must pass. They are locked: don't change them. If you want an extra test, add it in a new file.

</given>

<task>

Fill in the four functions in `links.py`.

</task>

<rules>

- Use Python's `hmac` and `hashlib` modules for the signature, and compare signatures with `hmac.compare_digest`, never `==`, so the time taken doesn't reveal how much of a forged signature was right.

- "First click wins" is one guarded UPDATE whose WHERE clause includes `status = 'manager_review'`; its row count says whether this click was first. Don't read the status first and then write: two clicks at the same moment could both pass the read.

- `record_decision()` doesn't commit; `approvals.py` runs it inside its own transaction.

- Never print, log or commit the key. `data/approval.key` is already in `.gitignore`.

- Change only `links.py`.

</rules>

<success_criteria>

The module is done when all of these are true, each shown with real output you have just printed:

1. `uv run pytest tests/test_module5.py` passes.

2. `uv run pytest` passes every test, including the earlier modules'.

3. `uv run approvals.py list` shows a waiting claim with an Approve and a Reject link (Sneha's RC-10, filed in Module 4's done checks). If the list is empty because you already decided that claim earlier in this module, don't file anything: quote the output you printed then. Only if no claim has been waiting at any point, file it first: `uv run ask.py --receipt receipts/RC-10.png --as E013`, then `uv run ask.py "Yes, file it" --as E013`.

4. `uv run approvals.py decide "<the Approve link>"` prints "Decision recorded: approved", and running it again prints "Decision already recorded".

5. `uv run check.py` passes every line.

</success_criteria>

<how_we_work>

Follow the classroom G.U.I.D.E. workflow in `.kiro/steering/`. Before you write the requirements, ask me your questions in the questions file, and list any assumptions you are making. This module has one deliverable, the four functions in `links.py`; suggest anything more at the end in one line instead of building it.

</how_we_work>"
**Done:** Read the existing code (`links.py`, `approvals.py`, `approval_pages.py`, `tests/test_module5.py`), the module checklist, and Module 4 history for background.
**Decision:** Starting Module 5. Created `guide-state.md`. Moving to Requirements stage.

## Requirements, 2026-12-20T10:37:25Z
**Student said:** "proceed"
**Done:** Filled in all answers with recommended options (all A).
**Decision:** Moving forward to write requirements.md.

## Requirements approval, 2026-12-20T10:38:44Z
**Student said:** "proceed"
**Done:** Wrote requirements.md with four functional requirements, five guardrails, and test methods for each. Verified against checklist: all three items pass.
**Decision:** Requirements approved. Moving to Execution plan.

## Execution plan, 2026-12-20T10:39:42Z
**Student said:** "proceed"
**Done:** Wrote execution-plan.md identifying links.py as the only file to change, five test commands, and what we won't do. Verified against checklist: both items pass.
**Decision:** Execution plan approved. Moving to Code generation plan.

## Code generation plan, 2026-12-20T10:40:30Z
**Student said:** "proceed"
**Done:** Wrote code-generation-plan.md with 6 steps (implement each function, run tests, test terminal commands). Verified against checklist: all three items pass.
**Decision:** Code generation plan approved. Starting implementation.

## Code and test run, 2026-12-20T10:58:05Z
**Student said:** "proceed"
**Done:** Implemented all four functions in links.py. All tests pass: 9/9 module tests, 59/59 total tests, 9/9 check.py items. Terminal commands work: list shows links, first decide records, second decide prints "already recorded".
**Decision:** Code and test run complete. Moving to Finish.

## Finish, 2026-12-20T10:58:20Z
**Student said:** "proceed"
**Done:** Writing Finish entry and updating guide-state.md before staging.
**Decision:** Ready for key check and commit.

## Finish - commit request, 2026-12-20T11:52:44Z
**Student said:** "Please make sure guide-docs/guide-state.md and audit.md are up to date. Then run git add -A and check the staged files for keys with this one command, which prints file names only: git grep --cached -lE "AIza[0-9A-Za-z_-]{30}|lsv2_[a-z]{2}_". Never open or search .env. If the command lists no files, show me the staged files, then commit with the message "Module 5: the manager decides"."
**Done:** Updated audit.md with this entry. Both files are current. Ready to stage and commit.
**Decision:** Proceeding with git add -A, key check, and commit.
