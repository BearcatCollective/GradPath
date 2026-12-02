# Design Notebook:

**Project:** GradPath
**Team:** Abhishek Rautela, Oriana Hernandez, Michael McFarland, Ian Collamer
**Advisor**: Gillian Dauer

**Note.** For some weeks we added a section name **Documents first draft** , some weeks have more than one document for submission, and for the design of each, if the first draft (done in class or an informal meeting)  changed a lot from the final comitted repo document we added it to the design notebook to show the evolution of our documents and thought process for submissions and system design.

**Note** Additional information on our meetings and work done can be found in out [Meeting Minutes](../Meeting_Minutes.md)

## Week 1

### What we worked on (Assignment submissions/Design)

On week 1 the team was not built yet, Assignment 1- Professional Biography was completed individually and saved it for when our final team repo was available. 
Each team member wrote a biography in Markdown with contact information, co-op work experience, and type of capstone project they were seeking. 
- We saved the biographies to add to the team repository once it exists. (See section 8 of README.md)

-The team and repository did not exist yet so there was no design work this week. 



### My Entry 

Non-Applicable for this First Assignment, We all did the same for this assignment. Just left the hours worked

- **Hours:** [1]
- **Reconstructed after the fact:** [X] No (written during the week)

---

## Week 2

### What we worked on (Assignment submissions/Design)

- Week 2, we successfully established our Senior Design Team, started to produce Assignment 2- Team Formation and Project Description.
- We established our Team name, description, members and we created our Repository under an organization called Bearcat Collective, with GradPath as the repository.
- We Also created the first entries for the Fall-2026-Senior Design Team Table 1.xlsx

### Documents First Drafts

**First draft of our Project description:** 
> "This project is a course scheduler for University of Cincinnati students. Students can upload their degree audit and automatically receive a graduation plan based on their remaining requirements.
> The program scrapes UC's course catalog to find course prerequisites and which semesters courses are offered. It then uses an algorithm to determine the fastest possible path to graduation.
> Students can also see how their graduation plan would change if they added an additional major or minor. They can manually add, remove, or edit courses in case the information from the degree audit or course catalog is incorrect or outdated.
> The scheduler can also provide additional recommendations for graduating sooner. For example, if a student only needs to take one prerequisite course before taking a required course, the program can identify opportunities to take those courses earlier and potentially shorten the student's time to graduation."

This draft promised the fastest possible path to graduation. Our later design narrowed this to plans that follow the rules (prerequisites, availability, co-op), since the algorithm does not gurantee the shortest path. 

Please see our final [Project Description](../README.md) in our Repository. 

### My Entry

- **What I worked on:** We all brainstormed project ideas and names in person.
- **Decisions I made:** This week, all decision were made as a group fully, because we were starting to figure out how to start the project, and want did we actually want as a group, see if we matched to work together. 
- **Hours:** [1]
- **What was blocking me:** No block
- **Reconstructed after the fact:** [X] No (written during the week)

---

## Week 3

### What we worked on (Assignment submissions/Design)

- Week 3, This week we produced Assignment 3- Advisor Selection and Design Constraints Essay. This assignment was for us to set up our actual space to work on and contraints vs resources we had at hand before any architecture was drawn.  

- ADVISOR: We confirmed with Gillian Dauer that she would serve as our advisor for the full Fall 2026- Spring 2027 project, then recorded her name, department and email in the Senior Design Team Table. (After discussion, we decided Gillian was the best fit as an advisor as our project required high expertise on UC policies , degree requirements and course registration and planning workflows)
- TEAM CONTRACT: All members signed the drafted team contract and the advisor reviewed and approved it. Evidence was submitted to canvas as well. 
- CONSTRAINTS ESSAY: We wrote contraints essay.md with four areas, Economic, Professional, Security and Ethical. Committed it to the repository. The constraints essay fixed several limits our project should folllow until the end like our $0 budget and GradPath being presented as an advising aid only, not a replacement for advisors.

### Documents First Drafts
- **First Draft of Constraints Essay:** 

