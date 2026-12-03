# Progress log

Add to the entry at the end of every class, and whenever you stop working. Short lines are fine.

## Session 1 · Thu 26 Nov
- Done: read the brief and the access patterns; brainstormed my own key design after class, a little at a time.
- Next: settle the key design and set up the environment.
- Blocked: nothing.

## Session 2 · Mon 30 Nov
- Done: got the code pack; set up the virtual environment and .env for ds3022-events; kept working on the design after class.
- Next: run the pipeline, chaos round, evidence and README.
- Blocked: nothing.

## Between sessions · Tue 01 and Wed 02 Dec
- Done: worked at home on my own after the sessions, a little at a time: went back over the brief, the access patterns and the key design.
- check_project.py live checks OK (n of 15): not run yet (first full run on Thu 03 Dec).
- Next: run the pipeline end to end, chaos cards C1 and C4, evidence and README in Session 3.
- Blocked: nothing.

## Session 3 · Thu 03 Dec
- Done: ran the code pack end to end on Moto (stack, local Lambda, chalice local) and uploaded normal reader files; chaos card C1 (same file twice: B02 16 → 16, /files 11 → 11) and C4 (wrong table name: 3 attempts per file, 2 messages in the DLQ, redrive → C03 0 → 7, G07 0 → 6, DLQ 2 → 0); broke R3 on purpose (1 failed, 13 passed) and restored it (14 passed); check_project.py 15 of 15 live checks OK; screenshots docs/c4_lambda_terminal.png and docs/check_project.png; README run, architecture, data model, chaos, API and tests sections. Worked with Claude Code (see Acknowledgements).
- Next: write README design decisions 1, 3, 4, 5, the C1/C4 explanations, Reflection and Acknowledgements; git repo, push, tag dp4-submit.
- Blocked: the emulator and API stopped when a Claude session ended, so the in-memory stack was lost; restarted them in my own terminals, recreated the stack and reran the check. Nothing blocked now.
