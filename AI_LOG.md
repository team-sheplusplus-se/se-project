# AI Usage Log

This log documents all AI tools used by **Team She++** throughout the project, along with how outputs were audited, verified, and modified before committing.

---

## 1. Team Entry — Lab 2: Project Risk Review (`PROCESS.md`)

- **Date:** December 11, 2026
- **Tool Used:** Claude (Anthropic)
- **Contributors:** Louise Jeanne de Dios, Angel Julliane Mangubat, Lee Michiko Garcia, Nicole Anne Liwag

**Prompts Used:**
> **Idea 1 (QR-Based Student Attendance Monitoring System):**
> "Here is a student software project idea: Problem: Traditional attendance checking takes time, and parents or guardians may not know whether their child has safely arrived at school. Users: Students, teachers, school administrators, parents, and guardians. Main features: QR code scanning for student attendance; automatic recording of arrival time; notifications to parents or guardians when students arrive; attendance history and reports; student information management. List the 8 biggest risks for a team of 4-5 students building this in one semester. Include technical, people, schedule and legal/privacy risks."

> **Idea 2 (PWD Assistance Management System):**
> "Here is a student software project idea: Problem: Persons with disabilities (PWDs) may have difficulty finding, requesting, and accessing the assistance and services available to them. Users: Persons with disabilities, caregivers, social workers, and local government personnel. Main features: PWD registration and profile management; online assistance requests; tracking of request status; information about available programs, benefits, and services; management of PWD assistance records; notifications about request updates. List the 8 biggest risks for a team of 4 students building this in one semester. Include technical, people, schedule and legal/privacy risks."

**What the AI Gave Us:**
- Generated 8 risks per idea spanning privacy/legal, technical, people, and schedule concerns (e.g., RA 10173 data protection, QR code sharing, notification failures, accessibility, scope creep, and weak access control), along with starter text for the process comparison answers.

**What We Checked & Changed:**
- Audited all 16 AI-generated risks in `PROCESS.md` and recorded a team decision (`Agree`, `Disagree`, or `Unsure`) and rationale for each.
- Added 1 custom missed risk per idea that the AI overlooked (campus presence verification after arrival scan for Idea 1; outdated benefit information causing missed assistance for Idea 2).
- Selected our own Top 3 risks with concrete mitigations and authored full **RA 10173 (Data Privacy Act)** compliance checks for both ideas.

---

## 2. Team Entry — Lab 3: Project Charter & Backlog Breakdown (`CHARTER.md` & GitHub Issues)

- **Date:** December 18, 2026
- **Tool Used:** Gemini (Google)
- **Contributors:** Louise Jeanne de Dios, Angel Julliane Mangubat, Lee Michiko Garcia, Nicole Anne Liwag

**Prompts Used:**
> **Prompt 1 (Project Name & Tagline):** "Here is a student software project idea: Problem: Persons with disabilities (PWDs) may have difficulty finding, requesting, and accessing the assistance and services available to them. Users: Persons with disabilities, caregivers, social workers, and local government personnel. Main features: PWD registration and profile management; online assistance requests; tracking of request status; information about available programs, benefits, and services; management of PWD assistance records; notifications about request updates. Suggest a simple, meaningful, one-word tech-style project name and tagline for this system."

> **Prompt 2 (Part 1: `CHARTER.md`):** "Here is a student software project named Ably: Problem: Persons with disabilities (PWDs) may have difficulty finding, requesting, and accessing the assistance and services available to them. Users: Persons with disabilities, caregivers, social workers, and local government personnel. Main features: PWD registration and profile management; online assistance requests; tracking of request status; information about available programs, benefits, and services; management of PWD assistance records; notifications about request updates. Draft `CHARTER.md` following the attached Lab 3 Part 1 template, with these sections: Vision, Users, MVP Scope, Success Criteria, and Constraints."

> **Prompt 3 (Part 2: Epics & Backlog Items):** "Here is the project charter for Ably, a PWD Assistance Management System for a team of 4-5 students building it in one semester. Using the attached Lab 3 Part 2 instructions, break the MVP scope into 3–5 Epics and at least 12 Backlog Items in priority order. Use the required user story and 'Done when' format for each item. Format the output in plain text suitable for GitHub Issues."

**What the AI Gave Us:**
- Drafted a complete `CHARTER.md` containing a one-sentence vision, target users, in-scope and out-of-scope MVP features, measurable success criteria, and project constraints.
- Produced **4 Epics** (*Member Registration & Profile Management*, *Online Assistance Requests*, *Request Status Tracking*, and *Admin Dashboard & Verification*) and **12+ prioritized Backlog Items**, each with an `Epic: #<number>` reference, a user story, and a testable `Done when:` acceptance criterion.

**What We Checked & Changed:**
- Reviewed `CHARTER.md` against the Lab 3 checkpoint and confirmed it had all **five sections**, at least **4 in-scope features**, at least **3 out-of-scope features**, and at least **2 checkable success criteria**.
- Replaced every bracketed placeholder under **Constraints** with our actual last sprint end date, weekly team hours, and chosen tech stack and hosting, and updated the `*(to confirm)*` tags based on our Sprint 0 findings.
- Created the `epic` label and all **4 Epic issues** in GitHub first, then replaced every `#<Epic number>` placeholder in the 12 Backlog Items with the actual issue numbers.
- Added all Epics and Backlog Items to the Project Board under **Backlog**, verified that each item was small enough to finish in a few days, and had the Product Owner finalize the priority order with the Epics placed at the bottom.

---

## 3. Team Entry — Lab 3, Part 7: AI Estimate Comparison (`ESTIMATES.md`)

- **Date:** December 19, 2026
- **Tool Used:** Gemini (Google)
- **Contributors:** Louise Jeanne de Dios, Angel Julliane Mangubat, Lee Michiko Garcia, Nicole Anne Liwag

**Prompt Used:**
> "Estimate these 12 backlog items (#11–#22) for the Ably PWD Assistance Management System using Fibonacci story points (1, 2, 3, 5, 8, 13), with #13 (view available assistance programs) = 2 points as the reference item. Our stack is HTML, CSS, JavaScript, Supabase (database & auth), Git/GitHub, and Vercel."

**What the AI Gave Us:**
- Provided independent story-point estimates and reasons calibrated to plain HTML/CSS/JS + Supabase for 8 backlog items (`#11`, `#12`, `#14`, `#16`, `#17`, `#18`, `#20`, `#21`), totaling **36 points** (compared to our team's **44 points** on those same 8 items).

**What We Checked & Changed:**
- Compared the AI's estimates against our team's Planning Poker final estimates in `ESTIMATES.md` (55 points total).
- Identified and documented the **3 biggest gaps** (#12 Log in and log out: team 8 vs. AI 5; #18 Attach a supporting document: team 8 vs. AI 5; #20 Validation errors: team 5 vs. AI 3).
- Decided **not to change** any of our team estimates because the gaps came from our experience level, tools, and accessibility needs for PWD users.