> Economic
> 
>Economic constraints factor into GradPath because our goal is to complete the project with a budget of $0. Because of this, we plan to use free or open-source tools and the Microsoft Azure free tier for hosting. This creates a trade-off because keeping the project free may limit its storage and processing power, making it harder to support many UC students at once.
>
>Professional
>
>Professional constraints factor into GradPath because creating accurate graduation plans requires knowledge of UC’s degree requirements and advising process. We chose a UC academic advisor as our project advisor because they have experience helping students plan courses and meet graduation requirements. Their guidance will help us determine whether GradPath can access UC’s internal information and which features are realistic for our team to develop.
>
>Security
>
>Security constraints factor into GradPath because students will submit degree audits containing private academic information. GradPath will not require user accounts and will only keep uploaded degree audits temporarily while creating a graduation plan. This reduces the risk of stored student information being exposed, but it also means that returning users may need to upload their degree audits again.
>
>Ethical
>
>Ethical constraints factor into GradPath because UC students may rely on its recommendations when making decisions that affect their graduation plans. GradPath will follow UC’s official prerequisites and course availability while making it clear that the system is an advising aid and not a replacement for an academic advisor. It will also provide multiple plans based on a student’s preferred number of credits, course format, accessibility needs, and target graduation date instead of presenting one plan as the only correct option.
>
Please see our final [Constraints Essay](../Constraints_Essay.md) in our Repository.

### My Entry

- **What I worked on:** This week we established our functional roles in the team, and decided I would be the document owner so I wrote down a team contract template so we could all sign and edit, created our shared drive with each weeks canvas deliverable spots and meeting minutes documents. We also discussed the contraints essay as a group and emails our advisor.
- **Decisions I made:** I chose to be the documentation owner, and we all voted for each decision taken. 
- **Hours:** [2]
- **What was blocking me:** No block
- **Reconstructed after the fact:** [X] No (written during the week)

---

## Week 4

### What we worked on (Assignment submissions/Design)

- Week 4, we produced Assignment 4- User Stories and Use Cases. This assignment we turned stakeholder needs into requirements the team could design and test against. We produced User_Stories.md with three parts;
- Stakeholder map and user stories: We identified primary stakeholders (undergraduate and academic advisors), secondary stakeholders (students changing majors and transfer students), and hidden stakeholders (students not using gradpath and students with accessibility needs). 
- Use Case: We expanded the most complex story, generating a graduation plan from a degree audit (US-01), INTO uc-01 with preconditions, a main flow, alternate flow , exception flow and postcondition. 
- Acceptance criteria: We wrote numbered Given / When / Then criteria for
  the main flow and an exception flow, replacing subjective wording with
  observable conditions.

We used two elicitation techniques, observation and interviews. Both with students and academic advisors, reviewed how each stakeholder's current workflow works before writing any story, so the stories describe real points. 

See our final [User Stories](../User_Stories.md) in our Repository.
### My Entry

- **What I worked on:** After discussing each possible stakeholder we all decided the main primary, secondary and hidden ones and voted to keep them. It was an extensive discussion as we as UC students are also primery stakeholders and have all the student perspective of the workflow for registration and planning for courses. We noticed still we all had different versions of it and wanted to make sure we tackled most possible perspectives of the workflow and how a student would use our system.
- **Hours:** [2]
- **What was blocking me:** No Block
- **Reconstructed after the fact:** [X] No (written during the week)

---

## Week 5

### What we worked on (Assignment submissions/Design)

- Week 5, we produced Assignment 5- High Level System Design (Design D0) 
- During this week we worked on Title, goal statement, and conventions; Block diagram (D0), Component responsibility Table, Interface specification table, Data-flow diagram, architecture pattern and justification and decision log. 
- Our design resulted in a D0 with seven components; UC Website, Web Scraper, Data Validator, Backend API, Azure Database, Course Data, and Scheduler Website. Connected by interfaces I1-I6 following a pipeline, client-server, and layered architecture. 
- Below you will find our main decision Logs for this assignments; recorded a decision, alternatives we considered, and why the chosen option won for our system design. 



### Documents first drafts and decisions (In this case our first D0 Diagram and Our decision Logs for Assignment 5) 

**D0_DiagramDraft**

![D0](./D0_First_Draft.jpg)

**Decisions:** Decision log
### ADR-001


| Field | Entry |
| --- | --- |
| Title | ADR-001: Simplify API call flow between Backend and course data / Scheduler website  |
| Status | Accepted, Week 6.  |
| Context | The backend originally had two API calls; one to course data and one directly to scheduler website. Caused redundancy and syncing issues.  |
| Options considered | 1. Keep both API calls 2. 2. Use a single API call to course data |
| Decision | Option 2. Simplify one call, from course data to the backend API to retrieve validated course information. The scheduler website then feeds from course data instead of making a second call to the API.  |
| Consequences | Simplifies architecture, reduces redundancy, and ensures consistent data.  |
| Owner and Reviewers | Team GradPath |
### ADR-002


