Kanban Workflow Agreement

To make work on the Kanban board more clear and transparent, we suggest using the following columns:

1. Backlog

📌 “Ideas and tasks for the future.”

All tasks that are not yet planned.
This is the pool of potential work.

Owner: usually PM/BA, sometimes Tech Lead.

2. Todo

📌 “Planned to start soon.”

The task has been selected from the Backlog and is ready to start (has description & acceptance criteria).
This is a signal to devs that the task can be picked up.

Owner: PM → Dev.

3. Reopened

📌 “Returned for rework.”

Used when a feature was already in QA or even released, but bugs were found and it needs to be reopened.
Provides transparency that this is not a new task, but a returned one.

Owner: QA or PM.

4. In Progress

📌 “Currently being worked on by a developer.”

All active tasks being developed.

Owner: Dev.

5. Blocked

📌 “Cannot move forward due to a blocker.”

Examples: waiting for an API from another team, missing access, unclear requirements.

Owner: Dev / QA / PM (whoever hits the blocker).

6. Ready for Testing

📌 “Task completed by dev, code reviewed, deployed to staging.”

This is the trigger for QA to start testing.

Owner: Dev (after code review).

7. In Testing

📌 “QA is testing the feature.”

Tasks currently under QA verification.

Owner: QA.

8. Ready for Production

📌 “QA has verified, all OK, ready to release.”

Final green zone before production.

Owner: QA.

9. Done

📌 “Feature is live in production + verified with smoke test.”

Final stage of a successfully completed task.

Owner: QA / PM.

10. Closed – Won’t Do

📌 “Task closed as not to be implemented.”

Reasons: deprioritized, duplicate, technically impossible, or canceled.

Owner: PM.