# Project Charter: Ably (PWD Assistance Management System)
 
## Vision
For Persons with Disabilities (PWDs) and local assistance staff who struggle with slow paper-based applications and unclear aid updates, Ably is a web-based assistance management system that simplifies registration, online aid requests, and real-time status tracking. Unlike manual walk-in forms and physical logbooks, it provides an accessible, centralized portal where members can submit and track requests without repeated trips to the office.
 
## Users
- Persons with Disabilities (PWDs) or their authorized guardians/family members requesting local government or community assistance (to confirm)
- Local PWD organization or LGU staff/administrators who verify records, review requests, and update aid release statuses (to confirm)
 
## MVP scope
In scope:
- PWD member registration and profile management (including PWD ID details) (to confirm)
- Online assistance request submission (e.g., medical, educational, or financial aid) (to confirm)
- Real-time request status tracking (Pending, Under Review, Approved, Rejected, Released) (to confirm)
- Admin dashboard to view, verify, approve/reject requests, and update member records (to confirm)
- Accessible UI following basic WCAG readability and navigation standards (to confirm)
 
Out of scope (for now):
- Automated SMS, email, or push notification alerts (status updates are viewed inside the portal)
- Native mobile apps for iOS/Android (web-only and mobile-responsive for MVP)
- Direct online cash disbursement or e-wallet/bank payout integrations
- AI-based document or PWD ID authenticity verification
 
## Success criteria
- At least 5 test users (PWDs or representatives) successfully register and submit an assistance request without needing step-by-step guidance.
- An admin user can review a submitted request, update its status, and have that change reflect on the user's tracking page in under 2 minutes.
- All core pages display cleanly with no broken layouts or overlapping text on both laptop and mobile screens. 
 
## Constraints
- Deadline: April 1, 2027 (end of Sprint 8)
- Team: 4 members (Louise Jeanne de Dios, Angel Julliane Mangubat, Lee Michiko Garcia, Nicole Anne Liwag), about 5 to 8 hours per week each
- Tools: HTML, CSS, JavaScript, Supabase (database & auth), Git/GitHub, and Vercel (hosting)