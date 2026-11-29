# GradPath: Final Design Report
> CS5001 Final Design Report (Assignment #10). Tagged commit: `cs5001-final`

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

---

## 2. Project Description

### 2.1 Purpose and Scope

Purpose. GradPath is an academic planning tool that helps University of Cincinnati students understand their remaining degree requirements and build a personalized path to graduation, taking into account prerequisites, course availability, and individual academic preferences.

Scope. GradPath covers degree audit upload and analysis, graduation plan generation, prerequisite validation, course scheduling recommendations, transfer credit consideration, and exploration of additional majors or minors. Students can review and modify their generated plans. It does not include course registration, changes to UC's university records, or replacement of academic advising. Generated plans are planning recommendations that an academic advisor must review before any final decisions.


Please refer to [Requirements Document](./Requirements_Document.md), Purpose and Scope. For full information.


---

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
- [D2 Diagram](./Design_Diagrams/D2_Diagram.png)
- [D2 Data Model](./Design_Diagrams/D2_Data_Model.jpg)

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

Traces to Requirements Document v1.6.

---

## 4. Project Tasks and Timeline


---

## 5. ABET Concerns Essay

- [ABET Concerns Essay](./Contraints_Essay.md)

---

## 6. PPT Slideshow

- [Final Presentation Slides]()

---

## 7. Self-Assessment Essays

- [Abhishek Rautela]()
- [Oriana Hernandez]()
- [Michael McFarland]()
- [Ian Collamer]()

---

## 8. Professional Biographies


- [Abhishek Rautela]()
- [Oriana Hernandez]()
- [Michael McFarland]()
- [Ian Collamer]()

---

## 9. Budget

 There have been no expenses to date and there have been no donated items.

---

## 10. Appendix

### 10.1 References

### 10.2 Repository Links

- [demo/v1](URL)
- [feature/web-scraper](URL)

### 10.3 [Meeting Minutes](./Meeting_Minutes.pdf)

### 10.4 Evidence of 45 Hours of Effort per Member

| Member | Total Hours | Design Notebook |
|---|---|---|
| Abhishek Rautela | [ ] / 45 | [notebooks/rautela_notebook.md](notebooks/rautela_notebook.md) |
| Oriana Hernandez | [ ] / 45 | [notebooks/hernandez_notebook.md](notebooks/hernandez_notebook.md) |
| Michael McFarland | [ ] / 45 | [notebooks/mcfarland_notebook.md](notebooks/mcfarland_notebook.md) |
| Ian Collamer | [ ] / 45 | [notebooks/collamer_notebook.md](notebooks/collamer_notebook.md) |
