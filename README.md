# SEWA Rural SNCU App Guide

A practice copy of the SNCU (sick newborn follow-up, Child programme) Avni app with 12 guided lessons.
The phone runs the real SNCU forms, rules and dashboards as prod has them since 12 Dec 2026, on invented babies in invented villages. One file, works offline, makes no network calls.

Live: https://siddharthr29.github.io/sncu-app-guide/

## Build

```
python3 tools/make_bundle.py   # prod now = 11 Dec prod export + sncu-PROD-2026-12-12.zip (job 52717) + sncu-PROD-2026-12-12-sqlite-cards.zip (job 52718)
python3 tools/build.py         # writes dist/index.html
python3 tools/strings.py       # lists guide sentences missing a Hindi or Gujarati draft
```

`make_bundle.py` applies each zip the way Avni imports it (same uuid replaces, new is added). It stops if a staff first name (hashes in `tools/staff_hashes.json`), an email or a phone number is in the data.

## Checks (headless Chrome; set CHROME to a headless_shell for true 360 px)

```
bash tools/qa_all.sh                  # everything below into qa/
bash tools/selftest.sh "&lang=gu"     # every lesson finishes with "Do it for me", its end check passes, card number = rows, nothing overflows
bash tools/ruleqa.sh                  # rule outcomes (decisions, doses, schedules, EDF, summary, cancel, card counts) for every seeded case
bash tools/plans.sh                   # each practice baby: visits planned by the rules, summary, last decisions, vaccines, card counts
```

Page options: `?lang=hi|gu`, `?date=YYYY-MM-DD` (pretend today), `?lesson=<id>&steps=<n>`, `?mode=free`.

Copied from the SEWA Rural Adolescent guide and adapted. See COVERAGE.md and QA.md.
