# Team She++

## Working Agreement
* **Product Owner (Sprint 1):** Louise Jeanne de Dios
* **Scrum Master (Sprint 1):** Angel Julliane Mangubat
* **Developers (Sprint 1):** Nicole Anne Liwag, Lee Michiko Garcia

| Question | Our answer |
|----------|-----------|
| Where do we talk? | Our **Messenger group chat** for quick daily coordination and updates; **GitHub Issues** for task tracking, file comments, and formal decisions. |
| When do we meet? | Asynchronous check-ins in the afternoon and evening on Messenger; **in-person Sprint Planning, Review, and Retrospective** every **Thursday** during Software Engineering lab class. |
| How fast do we reply? | Within **1 hour** on Messenger during active hours (afternoons and evenings), and within **12 hours** on GitHub Issues. |
| How do we decide? | Open discussion followed by a **majority vote** among all 4 members. If a priority vote ties, the current sprint's **Product Owner** breaks the tie. |
| What if someone can't finish a task? | Notify the **Scrum Master** and team in Messenger at least **2 to 3 days before the sprint deadline** so we can break down the task, pair up, or adjust scope early. |
| What if someone stops contributing? | The Scrum Master and team reach out directly in Messenger first to check for blockers or workload issues; if there is still no response or progress, we escalate to our instructor. |

## Definition of Done
- [ ] Meets all acceptance criteria written in the GitHub issue
- [ ] Code or documentation reviewed and approved by at least one teammate before merging from `Review` to `Done`
- [ ] Runs cleanly with no console, build, or breaking errors
- [ ] No passwords, tokens, or sensitive personal data committed in the repository
- [ ] Relevant documentation (`README.md`, `PROCESS.md`, or `INTERVIEW.md`) updated if anything changed
- [ ] Any AI assistance used is recorded in `AI_LOG.md`

## Team Reflection
1. **Hardest Agile value from the Manifesto:** Customer collaboration over contract negotiation will be the hardest for our team. Although we have confirmed interviewees from a PWD organization, they may not be actual users of the system, and their availability may vary. We will need to find ways to gather feedback from actual PWD users throughout development, such as through online forms or surveys, even though frequent responses are not guaranteed.
2. **Risk the AI got wrong or exaggerated:** The AI exaggerated the risk that our team lacks experience with QR scanning and notifications, as well as the idea that PWDs and social workers are too hard to reach. As CS students, QR scanning and basic alerts are already familiar concepts since they are widely used—the real challenge is connecting the QR scan properly to our database. In addition, since we already have connections to a local PWD organization, scheduling interviews and user testing is much more manageable than the AI assumes.
3. **How the Scrum Master handles a task stuck in In Progress:** If a task stays stuck in In Progress for over two days, the Scrum Master will check in with the assignee to find out what is blocking them. From there, the Scrum Master will help break the task into smaller steps, pair them with a teammate for help, or ask the Product Owner to adjust priorities so we stay on schedule.

## Planning Reflection

1. **Least sure estimate:** We are least sure about "PWD member can attach a supporting document to a request." None of us has built file upload and storage before, so we don't know how much work file type checks, size limits and secure storage will take. We also don't know yet whether our free hosting allows file storage, so the real effort could be higher than our estimate.

2. **Risk that worries us most:** Risk #1, collecting sensitive disability and personal data without proper consent or protection under RA 10173, worries us most because our users are a vulnerable group. Its owner will add a consent checkbox to the registration design this sprint, list the exact data fields we collect and why we need each one, and add a privacy item to our Definition of Done. The team will also use dummy data only, never real PWD IDs, for testing.

3. **If Sprint 1 falls behind:** We will first drop the lowest-priority item that isn't needed for the Sprint Goal, such as the extra item we added after login and registration, and move it back to Backlog. Our Product Owner will decide this at the Daily Scrum, and we will keep registration and login because everything else depends on them. After the sprint we will re-estimate our remaining items using our real velocity.
