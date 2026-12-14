# What the SNCU guide covers

Source: the SNCU prod bundle as it is since 12 Dec 2026 (11 Dec prod export + jobs 52717 and 52718). Every form, rule, card, dashboard and translation comes from it.

## In

| Area | How |
|---|---|
| Registration (Individual) | The real Registration form and its rules. No middle name (allowMiddleName false). Address: invented places at SNCU's levels (Block > PHC > Subcenter > 6 villages) |
| Child enrolment | The real form and rules. The enrolment schedule rule plans the first PNC or Followup. The checklist rule builds the vaccine list from the date of birth |
| Child PNC, Child Followup | Every page, skip rule, validation and computed answer, including EDF (laddu) Yes/No and packets on the SAM screen. Decisions are shown on the summary under **Decisions** and saved on the visit |
| Decisions | Probable Diagnosis, Refer to the hospital for, Treatment, Medicine Suggestion (dose by weight band), Counsel mother |
| Child summary | The prod summary rule: MUAC, weight, nutrition status, RUTF / EDF totals, given at each visit |
| Visit scheduling | The PNC, Followup, enrolment and cancellation schedule rules (with the 12 Dec cancel fix) |
| Vaccination checklist | 27 items, Due / Overdue / Completed / Expired with their colours; mark given; Undo |
| Cancel visit, Exit | Program Encounter Cancellation Form and its schedule rule; Program Exit form, open visits removed |
| Home: **Child visits** | The primary dashboard: PNC / Follow-up visits due and overdue (standard cards; one child opens the form, more show the list), All children (not exited), Completed 5 years in programme; Location filter |
| **Child Offline Reports** | The secondary dashboard as its own bottom tab: Nutrition / Health / Exits, Visit date filter |
| **Medicines and RUTF** | More > Dashboards: Children given RUTF (children, packets, period) and Children given medicines; Visit date filter, no date = this month |
| Search | Name |
| Languages | Phone: English and Gujarati (the org's gu_IN). Guide text: English, Hindi and Gujarati (Hindi and Gujarati are drafts) |

## Lessons (12)

1. Register a baby
2. PNC visit: all normal (PNC visits due)
3. PNC visit: danger signs (PNC visits overdue: the form opens)
4. Low weight baby (KMC; PNC every 2 weeks from discharge)
5. Followup: SAM child (RUTF, EDF (laddu), CMTC, next in 15 days)
6. The child summary (RUTF / EDF totals, given at each visit)
7. Mark a vaccine (BCG)
8. Cancel a visit (Child not at home twice on one day: the visit stays planned)
9. Exit a child (Permanent Migration)
10. Find a baby (search)
11. Read the dashboard (Child visits; Child Offline Reports sections; Currently sick)
12. Medicines and RUTF (Visit date filter)

## Practice babies (all invented)

Meera (normal newborn, PNC due), Janvi (1.9 kg LBW, PNC due), Kavya (PNC overdue), Hetal (cleft lip, jaundice: congenital + currently sick), Rohan (10 months, MAM, iron given last month, Followup due), Aarav (14 months, MAM), Diya (7 months, SAM, RUTF / EDF / Amoxicillin this month), Tara (18 months, fully immunised, Followup overdue), Komal (enrolled 5 years ago), Nisha (exited: child death), Yash (exited: permanent migration).

## Out

- **Birth Form**: no form mapping and its eligibility rule returns false, so it cannot be filled in the real app either.
- Voice: no voice clips.
- Sync, login to a server, media, approval, other subject types; the offline cards' SQLite path (the guide runs their Realm path).
- Only one user role (field worker in the Everyone group): that is the only group with privileges.
- The phone's Hindi: the org has no Hindi translations, so the phone stays English when the guide is in Hindi.
