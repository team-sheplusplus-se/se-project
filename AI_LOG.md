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
> "Here is a student software project idea: Problem: Persons with disabilities (PWDs) may have difficulty finding, requesting, and accessing the assistance and services available to them. Users: Persons with disabilities, caregivers, social workers, and local government personnel. Main features: PWD registration and profile management; online assistance requests; tracking of request status; information about available programs, benefits, and services; management of PWD assistance records; notifications about request updates. List the 8 biggest risks for a team of 4-5 students building this in one semester. Include technical, people, schedule and legal/privacy risks."

**What the AI Gave Us:**
- Generated 8 risks per idea spanning privacy/legal, technical, people, and schedule concerns (e.g., RA 10173 data protection, QR code sharing, notification failures, accessibility, scope creep, and weak access control), along with starter text for the process comparison answers.

**What We Checked & Changed:**
- Audited all 16 AI-generated risks in `PROCESS.md` and recorded a team decision (`Agree`, `Disagree`, or `Unsure`) and rationale for each.
- Added 1 custom missed risk per idea that the AI overlooked (campus presence verification after arrival scan for Idea 1; outdated benefit information causing missed assistance for Idea 2).
- Selected our own Top 3 risks with concrete mitigations and authored full **RA 10173 (Data Privacy Act)** compliance checks for both ideas.

---