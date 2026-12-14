# QA results (14 Dec 2026, round 2: the prod app since 12 Dec)

Bundle: the 11 Dec prod export with job 52717 (`sncu-PROD-2026-12-12.zip`) and job 52718 (`sncu-PROD-2026-12-12-sqlite-cards.zip`) on top: 7 forms, 1,137 concepts, 18 cards, 3 dashboards.
Run with `bash tools/qa_all.sh` on `dist/index.html` (single file, about 3.8 MB) in headless Chromium (headless_shell, so 360 px is a real 360 px viewport).

## What changed in the guide

- Home is the prod primary dashboard **Child visits** (PNC / Follow-up visits due and overdue, All children, Completed 5 years in programme). Avni's standard Due / Overdue / Total cards are counted the way the app counts them; a tap opens the form when there is one child.
- **Child Offline Reports** in Nutrition / Health / Exits; **Medicines and RUTF** under More > Dashboards, with its Visit date filter. Card second lines (packets, visits, period) are shown.
- Forms, rules, summary and Gujarati from prod: EDF (laddu) Yes/No and packets on the SAM screen, summary v2 (RUTF / EDF totals, given at each visit), cancel fix (Freshdesk 8834), low-weight PNC grid from discharge (#8297).
- Lessons (12): SAM lesson now gives RUTF and EDF; new **The child summary**; **Cancel a visit** cancels "Child not at home" twice on one day and the visit stays planned; new **Medicines and RUTF** (filter by visit date); dashboard lesson reads Child visits and the three sections.
- Practice data: invented villages (Sundar Block > Sundar PHC > Sundarpur subcenter > 6 villages; the org's real place names are left out of the translations too); a SAM follow-up this month with RUTF 20, EDF 5, Amoxicillin 1; a medicine visit last month; Komal, enrolled 5 years ago.
- Engine fix: seeded answers to questions shown by a computed answer (RUTF / EDF on the SAM screen) are kept.

| Check | Result |
|---|---|
| `selftest`: every lesson completes with "Do it for me" and passes its end check | 12/12, in English, Hindi and Gujarati, at 360x780 and 1366x900 (6 runs) |
| Same, with `?date=` 2027-01-31, 2027-03-01, 2027-07-31, 2027-10-15 | 12/12 each |
| Card number = rows in its list, every card on all 3 dashboards | equal for all 18 |
| Horizontal overflow, JS errors, rule compile failures | none |
| `ruleqa` | 43/43 (below) |
| Staff first names in `dist/index.html` | 0 (make_bundle.py and qa_all.sh check) |
| Network | none: no http(s) in app data, no fetch/XHR |
| Guide strings with Hindi and Gujarati drafts | 335/335 (75 new on 14 Dec, listed in `data/i18n-new-2026-12-14.json`: drafts for SEWA review) |

## ruleqa (expected values read from the rule code)

- PNC danger signs 3.4 kg: Amoxicillin 1.25 ml, no Paracetamol, referral reasons, Jaundice. 4.5 kg with fever: Amoxicillin 2.5 ml + Paracetamol.
- PNC 2.1 kg underweight: Low Weight for Age; next PNC 14 days after SNCU discharge (#8297 grid). PNC 3.2 kg normal: next +28 days.
- Followup 6.4 kg / 70 cm boy: SAM, Amoxicillin 5 ml, CMTC, next +15 days. 7.9 kg / 76 cm: MAM, next in 1 month. 9.4 kg / 78 cm girl: Normal.
- EDF: SAM keeps "EDF (laddu) given?" and packets; EDF No drops the packets question; MAM has no EDF question.
- Summary (Diya): RUTF total 20, EDF total 5, "09-12-2026: RUTF 20, EDF 5, AMOXILINE (bottles) 1".
- Child visits: PNC due 2, PNC overdue 1, Follow-up due 1, Follow-up overdue 1, Completed 5 years 1, All children 9.
- Medicines and RUTF: this month RUTF 1 child "20 packets · Dec 2026", medicines 1; from the 1st of last month to today, medicines 2.
- Cancel "Child not at home": next Followup in 7 days; cancel that one the same day: next in 14 days (not lost).
- Child Offline Reports: Current SAM 1, Total SAM 1, Total MAM 2, 7 months SAM 1, LBW 2, Currently sick 1, Congenital 1, 13 months immunised 1, Died 1, Migrated 1.

## Findings in the bundle (for SEWA / the Avni team)

Fixed in prod on 12 Dec: the Child summary rule now parses; the PNC and Followup schedule rules return inside their block (no longer need Hermes).

1. **"At 13 months children completely immunised"** needs Measles 2, due from day 487 (about 16 months), so it really counts children 16 months and older.
2. **Birth Form** has no form mapping and its eligibility rule returns false.
3. Several rules `console.log` on every run (`zScoresForChild`): noise in device logs only.
4. Known app issue avni-client#2020: the pre-save summary can render empty on Child Followup on a device. The guide shows decisions on the summary; verify on a phone.

## Not checked

- On a real phone. Hindi and Gujarati guide text is a draft for SEWA Rural review.
- Voice: none (no voice clips made).
- The SQLite path of the offline cards: the guide runs the Realm path of the same cards (the counts match on phones per the 12 Dec sqlite_tests.js).
