# Design Notebook

**Project:** GradPath\
**Author:** Michael McFarland\
**Team:** Abhishek Rautela, Oriana Hernandez, Michael McFarland, Ian Collamer\
**Advisor:** Gillian Dauer\
**Semester:** Fall 2026

This notebook follows the shared weekly design notebook structure. Team progress is based on the supplied example and Meeting_Minutes.pdf (September 16–November 20, 2026). Informal Discord check-ins also supported coordination throughout the semester. Individual entries are based on available records and my confirmed contributions. Weekly hours reflect my actual work and have been personally confirmed. Planned work is not represented as completed work. See the team Meeting Minutes and repository for supporting documents.

## Week 1

### What we worked on (Assignment submissions/Design)

We individually completed our professional biographies for Assignment 1. The team and repository had not yet been formed.


### The Entry

**What I worked on:** Completed my professional biography, as did each team member.

**Decisions I made:** Not applicable; this was an individual assignment.

**Hours:** [1]

------------------------------------------------------------------------

## Week 2

### What we worked on (Assignment submissions/Design)

We formed our Senior Design team, selected GradPath, created the repository under Bearcat Collective, and began the Senior Design Team Table. Our initial project description focused on finding the fastest graduation path; later designs narrowed this to valid plans.


### Documents First Drafts

First draft of our project description:

"This project is a course scheduler for University of Cincinnati students. Students can upload their degree audit and automatically receive a graduation plan based on their remaining requirements. The program scrapes UC's course catalog to find course prerequisites and which semesters courses are offered. It then uses an algorithm to determine the fastest possible path to graduation. Students can also see how their graduation plan would change if they added an additional major or minor. They can manually add, remove, or edit courses in case the information from the degree audit or course catalog is incorrect or outdated. The scheduler can also provide additional recommendations for graduating sooner. For example, if a student only needs to take one prerequisite course before taking a required course, the program can identify opportunities to take those courses earlier and potentially shorten the student's time to graduation."

This draft promised the fastest possible path to graduation. Our later design narrowed this to plans that follow the rules (prerequisites, availability, co-op), since the algorithm does not gurantee the shortest path.

Please see our final Project Description in our Repository.


### The Entry

**What I worked on:** We all brainstormed project ideas and names in person.

**Decisions I made:** We made all decisions as a group, including the project idea, team name, and how we wanted to work together.

**Hours:** [1]

------------------------------------------------------------------------

## Week 3

### What we worked on (Assignment submissions/Design)

We completed the constraints essay and signed the team contract on September 18, establishing functional roles and discussing advisor availability.

### Documents First Drafts

First Draft of Constraints Essay: Economic

Economic constraints factor into GradPath because our goal is to complete the project with a budget of \$0. Because of this, we plan to use free or open-source tools and the Microsoft Azure free tier for hosting. This creates a trade-off because keeping the project free may limit its storage and processing power, making it harder to support many UC students at once.

Professional

Professional constraints factor into GradPath because creating accurate graduation plans requires knowledge of UC's degree requirements and advising process. We chose a UC academic advisor as our project advisor because they have experience helping students plan courses and meet graduation requirements. Their guidance will help us determine whether GradPath can access UC's internal information and which features are realistic for our team to develop.

Security

Security constraints factor into GradPath because students will submit degree audits containing private academic information. GradPath will not require user accounts and will only keep uploaded degree audits temporarily while creating a graduation plan. This reduces the risk of stored student information being exposed, but it also means that returning users may need to upload their degree audits again.

Ethical

Ethical constraints factor into GradPath because UC students may rely on its recommendations when making decisions that affect their graduation plans. GradPath will follow UC's official prerequisites and course availability while making it clear that the system is an advising aid and not a replacement for an academic advisor. It will also provide multiple plans based on a student's preferred number of credits, course format, accessibility needs, and target graduation date instead of presenting one plan as the only correct option.

Please see our final Constraints Essay in our Repository.


### The Entry

**What I worked on:** We established functional roles, discussed the team contract and constraints essay, and contacted our advisor.

**Decisions I made:** We voted as a group on team roles and project constraints.

**Hours:** [2]

------------------------------------------------------------------------

## Week 4

### What we worked on (Assignment submissions/Design)

We completed user stories and use cases on September 27 after discussing catalog access, inaccurate course availability, and co-op planning with our advisor on September 25. We also discussed advisor controls and planned VM and Apache setup.


### The Entry

**What I worked on:** We discussed primary, secondary, and hidden stakeholders and compared our experiences with course registration and graduation planning.

