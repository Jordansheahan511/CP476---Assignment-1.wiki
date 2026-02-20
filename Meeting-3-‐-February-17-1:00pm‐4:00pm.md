# Minutes of meetings:
- Attendees: Jenna, Archana, and Jordan (All members attended meeting online)
- Topics Discussed: Review of Milestone 2 requirements and rubric, Confirmation that all required sections need to be included; working front-end, back-end set up, database design package, updated kanban, read me, and wiki blog

# Task Assignments:

- Jordan Sheahan: Design ER diagram, Define tables & relationships, Write SQL CREATE TABLE statements, Add primary keys
- Archana Jagannathan: Initialize Node.js, Create runnable server entry point, Set up routes/controllers structure, Create placeholder endpoints (stubs)
- Jenna Leung: Set up front-end project structure, Implement main layout/navigation, Implement list/view page UI, Implement create form UI

# Progress Updates:
- Front end UI completed and began back-end set up 
- Discussed database design and how to implement it
- Updated Kanban and wiki
- Constructed a plan of tasks to complete for next meeting in order to complete Milestone 2

# Design / Architecture Decisions
- Continued to follow an architecture that separates presentation, application logic, and data storage (front end, back-end, database). Designed such that the front-end is responsible for user interaction and display, the back-end handles business logic, and the database manages persistent data.
- The front-end will communicate with the back-end through RESTful HTTP endpoints. Since it is still in early development, some views are using mock data, but the interfaces are designed so real database integration can be plugged in without major UI changes
- No structural or technology changes were introduced compared with Milestone 1, and we focused on completing and stabilizing the original design
# Challenges and Resolutions
- Challenge: Making sure the relevant rubric item and submission requirement was being satisfied.
- Resolution: We reviewed the rubric collectively, mapped each deliverable to an owner, and verified completion before marking the milestone/task finished.

- Challenge: Coordinating work across different parts of the stack while everyone worked remotely.
- Resolution: Tasks were clearly assigned, progress was tracked on the Kanban board, and members confirmed integration expectations during check-ins (i.e. meetings)

- Challenge: Making sure documentation was updated to align with implementation (README, wiki, database package).
- Resolution: After code tasks were completed, we went through everything again to ensure instructions, diagrams, and descriptions matched the repository.
- Challenge: Avoiding last-minute integration surprises between front-end and back-end.
- Resolution: We agreed on expected request/response formats early and kept placeholders consistent with those agreements.