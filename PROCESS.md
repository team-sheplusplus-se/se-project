# Our Process

## Choosing a process

| Question | Idea 1: QR-Based Student Attendance Monitoring System | Idea 2: PWD Assistance Management System |
| :---- | :---- | :---- |
| Are requirements fixed and well understood? | No. Main features are proposed, but details like scanning and notifications are not decided. | No. Main features are proposed, but we still need to learn about real programs, rules and forms. |
| Could a failure harm people or break the law? | Yes. It may expose student data or give parents wrong arrival information. | Yes. It may expose disability and health data or cause users to miss benefits. |
| Will requirements change as users try it? | Yes, likely. Scanning, notifications and reports may need changes after testing. | Yes, likely. Navigation, accessibility and request steps may need changes after testing. |
| Can users give us feedback often? | Not confirmed. Our current school is our intended partner, but access to its users is not yet confirmed. Classmates may help test basic functions. | Not confirmed. We have interviewees, but they may not be actual users of the system. Online forms or surveys could help us gather PWD user feedback, but participation and frequent responses are not guaranteed. Classmates may help test basic functions but cannot replace PWD users. |
| Will it run as a live online service? | This is initially intended as a class prototype. However, with sufficient time for further development and enhancements, it is possible to turn it into a fully functional online system. | This is initially intended as a class prototype. However, with sufficient time for further development and enhancements, it is possible to turn it into a fully functional online system. |

## Our decision

We will use: Scrum with DevOps habits, with 2-week sprints.

Why it fits our project: Both ideas have requirements that may change, so short sprints will help us build and improve one part at a time, with small changes that a teammate reviews and tests before merging. Since failures could harm users, we will add checks for privacy and access, attendance accuracy for Idea 1, and accessibility and information accuracy for Idea 2.

## Sprint dates

- Sprint 1: December 10, 2026 to December 24, 2026
- Sprint 2: December 24, 2026 to January 7, 2027
- Sprint 3: January 7, 2027 to January 21, 2027
- Sprint 4: January 21, 2027 to February 4, 2027
- Sprint 5: February 4, 2027 to February 18, 2027
- Sprint 6: February 18, 2027 to March 4, 2027
- Sprint 7: March 4, 2027 to March 18, 2027
- Sprint 8: March 18, 2027 to April 1, 2027

## Risk review

### Idea 1: QR-Based Student Attendance Monitoring System

| Risk (from AI) | Agree / Disagree / Unsure | Our reason |
| :---- | :---- | :---- |
| 1. Privacy and legal: storing minors' personal data without proper consent or protection (RA 10173) | Agree | The system may handle student records, and its description includes children and parents. |
| 2. QR codes can be shared, photographed or copied so a student scans for someone else | Agree | Students may misuse QR codes to record attendance for absent classmates. |
| 3. Parent notifications fail, are delayed, or SMS costs exceed what we can afford | Agree | Notifications can fail or be delayed, and SMS may cost money if we use it. |
| 4. School lacks reliable internet, cameras or devices for scanning | Agree | Poor internet or unavailable devices may prevent students from recording attendance, and we have not checked what our school can provide. |
| 5. Scope creep: five feature areas plus reports are too much for one semester | Agree | Developing all features at once may be difficult given our limited time and resources. |
| 6. Team lacks experience with QR scanning, notifications or the chosen tech stack | Unsure | We have not chosen a tech stack or compared our experience. |
| 7. Uneven workload or members who stop contributing | Agree | This may delay development and affect the quality of the project. |
| 8. No real school to pilot with, so we can't test with real users | Unsure | Our current school is our intended partner, but we have not confirmed a pilot or access to users. |
| **Added by us (AI missed this):** The system may record a student's arrival but cannot confirm whether the student stays inside the school afterward. | Agree | A successful QR scan only confirms that an attendance record was made. It does not guarantee the student's continuous presence on campus. |

**Top 3 risks and how we reduce them**

1. Student privacy and Legal Concern (Risk 1) - Mitigation: Use made-up records while building, and test that users can open only the records they are allowed to see.
2. Scope creep (Risk 5) - Mitigation: Get QR scanning and arrival recording working first, then add other features in order of priority.
3. Shared or copied QR codes (Risk 2) - Mitigation: Have a staff member do the scanning and check that the name shown matches the student.

**Data Privacy Act (RA 10173) check:** Will we collect personal data? 
- Yes, the proposed app is expected to. Data may include student IDs, names, arrival records, parent contacts and login details, which could be used to record attendance and notify parents. Education information, if collected, is sensitive. Real use would need school approval and recorded consent (from a parent or guardian for minors). We suggest limiting data, hashing passwords, restricting access by role (for example, parents see only their child's records), deleting data no longer needed and testing with made-up records only. Data requirements are not final and may change as the project develops.

### Idea 2: PWD Assistance Management System

| Risk (from AI) | Agree / Disagree / Unsure | Our reason |
| :---- | :---- | :---- |
| 1. Collecting sensitive personal data (disability and health information) without strong protection or consent (RA 10173) | Agree | The system may collect sensitive personal information that must be properly protected. |
| 2. The system is not accessible to PWDs (screen readers, contrast, simple navigation) | Agree | Users have different accessibility needs, so the system must be easy for everyone to use. |
| 3. We misunderstand real LGU eligibility rules, programs and forms | Agree | Different LGUs may have different requirements, which could lead to incorrect information. So, we have to confirm this to the LGU. |
| 4. Use of fake IDs or fraudulent registrations | Agree | Users may submit fake identification or falsified information to register and gain access to assistance they are not eligible for. |
| 5. Hard to reach PWDs, caregivers and social workers for interviews and testing | Unsure | We have confirmed interviewees (a PWD organization's president and secretary), but no confirmed PWD users for interviews or testing yet. Availability may also vary during development. |
| 6. Users with poor internet or low digital skills cannot use it | Agree | Intended users may differ in internet access and digital skills. |
| 7. Scope creep: registration, requests, tracking, programs, records and notifications are too much | Agree | Building all of these proposed features fully may be too much for one semester. |
| 8. Weak access control lets unauthorized people view or edit records | Agree | Unauthorized access may expose or alter sensitive user information. |
| **Added by us (AI missed this):** Incorrect or outdated assistance information may cause PWD users to miss available benefits or submit unsuccessful applications. | Agree | Users may rely on the information provided by the system, so inaccurate details could affect their access to assistance. |

**Top 3 risks and how we reduce them**

1. Exposure of sensitive personal information (Risk 1) - Mitigation: Use made-up profiles while building, and test that users can open only the records they are allowed to see.
2. Poor accessibility or Inaccessible system design (Risk 2) - Mitigation: Test each main screen with a free screen reader and check text contrast before marking it Done.
3. Use of fake IDs or fraudulent registrations (Risk 4) - Mitigation: Require valid identification during registration and have authorized personnel verify the submitted information before approving accounts.

**Data Privacy Act (RA 10173) check:** Will we collect personal data? 
- Yes, the proposed app is expected to. Data may include names, contacts, disability information, request details, caregiver details and login details, which could be used to manage requests and send updates. Disability and health information are sensitive. Real use would need LGU authorization and recorded consent, including from a guardian or authorized representative where needed. We suggest limiting data, hashing passwords, restricting access by role (for example, PWDs see only their own records), deleting data no longer needed and testing with made-up records only. Data requirements are not final and may change as the project develops.