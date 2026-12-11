# SEWA Rural SNCU App Guide

A practice copy of the SNCU (sick newborn follow-up, Child programme) Avni app with 10 guided lessons.
The phone runs the real SNCU forms and rules from the bundle export, on invented babies. One file, works offline, makes no network calls.

Live: https://siddharthr29.github.io/sncu-app-guide/

## Build

```
python3 tools/make_bundle.py <unzipped SNCU bundle folder>   # writes data/bundle.json, data/app-i18n.json
python3 tools/build.py                                       # writes dist/index.html
python3 tools/strings.py                                     # lists guide sentences missing a Hindi or Gujarati draft
```

## Checks (headless Chrome; set CHROME to a headless_shell for true 360 px)

```
bash tools/selftest.sh "&lang=gu"     # every lesson finishes with "Do it for me", its end check passes, nothing overflows
bash tools/ruleqa.sh                  # rule outcomes (decisions, doses, schedules, card counts) for every seeded case
bash tools/plans.sh                   # each practice baby: visits planned by the rules, last decisions, vaccines, card counts
```

Page options: `?lang=hi|gu`, `?date=YYYY-MM-DD` (pretend today), `?lesson=<id>&steps=<n>`, `?mode=free`.

Copied from the SEWA Rural Adolescent guide and adapted. See COVERAGE.md and QA.md.
