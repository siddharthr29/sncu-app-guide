# QA results (11 Dec 2026)

Run on the built `dist/index.html` (single file, about 3.6 MB) with headless Chromium (headless_shell, so 360 px is a real 360 px viewport).

| Check | Result |
|---|---|
| `selftest`: every lesson completes with "Do it for me" and passes its end check | 10/10 lessons, in English, Hindi and Gujarati, at 360x780 and 1366x900 (6 runs) |
| Same, with `?date=` 2027-01-31, 2027-03-01, 2027-07-31, 2027-10-15 | 10/10 each (practice data is relative to today) |
| Horizontal overflow (page and guide panels, checked after every step) | none at 360 or 1366 |
| JS errors / rule runtime errors | 0 |
| `ruleqa`: rule outcomes for the seeded cases | 25/25 (below) |
| Card count = rows in its list, every card | equal for all 9 |
| Network | none: the build fails if any http(s) reference sits in app data; no fetch/XHR in the code |
| Guide strings with Hindi and Gujarati drafts | 291/291 |

## ruleqa (expected values read from the rule code, then checked against the running rules)

- PNC, RR 66 + chest indrawing + 38.2 °C + Yellowish, 3.4 kg: Amoxicillin 1.25 ml, no Paracetamol (starts at 4 kg), referral reasons, Jaundice
- PNC, 38 °C, 4.5 kg: Amoxicillin 2.5 ml + Paracetamol 1.5-2.5 ml
- PNC 2.1 kg: Low Weight for Age; next PNC +14 days. PNC 3.2 kg normal: no referral/medicine; next PNC +28 days
- Followup boy 6.4 kg / 70 cm: SAM, Amoxicillin 5 ml, refer to CMTC, next +15 days
- Followup boy 7.9 kg / 76 cm: MAM, next in 1 month. Girl 9.4 kg / 78 cm: Normal, no Amoxicillin
- Enrolment: 1.9 kg baby, PNC 5 days after discharge; 2.9 kg baby, PNC on the enrolment date
- 9 Child Offline Reports cards: LBW 2, Congenital 1, 7 months SAM 1, Total SAM 1, Total MAM 2, Currently sick 1, 13 months immunised 1, Died 1, Migrated 1

## Findings in the bundle (for SEWA / the Avni team)

1. **Child enrolment summary rule does not parse** (`const encounters` declared twice). The summary is empty on the phone; the guide shows it empty too. Already noted in sncu.toml for UAT.
2. **PNC and Followup schedule rules need Hermes.** They return `scheduleBuilder.getAll()` outside the block that declares it. This works on the phone (Hermes does not block-scope const/let) but throws in a browser, so web data entry would plan no next visit. The guide runs rules the Hermes way.
3. **"At 13 months children completely immunised"** needs Measles 2, which is due from day 487 (about 16 months). No 13-month-old can count; the card really counts children 16 months and older.
4. **Birth Form** has no form mapping and its eligibility rule returns false.
5. Several rules `console.log` on every run (`zScoresForChild`, `condition12--->`, `condition13--->`): noise in device logs only.
6. Known app issue avni-client#2020: the pre-save summary can render empty on Child Followup on a device. The guide shows decisions on the summary; verify on a phone.

## Not checked

- On a real phone. Hindi and Gujarati guide text is a draft for SEWA Rural review.
- Voice: none (no Sarvam key available).