| Field | Entry |
| --- | --- |
| Title | ADR-002: Choosing React for the scheduler website |
| Status | Accepted, Week 6.  |
| Context | The team needed to choose a front-end framework for building the scheduler website. It must display course information dynamically, support interactive scheduling features, and remain easy to maintain throughout the semester. The team also needed a solution that fits within the projects hosting and budget constraints.   |
| Options considered | 1. Use plain HTML/CSS/JavaScript without a framework 2. Use React as the main frontend framework3. Use a server-rendered approach (Flask) |
| Decision | 2. The team chose React as the frontend framework for the scheduler website. React supports the needs of our system. Integrates well with the team's existing skills. Fits within the project's budget; do not require additional paid services.  |
| Consequences | Cleaner component structure for displaying course data.Manageable learning curve for teammates unfamiliar with React. Easier future updates and maintenance.  |
| Owner and Reviewers | Team GradPath |
### ADR-003


| Field | Entry |
| --- | --- |
| Title | ADR-003: Choose SQL Database for Data Storage |
| Status | Accepted, Week 6.  |
| Context | The team needed a reliable, budget friendly way to store validated course and curriculum data |
| Options considered | 1.PostgreSQL 2. MongoDB 3. Azure SQL Database |
| Decision | Option 3. Azure database. The team is comfortable with relational schemas. |
| Consequences | Simplifies development; this option fits the budget constraints and team skill set.  |
| Owner and Reviewers | Team GradPath |
### ADR-004


| Field | Entry |
| --- | --- |
| Title | ADR-004: Non persistent user data or Login System |
| Status | Accepted, Week 6.  |
| Context | The team needed to decide whether the scheduler website would store user data across sessions or require login. Adding accounts would increase complexity and introduce security requirements.  |
| Options considered | 1. Implement user accounts and persistent storage2. Use session-only interaction with no saved data |
| Decision | Option 2. The system will not store user information or require login. Each visit is a temporary session, and all data resets when the page is refreshed.  |
| Consequences | Simple architecture and no authentication needed.Users cannot save schedules between sessionsLess of security and privacy risk.  |
| Owner and Reviewers | Team GradPath |

These decisions were finalized in Week 6 after revising the D0 draft below.

See our final D0 in the [Design_Diagrams](../Design_Diagrams/D0_High_Level_Design.pdf) folder.

### My Entry

- **What I worked on:** I worked on the component responsibility table and the goal statement. Also produced the Decision Logs.
- **Decisions I made:** All sections we are individually responsible for, we decide what to include, our team specifically works so that everyone reviews and accepts your documentation before submission. 
- **Hours:** [3]
- **What was blocking me:** I had to wait for previous sections before starting the decision log to make sure i got everything we worked on properly documented. 
- **Reconstructed after the fact:** [X] No (written during the week)

---

## Week 6

### What we worked on (Assignment submissions/Design)

- Week 6, we produced Assignment 6, Detailed system design, Part 1, we opened up D0 components and specified them well enough for a teammate to start building. 
- D1 detailed describe the components ‘Web Scraper’, 'Course Data', and ‘Scheduler Website’, while the following document (D2) will describe components ‘Data Validator’, ‘Backend API’, ‘Azure Database’, and ‘UC Website’.
- For the Data model we defined the entities with cardinality on both ends, and recorded the structural decisions behind them. We chose a relational model because course data is strucutred and linked by prerequisites and terms. The schema holds no student data. 
- For the core algortihm: the graduation plan generator, which places courses by
  prerequisites, availability, and co-op rules. It follows the rules but does
  not promise the shortest plan.
- Build vs reuse and API contract: we build the plan generator and catalog validation, and
  reuse free open-source tools for the rest. four versioned endpoints with inputs, outputs, and errors.
- Technology choices: Azure SQL Database over [PostgreSQL and MongoDB], and
  React over [plain JavaScript and Flask], justified on skills, licensing,
  community, performance, and cost.

See our final [D1 Detailed Design](../Design_Diagrams/D1_Detailed_Design.pdf)
in the Design_Diagrams folder.

### Documents/ Diagrams first drafts (D1 Data Model)

