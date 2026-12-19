# Risk Register
Replace Member A to D with real names (find and replace).
 
| # | Risk | Type | L | I | Score | Response | Owner | Warning sign |
|---|------|------|---|---|-------|----------|-------|--------------|
| 1 | Sensitive disability and personal data collected without consent or proper protection (RA 10173) | Legal/Privacy | 3 | 3 | 9 | Mitigate: add a consent checkbox at registration, collect only needed fields, add privacy items to our DoD | Member C | A feature asks for data we can't justify, or real data appears in test files |
| 2 | Uploaded PWD IDs and medical documents stored insecurely or visible to the wrong users | Legal/Privacy | 2 | 3 | 6 | Mitigate: store files outside public folders, check ownership before download, test with dummy files only | Member D | Document links open without logging in |
| 3 | A member can see another member's requests, or reach admin pages | Technical | 2 | 3 | 6 | Mitigate: role checks on every protected route and a test for each role | Member B | A test user sees data that isn't theirs |
| 4 | UI fails basic accessibility (keyboard, contrast, readable text) | Technical | 2 | 3 | 6 | Mitigate: run a contrast and keyboard check each sprint | Member A | A page can't be used with only the keyboard |
| 5 | File upload bugs or hosting limits break document attachment | Technical | 2 | 2 | 4 | Mitigate: build a small upload test early in Sprint 2 and set a file size limit | Member D | Uploads fail on the hosted app but work locally |
| 6 | Bus factor: only one person understands login and database setup | People | 2 | 3 | 6 | Mitigate: pair on the first auth items and write setup steps in the README | Member B | Only one name appears on auth commits or reviews |
| 7 | Uneven contribution or exams reduce a member's time | People | 2 | 2 | 4 | Mitigate: note capacity at each planning and raise blockers at Daily Scrum | Member A | A card sits in In Progress over 3 days with no update |
| 8 | Scope creep or underestimation, since we have no velocity yet | Schedule | 3 | 2 | 6 | Mitigate: keep Sprint 1 small and keep the out-of-scope list firm | Member A | More than half the sprint items still in To Do at mid-sprint |
| 9 | Can't reach real PWDs, caregivers or LGU staff for interviews and testing | Schedule | 2 | 3 | 6 | Mitigate: ask for 2 or 3 contacts now and keep guardians or staff as a backup | Member C | No interview confirmed by the first week of Sprint 1 |
| 10 | Holiday break and other deadlines cut Sprint 1 time | Schedule | 3 | 2 | 6 | Accept: plan fewer points and mark break days on the board | Member B | Several members unavailable on the same days |
 

