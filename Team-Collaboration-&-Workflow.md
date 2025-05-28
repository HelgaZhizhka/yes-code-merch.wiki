We follow a structured and transparent process to manage our work using [Linear](https://linear.app/) and principles from the [Linear method](https://linear.app/method).
The Linear Method is a modern way to manage product development. It helps teams stay focused on real value instead of busywork. It uses simple processes, short work cycles, small backlogs, and clear tasks. The goal is to move fast, make decisions quickly, and ship results often — without stress or overload. Less bureaucracy, more impact.

### Team Roles
* Team Lead: [Helga Zhyzhka](https://github.com/HelgaZhizhka)
* Mentor / Reviewer: [Siarhei Bautrukevich](https://github.com/bautrukevich)
* Team Members: 

### Workflow Summary
1. Sprint Planning: The team lead creates tasks for the sprint in Linear.
2. Task Assignment: We assign tasks together during a sync call.
3. Estimation: Each developer estimates their tasks. Every member should have at least one 3-point+ task per sprint.
4. Starting Work: Drag the task to In Progress. Manually create a Git branch from develop. Use the naming convention provided in the issue description.
5. Code Review: After creating a PR, the linked Linear issue automatically moves to In Review. Two approvals are required to merge. Merge PRs using the squash method.
6. Done: After merging, the Linear issue will auto-move to Done.

### Team syncs
We will use syncs (check-ins) as a lightweight tool to keep the team aligned.
**Typically:**
* 🔁 Once per day – short daily updates (written)
* 🧭 At the end of each cycle – to review progress, share takeaways, and plan ahead
* 💬 Ad hoc syncs – whenever someone needs help, clarification, or alignment

Each team member writes short updates on what they did, what they’re doing, and blockers if any.
Syncs help us stay connected without long meetings — simple, focused, and valuable.

We aim to keep communication async-friendly, but don’t hesitate to reach out or schedule a call if needed. Consistency and clarity are more important than speed.

Command chat and video channels will be organized on the Discord server.

### Code Review Principles
What to look for:
* Functional Correctness – does the code do what it’s supposed to?
* Readability / Maintainability – can someone else easily understand and maintain this code?
* Performance – not always a priority, but watch for expensive operations (e.g. data processing or unnecessary DOM interaction).
* Error Handling – what happens if something goes wrong?
* Documentation – prefer self-documenting code; avoid magic numbers, name your variables clearly, and use comments only where needed.
* Common Sense – if something feels off or unclear, it’s worth pointing out.

**Review Commenting Guidelines:**
*  Be clear – explain what’s wrong and why.
*  Be productive – offer suggestions, not just critique.
*  Be kind – prefer phrases like
“Consider refactoring this”,
“Could we simplify this?”,
“This might be easier to understand if…”

We use [Conventional Comments](https://conventionalcomments.org/) to keep feedback respectful and constructive.

🎥 Recommended:
[How to Code Review – YouTube](https://www.youtube.com/live/lRtUJFuIyv0?si=KdNpvpy0xuZwvuEj)

[Практики хорошего кода. Часть 1. ](https://helgawebdev.notion.site/1-1a4c30f0dc3180d996bedf8007718673)

[Практики хорошего кода. Часть 2.](https://helgawebdev.notion.site/2-197c30f0dc31807d9e10fbb39fb41ff0)