**Data model draft before the final Diagram:**

![D2](./D2_dm_draft.png)

### My Entry

- **What I worked on and Decisions I made:** :** First draft of the D1 data model and the table with a decision and reason why our data model is the way it is; that was then reviewed and updated to better demonstrate our data model by the rest of the team. Worked on technology choices with justification as well. 
- **Hours:** [3]
- **What was blocking me:** No blocks
- **Reconstructed after the fact:**  [X] No (written during the week)

---

## Week 7

### What we worked on (Assignment submissions/Design)

- We prodced Assignment 7 (Detailed System Design, Design D2), closed the design phase. D2 finished every remaining component with a data model, behavior and interfaces and this week's PDF is the consolidated Assignment 4 packet. 
- Designed a tracebility table, every requirement mapped to a design element. 
- We also worked on the finished components, revisiting D0 and updating them. Finished our Edge cases and error handling.Also finished the Design reationale. 

See our final [D2 Detailed Design](../Design_Diagrams/D2_Detailed_Design.pdf)

### My Entry

- **What I worked on:** I was not fully involved in this submission. my teammates took care of the main document and I focused on the repository and documenting our progress. 
- **Decisions I made:** n/a
- **Hours:** [ .5]
- **What was blocking me:** n/a
- **Reconstructed after the fact:** [X] No (written during the week)

---

## Week 8 

### What we worked on (Assignment submissions/Design)

- We worked on the assignment 8 (Task list, milestones, timeline and effort matrix) turned the finished designs D0 to D2) into a plan with owners and dates.

### My Entry

- **What I worked on:**
- **Decisions I made:** 
- **Hours:** [1 ]
- **What was blocking me:** 
- **Reconstructed after the fact:**  [ ] No (written during the week)

---

## Week 9

### What we worked on (Assignment submissions/Design)

- For week 9 we consolidated all our work since week 4 in two formal documents, our requirements document (what the system must do and for whom) and our technical specification document (how it will be built). We committed both to the repository root and requested feedback from our advisor for review. 
- Requirements Document: purpose and scope, stakeholders and user goals,
  glossary, functional and non-functional requirements with MoSCoW priorities
- Technical Specification: architecture summary, interface and endpoint
   tables, technology stack tied to REQ, NFR, and CON IDs, and the
   traceability matrix.
- Advisor Review: we sent both drafts to our advisor and met on 11/20.
- Documents version logs are included in the first page and can be found on our repository under our README.md

See [Requirements Document](../Requirements_Document.md) 

### My Entry

- **What I worked on:** As this was more of a documentation week, we all worked together to complete the technical specifciation and the requirements document was something I focused more, getting all the previous documents to do a summary with the required sections. 
- **Decisions I made:** I requested feedback from our advisor and made sure to add it to our requirements document and documented for future reference. I worked with our advisor on the assumptions and open questions as for some of the open questions she had answers so we explored what other open questions there might be still. 
- **Hours:** [5]
- **What was blocking me:** No blocks
- **Reconstructed after the fact:** [X] No (written during the week)

---

## Week 10

### What we worked on (Assignment submissions/Design)

- week 10, we started our assignment 10, this weeks assignment was not sent on time, we had some set backs on finishing it. 
- Assignment 10 defined how the team will prove the system works before it is built. We wrote test_plan.md, committed it to our repository as well. 
- Scope: This cycle tests the Must requirements. Also we focused on CS students only for this cycle. 
- Out of Scope: Transfer credit is still under review because transfer students get no degree audit until admission and confirmation. Won't items, other majors and third-party libraries are not tested. We also do not test for shorter plan since algortihm 1 only promises plans that follow the rules for UC. 

- See our [Test Plan](../Test_Plan.md)

### My Entry

- **What I worked on:** This week I mostly reviewed the documentation adn we all worked on submitting it. 
- **Decisions I made:** No specific decision was made. 
- **Hours:** [1 ]
- **What was blocking me:** no block
- **Reconstructed after the fact:** [X] No (written during the week)

---

## Week 11

### What we worked on (Assignment submissions/Design)

- We worked on assignment 11 (Ethics and Responsible use statement) applied the professional code of ethics to gradpath's actual design. We wrote Ethics_Statement.md, with each section checked by the owner of the relevant component. 
- This work reinforced the constraints from week 3, shaped the advisor verification notice in the UI. We produced the Privacy, Security, licensing summaries and Attribution list and AI-disclosure.
- Our Constraints essay we revised and updated accordingly. 

