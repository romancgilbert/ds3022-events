# Badge-Reader Access Events: S3 → Lambda → DynamoDB

**Author:** Roman Gilbert
**DS 3022 Data Project 4, Fall 2026**

## How to run

Everything runs on your laptop against the Moto emulator: no AWS account is needed. You need Python 3.12 or newer.

**0. One-time setup** (from the root of the `ds3022-events` clone):

```bash
cd ds3022-events
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env               # points boto3 at http://127.0.0.1:9324
```

Then open **four terminals**. In each one, activate the virtual environment first: `source ~/path/to/ds3022-events/.venv/bin/activate`.

**1. Emulator terminal** (leave it running):

```bash
cd ds3022-events
moto_server -p 9324
```

**2. Work terminal:** create the stack (bucket `ds3022-access-events`, tables `access` and `file_log`):

```bash
cd ds3022-events/project4
python kit/stack.py create         # expect CREATE_COMPLETE
```

The emulator keeps everything in memory. If you restart `moto_server`, run `python kit/stack.py create` again.

**3. Lambda terminal** (leave it running; its output plays the part of CloudWatch Logs):

```bash
cd ds3022-events/project4
python kit/local_lambda.py         # wait for "Waiting for files ..."
```

**4. API terminal** (leave it running; it reloads when you save):

```bash
cd ds3022-events/project4/access-events
chalice local --stage local --port 8000
```

**5. Work terminal:** upload reader files, then look at the results:

```bash
cd ds3022-events/project4
python kit/doors.py normal         # 5 reader files; the Lambda terminal prints one "REPORT ... status: ok" per file
curl "http://127.0.0.1:8000/files"
```

**6. Work terminal:** the check and the tests:

```bash
python kit/check_project.py        # needs terminals 1, 3 and 4 running; 15 of 15 live checks OK, then READY
cd access-events
pytest -q                          # 14 passed (uses its own in-process fake AWS, not the running emulator)
```

## Architecture

```
 kit/doors.py                 S3 bucket                      SQS queue                 kit/local_lambda.py
 (badge readers)  ──put──►   ds3022-access-events  ──ObjectCreated──►  access-file-events  ──►  (plays the Lambda service)
 uploads/<reader>/<ts>.json   (suffix .json only)     event message                                │
                                                                                                    ▼
                                                              access-events/app.py  on_file(event)
                                                              1. s3.get_object(key)
                                                              2. json.loads  ── not JSON ──► file_log row "rejected", return
                                                              3. validate.split(): rules R1-R6, times to UTC
                                                              4. model.items_for(): 3 items per valid event
                                                                 batch_writer(overwrite_by_pkeys=[PK, SK])
                                                              5. log_file(): one row per file in file_log
                                                                     │                          │
                                                                     ▼                          ▼
                                                           DynamoDB table "access"     DynamoDB table "file_log"
                                                           PK + SK (single table)      file_key
                                                                     │                          │
                                                                     └──────────┬───────────────┘
                                                                                ▼
                                                    chalice local :8000  (routes in app.py)
                                                    GET /buildings/{code}/access?date=      Query BLDG#<code>#<date>
                                                    GET /buildings/{code}/after-hours?date= Query BLDG#..., filter 22:00-06:00 granted
                                                    GET /users/{user}/access?limit=         Query USER#<user>, newest first
                                                    GET /events/{event_id}                  GetItem EVENT#<id> / EVENT
                                                    GET /files                              Scan file_log

 Error path (infrastructure error: on_file raises, e.g. a wrong table name)
   attempt 1 ──ERROR──► message stays on access-file-events ──~10 s──► attempt 2 ──~10 s──► attempt 3
       └─► "GAVE UP ... after 3 attempts" ──► SQS dead-letter queue  access-file-dlq
           fix the bug, restart local_lambda.py ──► python kit/redrive.py --go ──► back to access-file-events ──► REPORT ... ok
```

On AWS, `chalice deploy` connects the bucket straight to the Lambda function and the Lambda service does the retries (1 try + 2 retries). The emulator cannot run Lambda, so `kit/local_lambda.py` does the same job through the queue `access-file-events` (it waits 10 s between attempts instead of 1 and 2 minutes).

## Data model

One table, `access` (partition key `PK`, sort key `SK`, both strings, on-demand billing), and one item **per access pattern** for every valid event: three items per event, all with the same six event fields. A second table, `file_log` (partition key `file_key`), has one row per uploaded file.