**Decisions I made:** We discussed and voted on which primary, secondary, and hidden stakeholders to include.

**Hours:** [2]

------------------------------------------------------------------------

## Week 5

### What we worked on (Assignment submissions/Design)

We completed Assignment 5 (D0), including the block diagram, component responsibilities, interfaces, data flow, and architecture decisions. D0 contains seven components: UC Website, Web Scraper, Data Validator, Backend API, Azure Database, Course Data, and Scheduler Website.


### Documents First Drafts and Decisions

*D0 diagram: see the repository; image not included in supplied text.*

*Diagram reference: see repository; image not included in supplied text.*

Decisions: Decision log

#### ADR-001

-   **Title:** ADR-001: Simplify API call flow between Backend and course data / Scheduler website
-   **Status:** Accepted, Week 6.
-   **Context:** The backend originally had two API calls; one to course data and one directly to scheduler website. Caused redundancy and syncing issues.
-   **Options considered:** 1. Keep both API calls 2. 2. Use a single API call to course data
-   **Decision:** Option 2. Simplify one call, from course data to the backend API to retrieve validated course information. The scheduler website then feeds from course data instead of making a second call to the API.
-   **Consequences:** Simplifies architecture, reduces redundancy, and ensures consistent data.
-   **Owner and Reviewers:** Team GradPath

#### ADR-002
-   **Title:** ADR-002: Choosing React for the scheduler website
-   **Status:** Accepted, Week 6.
-   **Context:** The team needed to choose a front-end framework for building the scheduler website. It must display course information dynamically, support interactive scheduling features, and remain easy to maintain throughout the semester. The team also needed a solution that fits within the projects hosting and budget constraints.
-   **Options considered:** 1. Use plain HTML/CSS/JavaScript without a framework 2. Use React as the main frontend framework3. Use a server-rendered approach (Flask)
-   **Decision:** 2. The team chose React as the frontend framework for the scheduler website. React supports the needs of our system. Integrates well with the team's existing skills. Fits within the project's budget; do not require additional paid services.
-   **Consequences:** Cleaner component structure for displaying course data.Manageable learning curve for teammates unfamiliar with React. Easier future updates and maintenance.
-   **Owner and Reviewers:** Team GradPath

#### ADR-003
-   **Title:** ADR-003: Choose SQL Database for Data Storage
-   **Status:** Accepted, Week 6.
-   **Context:** The team needed a reliable, budget friendly way to store validated course and curriculum data
-   **Options considered:** 1.PostgreSQL 2. MongoDB 3. Azure SQL Database
-   **Decision:** Option 3. Azure database. The team is comfortable with relational schemas.
-   **Consequences:** Simplifies development; this option fits the budget constraints and team skill set.
-   **Owner and Reviewers:** Team GradPath

#### ADR-004
-   **Title:** ADR-004: Non persistent user data or Login System
-   **Status:** Accepted, Week 6.
-   **Context:** The team needed to decide whether the scheduler website would store user data across sessions or require login. Adding accounts would increase complexity and introduce security requirements.
-   **Options considered:** 1. Implement user accounts and persistent storage2. Use session-only interaction with no saved data
-   **Decision:** Option 2. The system will not store user information or require login. Each visit is a temporary session, and all data resets when the page is refreshed.
-   **Consequences:** Simple architecture and no authentication needed.Users cannot save schedules between sessionsLess of security and privacy risk.
-   **Owner and Reviewers:** Team GradPath

These decisions were finalized in Week 6 after revising the D0 draft below.

See our final D0 in the Design_Diagrams folder.


### The Entry

**What I worked on:** We divided the D0 assignment, discussed architecture decisions, and reviewed each other’s sections.

**Decisions I made:** We each decided what to include in our assigned sections, then reviewed and approved the documentation as a team.

**Hours:** [2]

------------------------------------------------------------------------

## Week 6

### What we worked on (Assignment submissions/Design)

We completed Assignment 6 (D1), detailing the Web Scraper, Course Data, and Scheduler Website. We defined the relational data model, graduation planning algorithm, API contract, and technology choices.


### Documents/ Diagrams first drafts (D1 Data Model)

Data model draft before the final Diagram:

*Diagram reference: see repository; image not included in supplied text.*


### The Entry

**What I worked on:** We divided the D1 design sections and reviewed how the components worked together. I also worked on Data Validator and Backend API design.