See our [Ethics Statement](../Ethics_Statement.md) and our revised [Constraints_Essay](../Constraints_Essay.md).

### My Entry

- **What I worked on:** revised the document, we all signed and declare our AI usages for the ethics statement. 
- **Decisions I made:** 
- **Hours:** [1 ]
- **What was blocking me:** no block
- **Reconstructed after the fact:** [x ] No (written during the week)

---

## Week 12

### What we worked on (Assignment submissions/Design)

- We produced our Assignmet 12 (Slide decks and advisor feedback), a first draft of our final presentation slides were created and we sent them to our advisor for review before submission. 
- Designed the slides following canvas requirements on fonts, titles, format. 
- The deck is a visual summary of work already in the repository, also a similar version of our Requirements Document and technical specification documents combined in a lighter version for presentation. We did redraw D0 for a live audience, that was a change we made but it has the same information as the previous one. 
- We practiced and split the slide sections to match our recording plan and timing. Also designed a plan to present. 
- In the feedback request to our advisor we also requested her to submit the final advisor assessment rubirc with time for our week 14-15 canvas submission, so we don't have a delsayed submission. 

See our [draft deck](../Presentation/)

### Re-drawn D0 Diagram for a live audience

![D0](./D0_redraw.jpg)


### My Entry

- **What I worked on:** Produced the slide deck to work on with the required information, and split the different sections of assignment submission so we all worked on a part. Practiced the live presentation with the slides as well. 
- **Decisions I made:** I
- **Hours:** [ 3]
- **What was blocking me:** 
- **Reconstructed after the fact:** [ ] No (written during the week)

---

## Week 13

### What we worked on (Assignment submissions/Design)

- We produced our Assignment 13 (Team Oral Presentation, Recorded Video, and peer reviews), this was the first checkpoint presentation of the capstone. We revised week 12 draft, were still waiting for our advisor feedback as this assignment feedback request was sent during a time where our advisor was out of office, could not get back to us with feedback before submission time.
- We uploaded the recorded presentation and our final deck to canvas and committed them to our repo.
- We continued preparing for our Oral presentation on November 25th, 2026.

See our [Final Presentation](../Presentation/)

### My Entry

- **What I worked on:** I recorded my slides and made sure they were the time we all accorded. We did the in person presentation on november 25th and I requested feedback from the advisor on our slides as well, also requested for her to give us a final advisor assesment and provided her a rubric for it. 
- **Decisions I made:** All decisions were taken as a group including how to record\format. and the time esch of us would need to talk. 
- **Hours:** [2]
- **What was blocking me:** No blocks
- **Reconstructed after the fact:** [X] No (written during the week)

---

## Week 14

### What we worked on (Assignment submissions/Design)

- We worked on assignment 14 (Design report, design notebook, and team and self assessments), it assembled the semester's work into the final design report (README.md), containing ten official sections and a linked table of contents. 
- The final report (README.md) was produced with all required information, we made sure to have all documentation added to our repo to successfully link it to our README.md plus extra documentation like first drafts, etc to link to our design notebooks. 
- At the start of the semester we decided as a team, that the Documentation lead would maintain the repository and final desing notebook. Once we saw that the notebooks were individual entries, we decided to use the Group design notebook as a base strucutre for each teammate personal notebook with a starting summary of the assingments/ what we worked on as a team (shared responsibility) and a section of the individual work each one of us made (My entry).

See our [README](../README.md) for our final report and our [notebooks folder](./) for our individual design notebooks using this structure. 

### My Entry

- **What I worked on:** As documentation lead I cmade sure the repo had all the files and folders we needed for our final submission. Created the readme and made a general design notebook template for eveyrone on the team, then had sections for each of us to add our own work. I worked mostly on making sure all our work was well documented and ready for a final review. 
- **Decisions I made:** 
- **Hours:** [7 ]
- **What was blocking me:** No blocks
- **Reconstructed after the fact:** [ ] No (written during the week)

---

## Total Hours

**Total hours: [ 33]**

## Summary
During this semester we all worked in the assignments, splitting our parts and discussing main decisions and design options for our system. Besides assignments I focused on documenting eveyrything and took care of most minute meetings. 
note. As we are a group of 4 I believe 33 hours is a reasonable amount of hours to work on the project as we divided the work. 
