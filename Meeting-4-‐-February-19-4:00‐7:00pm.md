# Minutes of meetings:
- Attendees: All members attended meeting online: Jenna, Archana, and Jordan
- Topics Discussed: Review of Milestone 2 requirements and rubric, Confirmation that all required sections need to be included; working front-end, back-end set up, database design package, updated kanban, read me, and wiki blog

# Task Assignments:

Jordan: Add foreign keys, Add constraints & data types, Test SQL scripts locally

Archana:Verify server runs without errors, Update README with setup instructions, Update README with team contribution summary, Add progress entries to Activity Blog

Jenna: Implement edit form UI, Implement delete action UI, Add basic client-side validation, Connect UI flow (even with mock data)

# Progress Updates:
- Milestone 2 has been completed and reviewed by all group members
- All required code and documentation has been finalized and agreed upon

# Design / Architecture Decisions
- The database schema was designed first (ER → relational tables) to ensure the API routes and data models remain consistent with the required entities and relationships.
- Responsibilities were divided by layer (front-end, back-end, database/docs) to minimize merge conflicts and allow parallel development.
- The database schema was created first (ER → relational tables) so API routes and data models would align with defined entities and relationships.
- Work was divided by layer (front-end, back-end, database/documentation) to reduce merge conflicts and enable parallel progress.
- A modular back-end structure was chosen to keep routes, models, and configuration loosely coupled and easier to extend.
- REST-style conventions and consistent request/response formats were agreed on early, allowing the front-end to build against stable contracts, even when using stubs.
- Version control practices emphasized small, focused updates and frequent pulls to maintain alignment across contributors.
- The team integrated components incrementally to verify compatibility between layers and reduce end-stage risk.
- Responsibility for data integrity was placed on the back-end, while the front-end focused on usability and clear feedback.
- Setup and configuration were designed to be reproducible, with the README providing clear steps to run the system.
- Documentation (diagrams, routes, setup instructions) was maintained alongside implementation to ensure accuracy.
# Challenges and Resolutions
- Challenge: Balancing front-end implementation while the back-end was still in early setup.
 Resolution: The team defined expected endpoint structures and data shapes in advance, allowing the UI to move forward using mock data that can later be replaced with live responses.
- Challenge: Ensuring consistent UI decisions while multiple members contributed to the front end.
 Resolution: Shared expectations for layout, naming, and component behavior were discussed during the meeting, and contributors aligned their work before merging.
- Challenge: Determining realistic scope for what could be completed before the milestone deadline.
 Resolution: The group broke remaining work into smaller tasks and created a prioritized plan to guide efforts for the next meeting.
- Challenge: Preventing gaps between planning and execution in a remote environment.
 Resolution: Responsibilities were clearly tied to individuals (Kanban, back-end setup, README, wiki), and progress visibility was maintained through the board.
- Challenge: Starting back-end configuration without blocking other deliverables.
 Resolution: Back-end setup began in parallel with finalized UI work so infrastructure could mature while documentation and integration planning continued.