**Decisions I made:** We agreed as a team on the relational data model, technology choices, and component interfaces. I also explored validation checks and versioned endpoints.

**Hours:** [2]

------------------------------------------------------------------------

## Week 7

### What we worked on (Assignment submissions/Design)

We completed Assignment 7 (D2), detailing the Data Validator, Backend API, Azure Database, and UC Website. We updated D0, mapped requirements to design elements, and documented error handling and design rationale.


### The Entry

**What I worked on:** I worked with the team to complete the D2 design.

**Decisions I made:** No individual decisions made.

**Hours:** [1]

------------------------------------------------------------------------

## Week 8

### What we worked on (Assignment submissions/Design)

We created the task list, milestones, timeline, and effort matrix, assigning owners and dates to the planned work.


### The Entry

**What I worked on:** Worked on tasks, milestones, and the effort matrix. Assigned T3, T4, T14–T16.

**Decisions I made:** I proposed an equal effort allocation of 25% per teammate, based on 2.5 hours per week for 27 weeks (67.5 planned hours each).

**Hours:** [3]

------------------------------------------------------------------------

## Week 9

### What we worked on (Assignment submissions/Design)

We consolidated our requirements and technical specification documents, including MoSCoW priorities, interfaces, and traceability. Advisor feedback on November 17 and 20 clarified transfer credits, major maps, and co-op requirements.


### The Entry

**What I worked on:** We worked together to complete the technical specification and consolidate our previous design work.

**Decisions I made:** We worked together to consolidate the technical specification. Advisor feedback guided the team’s revisions to the requirements.

**Hours:** [4]

------------------------------------------------------------------------

## Week 10

### What we worked on (Assignment submissions/Design)

We developed the test plan for the Must requirements, focusing on Computer Science students and valid graduation plans. Submission was delayed.


### The Entry

**What I worked on:** We worked together on completing and submitting the test plan. My assigned responsibilities included validator, scheduling, plan checking, What-If, and end-to-end tests.

**Decisions I made:** No specific individual decision was documented. The team focused testing on the Must requirements and Computer Science students.

**Hours:** [1]

------------------------------------------------------------------------

## Week 11

### What we worked on (Assignment submissions/Design)

We completed the ethics statement and updated the constraints essay to address privacy, security, licensing, attribution, and responsible AI use.


### The Entry

**What I worked on:** I reviewed the ethics statement with the team, discussed AI usage disclosures, and signed off on the statement.

**Decisions I made:** No individual decisions made.

**Hours:** [1]

------------------------------------------------------------------------

## Week 12

### What we worked on (Assignment submissions/Design)

On November 18, we divided presentation responsibilities, assigned speakers, and set a recording deadline. We drafted the slides and simplified D0 for a live audience.


### The Entry

**What I worked on:** We divided presentation responsibilities and practiced our assigned slides. I created the recording plan and slide timings.

**Decisions I made:** We decided together on speaker assignments and recording deadlines. I organized the slide timings and recording plan.

**Hours:** [3]

------------------------------------------------------------------------

## Week 13

### What we worked on (Assignment submissions/Design)

We prepared the recorded presentation and final deck, following the agreed speaking assignments and recording plan, and prepared for the November 25 oral presentation.


### The Entry

**What I worked on:** We prepared our assigned slides for recording and the November 25 oral presentation. I prepared my three slides for a 104-second presentation.

**Decisions I made:** We made decisions as a group on the recording format and how much time each teammate would present.

**Hours:** [2]

------------------------------------------------------------------------

## Week 14

### What we worked on (Assignment submissions/Design)

We assembled the final design report, organized repository documentation, and prepared individual design notebooks and assessments.


### The Entry

**What I worked on:** We worked toward completing the final design report and individual notebooks. I prepared my notebook and updated my biography.

**Decisions I made:** We agreed as a team to use the shared design notebook structure with individual weekly entries.

**Hours:** [4]

------------------------------------------------------------------------

## Total Hours

**Total hours:** [29]

**Planned project effort:** 67.5 hours (25% of 270 team hours). This is a planning estimate, not a record of actual hours.

## Summary

My role on GradPath is focused on testing, including unit and integration testing, alongside Data Validator and Backend API design work. My assigned tasks include T3 (Data Validator), T4 (logging/configuration), T14 (validator tests), T15 (scheduling tests and plan checking), and T16 (What-If and end-to-end testing). I also documented the September 27 meeting, contributed to project planning, and prepared the presentation recording plan and slide timings. The next phase will focus on implementing and verifying the system against its requirements.
