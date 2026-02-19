# Minutes of meetings:
- Attendees: Jenna, Archana, and Jordan (All members attended meeting online)
- Topics Discussed: Review of Milestone 2 requirements and rubric, Confirmation that all required sections need to be included; working front-end, back-end set up, database design package, updated kanban, read me, and wiki blog

# Task Assignments:

Jordan: front end implementation, wiki blog

Archana: updated Kanban, back-end set up

Jenna: database design, read me

# Progress Updates:
- Front end UI completed and began back-end set up 
- Discussed database design and how to implement it
- Updated Kanban and wiki
- Constructed a plan of tasks to complete for next meeting in order to complete Milestone 2

# Design / Architecture Decisions
- The system continues to follow a three-tier architecture separating presentation, application logic, and data storage. The front-end is responsible for user interaction and display, the back-end handles routing and business logic, and the database manages persistent data.
- The front-end will communicate with the back-end through RESTful HTTP endpoints. During early development, some views may use mock data, but the interfaces are designed so real database integration can be plugged in without major UI refactoring.
- No structural or technology changes were introduced compared with Milestone 1; the team focused on completing and stabilizing the originally approved design.
# Challenges and Resolutions
- Challenge: Making sure the relevant rubric item and submission requirement was being satisfied.
 Resolution: The group reviewed the rubric collectively, mapped each deliverable to an owner, and verified completion before marking the milestone finished.
- Challenge: Coordinating work across different parts of the stack while everyone worked remotely.
 Resolution: Tasks were clearly assigned, progress was tracked on the Kanban board, and members confirmed integration expectations during check-ins.
- Challenge: Keeping documentation aligned with the evolving implementation (README, wiki, database package).
- Resolution: After code tasks were completed, documentation owners performed a final pass to ensure instructions, diagrams, and descriptions matched the repository.

- Challenge: Avoiding last-minute integration surprises between front-end and back-end.
- Resolution: The team agreed on expected request/response formats early and kept placeholder/stub routes consistent with those agreements.