# What the SNCU guide covers

Source: the SNCU bundle export (UAT), unzipped. Every form, rule, card and translation comes from it.

## In

| Area | How |
|---|---|
| Registration (Individual) | The real Registration form and its rules. No middle name (allowMiddleName false). Address: one real branch of the location tree, Jhagadia > Jhagadia PHC > Limodra subcenter, 6 villages |
| Child enrolment | The real form and rules (age at discharge, weight grade). The enrolment schedule rule plans the first PNC or Followup. The checklist rule builds the vaccine list from the date of birth |
| Child PNC, Child Followup | Every page, skip rule, validation and computed answer. Decision rule output is shown on the summary under **Decisions**, as the phone shows it, and saved on the visit |
| Decisions | Probable Diagnosis, Refer to the hospital for, Treatment, Medicine Suggestion (dose by weight band), Counsel mother |
| Visit scheduling | The PNC, Followup, enrolment and cancellation schedule rules, run on the same entity shapes |
| Vaccination checklist | 27 items, states Due / Overdue / Completed / Expired with their colours; mark given with the Vaccination checklist item form; Undo |
| Cancel visit | Program Encounter Cancellation Form and its schedule rule |
| Exit | Program Exit form; open visits are removed |
| Home (My Dashboard) | The org has no primary custom dashboard, so Home is Avni's My Dashboard: Visit details (Scheduled For, Overdue), Last 24 hours statistics, Registration overview, Vaccination overview |
| Child Offline Reports | The secondary dashboard, as its own bottom tab. All 9 cards run their real query on the practice data |
| Search | Name |
| Languages | Phone: English and Gujarati (the org's gu_IN). Guide text: English, Hindi and Gujarati (Hindi and Gujarati are drafts) |

## Lessons (10)

1. Register a baby (register, enrol; PNC and vaccines planned)
2. PNC visit: all normal
3. PNC visit: danger signs (referral, diagnosis, Amoxicillin dose)
4. Low weight baby (KMC questions, PNC again in 14 days)
5. Followup: SAM child (WHO weight-for-height, CMTC, next in 15 days)
6. Mark a vaccine (BCG)
7. Cancel a visit
8. Exit a child (Permanent Migration)
9. Find a baby (search)
10. Read the dashboard (My Dashboard, Child Offline Reports, Currently sick)

## Practice babies (all invented names)

Meera (normal newborn, PNC due), Janvi (1.9 kg LBW, PNC due), Kavya (PNC overdue, used for danger signs), Hetal (cleft lip, jaundice at last PNC: congenital + currently sick), Rohan (10 months, MAM last month, Followup due), Aarav (14 months, MAM), Diya (7 months, SAM), Tara (18 months, fully immunised, Followup overdue), Nisha (exited: child death), Yash (exited: permanent migration).

## Out

- **Birth Form**: no form mapping and its eligibility rule returns false, so it cannot be filled in the real app either.
- **Voice notes**: no Sarvam key in this environment, so the guide ships without voice. `voice/` keeps the generator scripts.
- Sync, login to a server, media, edit/void flows beyond what the lessons use, approval, the dashboard address filter, other subject types.
- Only one user role (field worker in the Everyone group): that is the only group with privileges.
- The phone's Hindi: the org has no Hindi translations, so the phone stays English when the guide is in Hindi.
