# GradPath: Final Design Report
> CS5001 Final Design Report. Tagged commit: `cs5001-final` PENDING

## Table of Contents

1. [Team Names, Advisor, and Project Abstract](#1-team-names-advisor-and-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

### Documents Reference Table

| Document | Link                                                  |
|---|-------------------------------------------------------|
| Requirements Document (v1.6) | [Requirements_Document](./Requirements_Document.md)   |
| Technical Specification (v1.3) | [Technical_Specification](Technical_Specification.md) |
| Test Plan | [Test_Plan](Test_Plan.md)                             |
| Design Notebooks | [notebooks/](notebooks/)                              |

---

## 1. Team Names, Advisor, and Project Abstract

### Team Members

- Abhishek Rautela
- Oriana Hernandez
- Michael McFarland
- Ian Collamer

### Advisor

- Gillian Dauer -Sr. Academic Advisor CEAS

### Project Abstract

GradPath is an academic planning tool that helps UC students generate personalized graduation plans from degree audit and course catalog data. It accounts for prerequisites, transfer credits, major changes, and course availability, helping students make informed decisions and stay on track. Academic advisors can review proposed plans for compliance with program requirements and policies.



## 2. Project Description

### 2.1 Purpose and Scope

Purpose. GradPath is an academic planning tool that helps University of Cincinnati students understand their remaining degree requirements and build a personalized path to graduation, taking into account prerequisites, course availability, and individual academic preferences.

Scope. GradPath covers degree audit upload and analysis, graduation plan generation, prerequisite validation, course scheduling recommendations, transfer credit consideration, and exploration of additional majors or minors. Students can review and modify their generated plans. It does not include course registration, changes to UC's university records, or replacement of academic advising. Generated plans are planning recommendations that an academic advisor must review before any final decisions.


Please refer to [Requirements Document](./Requirements_Document.md), Purpose and Scope. For full information.




## 3. User Stories and Design Diagrams

### 3.1 [User Stories](User_Stories.md)

| Stakeholder | Type | Goal | Source |
|---|---|---|---|
| Undergraduate Students | Primary | Generate a semester-by-semester course plan using a degree audit to be informed about remaining courses and expected graduation term. | US-01 |
| Academic Advisors | Primary | Review student degree plans for policy and prerequisite compliance | US-02 |
| Students Changing Majors | Secondary | Evaluate how a major change affects graduation requirements adn timeline. | US-03 |
| Transfer Students | Secondary | Understand how transfer credits apply toward degree completion | US-04 |
| Students not using GradPath | Hidden | Register for courses without adverse effects from GradPath-generated plans | US-05 |


### 3.2 Design Diagrams

- [D0 Diagram (system architecture](./Design_Diagrams/D0_Diagram.png)
- [D1 Diagram](./Design_Diagrams/D1_Diagram.png)
- [D2 Diagram](./Design_Diagrams/D2_Diagram.jpg)
- [D2 Data Model](./Design_Diagrams/D2_Data_Model.png)

### 3.3 Components and Their Purpose
The GradPath architecture consists of seven major components identified in the D0
design: UC Website, Web Scraper, Data Validator, Backend API, Azure Database,
Course Data, and Scheduler Website. Together these components support the
collection, validation, storage, retrieval, and presentation of course information
required for graduation plan generation.

Course information originates from the UC Website. The Web Scraper retrieves public
catalog data and passes it to the Data Validator, which verifies consistency and
formatting. Validated data is then imported through the Backend API and stored in the
Azure Database. The Course Data component retrieves information from the Backend
API and provides it to the Scheduler Website, where students generate and modify
graduation plans. This flow follows the D0 architecture and supports separation of
responsibilities across system components.

As shown in the D0 diagram, the primary data flow is UC Website → Web Scraper → Data
Validator → Backend API → Azure Database → Course Data → Scheduler Website. This
architecture combines pipeline, client-server, and layered design principles to support
data quality, maintainability, and responsive user interactions.

### 3.5 Linked Documents

- [Requirements Document](./Requirements_Document.md)
- [Technical Specification](./Technical_Specification.md)
- [Test Plan](./Test_Plan.md)

### 3.6 Traceability Matrix
**Note on coverage**. The current Test Plan covers the Must requirements and NFR-03 for the CS-only first release. Rows marked "deferred" are Should or constraint items that the Test Plan lists as out of scope for this cycle; their cases will be added before the full system test. Please refer to the full [Test Plan](Test_Plan.md) for additional information on the out of scope testing during this cycle. 

Traces to Requirements Document v1.6. 
| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
|---|---|---|---|---|
| REQ01 | Allow a student to load a degree audit in PDF format. | D0: Scheduler Website (audit upload module using pdf.js, in-browser) | Designed | TC-011 to TC-013 |
| REQ02 | Extract completed, in-progress, and remaining courses from a valid degree audit. | D0: Scheduler Website (audit parser); I5 (Course Data → Scheduler Website); GET /api/v1/courses/lookup | Designed | TC-021 to TC-023 |
| REQ03 | Generate and display a semester-by-semester graduation plan. | D0: Scheduler Website (plan generator, TanStack Table), Course Data, Backend API, Azure Database; I4, I5, I6; GET /courses, GET /courses/lookup; D2: Course, CourseTerm, RequirementNode | Designed | TC-031 to TC-033 |
| REQ04 | Allow students to add, remove, or move courses in a generated plan. | D0: Scheduler Website (schedule editor using dnd-kit) | Designed | TC-041 to TC-043 |
| REQ08 | Retrieve and maintain current UC course catalog information. | D0: UC Website, Web Scraper, Data Validator, Backend API, Azure Database; I1, I2, I3, I6; POST /imports; D2: Course, CourseTerm, CatalogPage; cron scheduler | Designed | TC-081 to TC-083  |
| NFR01 | Generate a plan within 30 seconds for 95% of valid audit submissions. | D0: Scheduler Website (client-side plan generation, TanStack Query caching); GET /courses/lookup | Designed | TC-111 to TC-113 |
| NFR02 | Process audits locally in the browser; never store them on the server. | D0: Scheduler Website (local pdf.js processing); Backend API (no audit endpoints); D2: no student entities | Designed | TC-121 to TC-123 |
| NFR03 | A first-time user generates a plan in under 10 minutes without assistance. | D0: Scheduler Website (user interface flow) | Planned | TC-131 to TC-133 |
| NFR04 | Successfully process at least 95% of valid audit uploads. | D0: Scheduler Website (audit parser, error handling); I4 (error message) | Planned | TC-141 to TC-143|
| CON03 | Do not permanently store degree audits; no user accounts. | D0: Scheduler Website (local pdf.js processing); D2: schema contains no student data | Designed | TC-121 to TC-123 (via NFR-02) |
| REQ05 | Evaluate the effect of major or minor changes on the plan. | D0: Scheduler Website; GET /majors/{code}; I8 (major maps); D2: RequirementNode, Curriculum (optional) | Planned | Not in Current Test Plan (deferred) |

---
##**Deferred this cycle**
| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
|---|---|---|---|---|
| REQ06 | Evaluate the effect of transfer credit incorporation on the plan. | TO BE REVIEWED: We talked about transfer students not having access to what-if (transfer students only will have access to degree audit after confirming admission) | Planned | Not in current Test Plan (deferred)) |
| REQ07 | Generate a shareable link for an academic advisor to review the plan. | D0: Scheduler Website; I7 (Scheduler Website → Advisor) | Designed | Not in current Test Plan (deferred)|
| NFR05 | Provide accessible interactions, including keyboard-accessible schedule editing. | D0: Scheduler Website (dnd-kit, drag and drop-like functionalities) | Designed | Not in current Test Plan (deferred) |
| CON01 | Use only free or open-source technologies and free-tier cloud resources. | Entire stack: React, Vite, Node.js/Express, Python/BeautifulSoup, cron, Azure SQL free tier | Designed | Not in current Test Plan (deferred) |
| CON02 | Use only publicly available academic information and student-provided audits. | D0: UC Website → Web Scraper (I1); Data Validator; I8 (advisor-provided files) | Designed | Not in current Test Plan (deferred) |
| CON04 | Present GradPath as an advising aid, not a replacement for academic advising. | D0: Scheduler Website (advisor-verification notice in UI); I7 (advisor review link) | Planned |Not in current Test Plan (deferred) |

## 4. Project Tasks and Timeline

- [Tasklist](./Tasklist.md): All tasks required for this project
- [Timeline](./Planning/Timeline.docx): Timeline showing planned completion dates of tasks


## 5. ABET Concerns Essay

- [ABET Concerns Essay](./Ethics_Statement.md): privacy, security, licensing, attribution and AI-use disclosure
- [NOTICE](./NOTICE.md): third-party libraries, datasets, fonts and their licenses



## 6. PPT Slideshow

- [Final Presentation Slides](./Presentation/)



## 7. Self-Assessment Essays
As requested in Assignment 14 description, Team and Self assesments were submitted in canvas instead of committed to the Group repo as it has ratings for our team members. 



## 8. Professional Biographies


- [Abhishek Rautela](./Professional_Biographies/PB_Rautela.md)
- [Oriana Hernandez](./Professional_Biographies/PB_hernandez.md)
- [Michael McFarland](./Professional_Biographies/PB_Mcfarland.md)
- [Ian Collamer](./Professional_Biographies/PB_Collamer.md)



## 9. Budget

 There have been no expenses to date and there have been no donated items.
 
## 10. Appendix

### 10.1 References and Repository Links

- [feature/web-scraper](https://github.com/BearcatCollective/GradPath/tree/feature/web-scraper/src)

### 10.2 Meeting Minutes
- [Meeting Minutes](./Meeting_Minutes.pdf)

### 10.3 Evidence of 45 Hours of Effort per Member

| Member | Total Hours | Design Notebook |
|---|---|---|
| Abhishek Rautela | [46] / 45 | [notebooks/rautela_notebook.md](notebooks/Rautela_notebook.md) |
| Oriana Hernandez | [30 ] / 45 | [notebooks/hernandez_notebook.md](notebooks/Hernandez_notebook.md) |
| Michael McFarland | [ ] / 45 | [notebooks/mcfarland_notebook.md](notebooks/Mcfarland_notebook.md) |
| Ian Collamer | [ ] / 45 | [notebooks/collamer_notebook.md](notebooks/Collamer_notebook.md) |