| Pattern | Table | Partition key | Sort key | Operation |
|---|---|---|---|---|
| P1 building + day, time order | `access` | `BLDG#<building_code>#<YYYY-MM-DD>` | `<access_time>#<event_id>` | Query (ascending) |
| P2 user, newest first | `access` | `USER#<user_identity>` | `<access_time>#<event_id>` | Query, `ScanIndexForward=False`, `Limit=N` |
| P3 one event | `access` | `EVENT#<event_id>` | `EVENT` | GetItem |
| After hours | `access` | `BLDG#<building_code>#<YYYY-MM-DD>` | `<access_time>#<event_id>` | Query (as P1), then keep `granted` with hour ≥ 22 or < 6 |
| Files | `file_log` | `file_key` | (none) | Scan (small table) |

Example: event `C03-66-20261203203255-a8d3` (user `qt3z`, door 66 of C03, 20:32:55 UTC on 3 Dec), as stored in my `access` table after card C4:

```json
{"PK": "BLDG#C03#2026-12-03",               "SK": "2026-12-03T20:32:55Z#C03-66-20261203203255-a8d3", "event_id": "C03-66-20261203203255-a8d3", "building_code": "C03", "building_door_id": "66", "user_identity": "qt3z", "access_time": "2026-12-03T20:32:55Z", "result": "granted"}
{"PK": "USER#qt3z",                         "SK": "2026-12-03T20:32:55Z#C03-66-20261203203255-a8d3", "event_id": "C03-66-20261203203255-a8d3", "building_code": "C03", "building_door_id": "66", "user_identity": "qt3z", "access_time": "2026-12-03T20:32:55Z", "result": "granted"}
{"PK": "EVENT#C03-66-20261203203255-a8d3",  "SK": "EVENT",                                            "event_id": "C03-66-20261203203255-a8d3", "building_code": "C03", "building_door_id": "66", "user_identity": "qt3z", "access_time": "2026-12-03T20:32:55Z", "result": "granted"}
```

The keys are built in [access-events/chalicelib/model.py](access-events/chalicelib/model.py) and the tables are defined in [template.yaml](template.yaml).

## Design decisions

Answer each in 2-4 sentences, in your own words, with your own numbers.

**1. Keys.** The starting key (`event_key` + `access_time`) uses a timestamp as its partition key. That has nothing to do with buildings or users, so the building and user questions (P1 and P2) would need a Scan, and it can only find one event at a time. The given design writes each event three times, once for each way it gets looked up, so a building, a user or a single event is always a Query or GetItem. For the C03 file, 7 events became 21 items. Three writes sounds wasteful, but a reader only writes an event once, while the security office reads that same event again and again, and those reads need to be fast. In Session 1 I sketched a rough key on `event_id`, plus one on building and time. That covered single events and buildings, but not users, which the given design also handles.

**3. Idempotency.** I count two events as the same if they have the same `event_id` and `access_time`. If a whole file is uploaded again, its items and its log row are simply overwritten. If a reader retries, the items are overwritten too, but one new row shows up in `file_log`. And if the same event appears twice inside one file, `overwrite_by_pkeys` drops the extra copy before anything is written.

**4. Data errors vs infrastructure errors.** I split errors into two groups. If the data is the problem (the file isn't JSON, or it breaks one of rules R1–R6), retrying won't help, so the function logs it and returns. I saw this in the check run, where f4 was rejected. If the infrastructure is the problem, the function raises on purpose, because a retry can succeed once the problem is fixed. If it doesn't, the DLQ keeps the message, so nothing is lost. That's what happened in C4.

**5. Time.** Readers don't all send the same time offset, so I convert every time to UTC before storing it. Otherwise two events from the same moment could sort in the wrong order, land on different days in the key, or slip past the 22:00–06:00 after-hours filter. The day is just the first 10 characters of the UTC time, so an event at 00:30+01:00 on the 9th is stored under the 8th. Late events are filed by their own `access_time`, not by when they were uploaded, so they still end up on the right day.

## Chaos round

| Card | Prediction | What I did | Numbers before → after | Explanation |
|---|---|---|---|---|
| C1 Same file twice | "The counts will differ." | Uploaded one reader file with `python kit/doors.py normal --files 1` (`uploads/B02-56/20261203T213137-929f.json`, building B02, 5 events on 2026-12-03), then uploaded the same file again with `python kit/doors.py again uploads/B02-56/20261203T213137-929f.json`. | B02 count on 2026-12-03: **16 → 16**. Rows in `/files`: **11 → 11** (the file's row stayed, `processed_at` 21:31:37 → 21:31:49). Lambda terminal: 2 `REPORT` lines for the file, both `ok`, `valid: 5`. | I thought uploading the same file again would add its events a second time, but the count stayed at 16. An event always gets the same keys: the sort key is `access_time#event_id` (`model.py:24`), so the second `put_item` just overwrote the item that was already there. `file_log` works the same way. It's keyed by file name, so that file's row got replaced and `/files` still showed 11. |
| C4 Broken config, DLQ, redrive | "2 tries." | Misspelled the table name as `"acess"` in the `local` stage of `access-events/.chalice/config.json`, restarted `kit/local_lambda.py`, uploaded 2 files with `python kit/doors.py normal --files 2` (C03-66 with 7 events, G07-19 with 6). Then put `"access"` back, restarted `local_lambda.py` and ran `python kit/redrive.py --go`. | Attempts per file: **3** (22:32:49, 22:32:59, 22:33:10), each `ResourceNotFoundException` on `BatchWriteItem`, then `GAVE UP` → `access-file-dlq`. In the DLQ: **2 → 0** after the redrive. C03 count on 2026-12-03: **0 → 7**; G07: **0 → 6**. Rows in `/files`: **11 → 13**, both `ok`. | I expected 2 tries and got 3, because Lambda counts the first attempt and then retries twice on top of it. My `try` block only covers the JSON parsing (`app.py:30-35`). The table write is at `app.py:38-41`, outside it, so when the table failed the error went straight up. Lambda retried, and after the third failure each message went to the DLQ. Without a DLQ, the two messages would have been dropped after that third attempt, and the 13 events in them would never have been processed. Once the table was working again I redrove the queue, and C03 went from 0 to 7 events and G07 from 0 to 6. |

![Lambda terminal during card C4](docs/c4_lambda_terminal.png)

## API

All calls are against my running API (`chalice local --stage local --port 8000`) after the chaos round. Long responses are shortened with `...`.

**P1, building and day** (oldest first):

```bash
curl "http://127.0.0.1:8000/buildings/C03/access?date=2026-12-03"
```
```json
{"building_code": "C03", "date": "2026-12-03", "count": 7, "events": [
  {"event_id": "C03-66-20261203203255-a8d3", "building_code": "C03", "building_door_id": "66", "user_identity": "qt3z", "access_time": "2026-12-03T20:32:55Z", "result": "granted"},
  {"event_id": "C03-66-20261203203612-2aec", "building_code": "C03", "building_door_id": "66", "user_identity": "yld2lux", "access_time": "2026-12-03T20:36:12Z", "result": "granted"},
  ...]}
```

Without a date, `curl "http://127.0.0.1:8000/buildings/C03/access"` returns **400** `{"Code": "BadRequestError", "Message": "date=YYYY-MM-DD is required"}`.

**After hours** (granted, 22:00 to 06:00 UTC):

```bash
curl "http://127.0.0.1:8000/buildings/J10/after-hours?date=2026-11-02"
```
```json
{"building_code": "J10", "date": "2026-11-02", "count": 2, "events": [
  {"event_id": "J10-11-20261102013000-c000", "building_code": "J10", "building_door_id": "11", "user_identity": "chk1a", "access_time": "2026-11-02T01:30:00Z", "result": "granted"},
  {"event_id": "J10-11-20261102231000-c009", "building_code": "J10", "building_door_id": "11", "user_identity": "chk1a", "access_time": "2026-11-02T23:10:00Z", "result": "granted"}]}
```

**P2, a user's latest accesses** (newest first):

```bash
curl "http://127.0.0.1:8000/users/qt3z/access?limit=3"
```
```json
{"user_identity": "qt3z", "count": 2, "events": [
  {"event_id": "J10-46-20261203211356-ce3d", "building_code": "J10", "building_door_id": "46", "user_identity": "qt3z", "access_time": "2026-12-03T21:13:56Z", "result": "granted"},
  {"event_id": "C03-66-20261203203255-a8d3", "building_code": "C03", "building_door_id": "66", "user_identity": "qt3z", "access_time": "2026-12-03T20:32:55Z", "result": "granted"}]}
```

**P3, one event:**

```bash
curl "http://127.0.0.1:8000/events/C03-66-20261203203255-a8d3"
```
```json
{"event_id": "C03-66-20261203203255-a8d3", "building_code": "C03", "building_door_id": "66", "user_identity": "qt3z", "access_time": "2026-12-03T20:32:55Z", "result": "granted"}
```

An unknown id, `curl "http://127.0.0.1:8000/events/nope"`, returns **404** `{"Code": "NotFoundError", "Message": "event nope not found"}`.

**Files** (newest first; 13 files at this point: 11 `ok`, 1 `partial`, 1 `rejected`):

```bash
curl "http://127.0.0.1:8000/files"
```
```json
[{"file_key": "uploads/C03-66/20261203T213249-8d13.json", "processed_at": "2026-12-03T21:35:32+00:00", "status": "ok", "valid": 7, "rejected": 0, "reasons": []},
 ...
 {"file_key": "check/J10-11/f4.json", "processed_at": "2026-12-03T21:19:05+00:00", "status": "rejected", "valid": 0, "rejected": 1, "reasons": ["not JSON: Expecting property name enclosed in double quotes: line 9 column 6 (char 200)"]},
 {"file_key": "check/J10-12/f3.json", "processed_at": "2026-12-03T21:19:05+00:00", "status": "partial", "valid": 6, "rejected": 6, "reasons": ["R1 missing user_identity", "R2 unknown building", "R3 door not 10-69", "R4 bad user_identity", "R5 access_time in the future", "R6 result not granted/denied"]},
 ...]
```

## Tests

Run them inside `access-events` (they use moto in-process, so no terminals need to be running):

```bash
cd access-events
pytest -q        # 14 passed
```

The 14 tests in [access-events/tests/test_app.py](access-events/tests/test_app.py) cover:

- **A good file, then the building route:** 5 events stored, `count` 5, oldest first.
- **Idempotency:** the same file twice, an event repeated inside one file, and a reader retry in a new file give 2 events and 2 `/files` rows, not more.
- **The user route:** `limit=2` returns the two newest events, newest first.
- **The event route:** a time of `00:30:00+01:00` is stored as `2026-11-08T23:30:00Z`; an unknown id returns 404.
- **After hours:** only the granted event at 23:10 is returned; a denied event at 02:00 and a daytime event are not.
- **A broken file:** `{"events": [` (not JSON) is logged as `rejected` and the function returns instead of raising.
- **Missing date:** `/buildings/J10/access` without `?date=` returns 400.
- **The rules (7 tests, `test_rules`):** one bad event per case, each rejected with a reason that starts with the rule's name: R1 `user_identity` missing, R2 building `Z99`, R3 door `"7"`, R4 `"Student 42"`, R5 one hour in the future, R5 no time zone (`2026-11-09 09:00:00`), R6 result `"maybe"`.

**A test made to fail on purpose.** I commented out the R3 check in [validate.py:30-31](access-events/chalicelib/validate.py#L30-L31) (`if not door.isdigit() or not 10 <= int(door) <= 69:` and its `return None, "R3 door not 10-69"`). `pytest -q` then gave **1 failed, 13 passed**. The failing test was `tests/test_app.py::test_rules[change2-R3]` (an event with door `"7"`), with `AttributeError: 'NoneType' object has no attribute 'startswith'`: without R3, door 7 passed validation, so the reason came back as `None` instead of a string starting with `"R3"`. I put the two lines back (the file is identical to the code pack again) and `pytest -q` gave **14 passed**.

![check_project.py output](docs/check_project.png)

## Reflection

What surprised me most was that this project came easier than I expected. The earlier projects had already given me a lot of the experience I needed, so I wasn't starting from zero. It was still hard conceptually at times. In C1 I thought re-uploading a file would add more events, and it didn't. In C4 I expected 2 tries and got 3. Getting those wrong made me go back and work out why, and that's when things like retries, the DLQ and overwriting by key actually made sense. Doing it hands-on, breaking things on purpose and fixing them, made me learn it more deeply than just reading about it would have. I understand how these systems fit together a lot better now. If data comes in as separate files or events every so often, I'd pick Lambda, since it only runs when something arrives and I don't have to keep a cluster running like in Project 3.

## Acknowledgements

- **People:** none. I worked on my own, at home after each session.
- **Given code:** the instructor's Project 4 kit (`kit/stack.py`, `local_lambda.py`, `doors.py`, `redrive.py`, `check_project.py`, the README template) and the code pack of Mon 30 Nov (`template.yaml`, `app.py`, `chalicelib/model.py`, `chalicelib/validate.py`, the 14 tests, `policy-dev.json`). I did not change the given code, except for two temporary edits that I reverted: the table name in `.chalice/config.json` for card C4, and the R3 lines in `validate.py` for the failing test. The setup (virtual environment, `.env`, `moto_server`) comes from the Session 20 to 22 examples in this repository.
- **AI assistance:** Claude Code (Anthropic) on Thu 03 Dec. I used it to unzip the kit and the code pack, start the emulator, the stack and the API, and upload reader files. It also carried out the steps of cards C1 and C4 (the config edit, the uploads, the redrive) while I watched and restarted the Lambda in my own terminal and took the screenshots. It broke and restored the R3 test, and explained which lines of `app.py`, `model.py` and `validate.py` cause each result. It drafted the factual README sections (How to run, Architecture, Data model, the "What I did" and numbers columns of the chaos table, API, Tests) from real output of my running pipeline, and it set up git. The chaos-round predictions are mine.
- **How I checked it:** I read the Lambda terminal myself during C4 (3 `ERROR` attempts per file, `GAVE UP`, then `REPORT ... ok` after the redrive; screenshot in `docs/`). I ran `python kit/check_project.py` myself (15 of 15 live checks OK; screenshot in `docs/`) and `pytest -q` (14 passed). I compared the README examples with `curl` calls to my own API.
