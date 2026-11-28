# Technical Specification

**Project:** GradPath
**Version:** 1.3
**Date:** 11/07/2026
**Authors:** Abhishek Rautela, Oriana Hernandez, Michael McFarland, Ian Collamer

## Version and Change Log

| Version | Date | Change |
|---|---|---|
| 1.0 | 11/03/2026 | Initial draft of Technical specification document created |
| 1.1 | 11/14/2026 | Interfaces and Data Formats update |
| 1.2 | 11/15/2026 | Technology Stack Initial draft |
| 1.3 | 11/19/2026 | Technology stack completion and Interface/Data format update |

Throughout the document, please refer to the following diagrams and data model as required, the diagrams are linked in the document as well:

- [D0_Diagram](./Design_Diagrams/D0_Diagram.png)
- [D1_Diagram](./Design_Diagrams/D1_Diagram.png)
- [D2_Diagram](./Design_Diagrams/D2_Diagram.png)
- [D2_Data_Model](./Design_Diagrams/D2_Data_Model.png)

Terms used in this document, including component and role names, are defined in the Glossary of the Requirements Document, v1.5.

## Architecture Summary

The GradPath architecture consists of seven major components identified in the D0 design: UC Website, Web Scraper, Data Validator, Backend API, Azure Database, Course Data, and Scheduler Website. Together these components support the collection, validation, storage, retrieval, and presentation of course information required for graduation plan generation.

Course information originates from the UC Website. The Web Scraper retrieves public catalog data and passes it to the Data Validator, which verifies consistency and formatting. Validated data is then imported through the Backend API and stored in the Azure Database. The Course Data component retrieves information from the Backend API and provides it to the Scheduler Website, where students generate and modify graduation plans. This flow follows the D0 architecture and supports separation of responsibilities across system components.

As shown in the [D0_Diagram](./Design_Diagrams/D0_Diagram.png), the primary data flow is UC Website → Web Scraper → Data Validator → Backend API → Azure Database → Course Data → Scheduler Website. This architecture combines pipeline, client-server, and layered design principles to support data quality, maintainability, and responsive user interactions.

## Interfaces and Data Formats

### Interface Specification Table and Data Formats

This is the D0 interface table with updates. I1 now uses GET and POST, I5 now gets its data from GET /courses/lookup, and I7 and I8 are new. I8 is a load script the team runs with the database login from the config file, so it does not go through the API.

| ID | Connection | Inputs | Outputs | Format | Protocol | On error | Handled by |
|---|---|---|---|---|---|---|---|
| I1 | UC Website -> Web Scraper | Catalog page request | Catalog page | HTML | HTTPS GET, POST | Retry, then skip page and log | Web Scraper |
| I2 | Web Scraper -> Data Validator | Scraped course data | Validated course data | JSON | Function call | Reject bad record and log | Data Validator |
| I3 | Data Validator -> Backend API | Validated course data | Import status | JSON | HTTPS POST | Retry, then save for next run | Data Validator |
| I4 | Backend API -> Course Data | Course list request (sent by Course Data) | Course data (returned by the API) | JSON | HTTPS GET | Show error message | Course Data |
| I5 | Course Data -> Scheduler Website | Course IDs | Course records | JS objects | In-browser call (data from GET /courses/lookup) | Re-fetch courses | Scheduler Website |
| I6 | Backend API -> Azure DB | Course data query | Table rows | SQL | Azure SQL connection | Return 503 to client | Backend API |
| I7 | Scheduler Website -> Advisor (new) | Audit data, settings, edits, date, versions | Share link | Link | HTTPS | Show broken link error | Scheduler Website |
| I8 | Advisor files -> Azure DB (new) | Co-op rules, major maps | Table rows | CSV | Load script | Reject bad rows and log | Team |

### Endpoint Table

| Endpoint | Method | Inputs | Outputs | Errors |
|---|---|---|---|---|
| /api/v1/courses | GET | page int, optional, 1-999; pageSize int, optional, 30-100 | Course_Data | 400 COULD_NOT_PROCESS, 503 DB_UNAVAILABLE |
| /api/v1/courses/lookup | GET | data [string], required, 1-999 | Course_Data | 400 COULD_NOT_PROCESS, 400 RESULT_NOT_FOUND |
| /api/v1/majors/{code} | GET | code string, required | Co-op rules and major map (if any) | 404 MAJOR_NOT_FOUND |
| /api/v1 imports | POST | API key, required; course list, required | Number of courses imported | 401 NOT_ALLOWED, 409 ALREADY_IMPORTED |

### Example Message Payload

```json
{
"courses": [
{
"courseCode": "CS 3003",
"title": "Programming Languages",
"credits": 3,
"prerequisites": ["CS 2028C"],
"termsOffered": ["Fall", "Spring"]
}
]
}
```

### Example JSON response

Request: `GET /api/v1/courses/data=CS6037&data=CS6038`

Response:

```
{
Course_Data: [
{
'ID': 'CS6037',
'Title': 'Machine Learning',
'Semesters': ['Spring', 'Fall'],
}
```

## Database Schema

The GradPath database follows a relational model and stores course catalog information, scrape history, co-op rules, and optional curriculum data. Student degree audits and graduation plans are not stored in order to satisfy privacy requirements. Detailed entity relationships are provided in the [D2_Data_Model](./Design_Diagrams/D0_D2_Data_Model.png).

### Primary Entities

- Course
- CourseTerm
- RequirementNode
- CatalogPage
- CoopRule
- Curriculum (optional)

Refer to the [D2_Data_Model](./Design_Diagrams/D0_D2_Data_Model.png) for the complete database schema and entity relationship diagram.

## Technology Stack

| Layer | Choice | Justification |
|---|---|---|
| Frontend Framework | React | Supports REQ-03 and REQ-04 through an interactive scheduling interface. |
| Frontend Build Tool | Vite | Provides a lightweight development environment consistent with CON-01. |
| Frontend Data Display | TanStack Table | Supports REQ-03 by providing headless state management for sorting, filtering, and structuring course information for display within the user interface. Also complying with CON-01 through the use of an open-source solution. |
| Frontend Data Fetching | TanStack Query | Supports NFR-01 through efficient API communication and caching. |
| Degree Audit Processing | pdf.js | Supports REQ-01 and NFR-02 and CON-03 by processing degree audits locally in the browser. |
| User Interaction | dnd-kit | Supports REQ-04 and NFR-05 through accessible schedule editing. |
| Web Scraping | Python, Requests, BeautifulSoup | Supports REQ-08 by retrieving and parsing UC course catalog information. |
| Scheduling Service | cron | Automates catalog updates while complying with CON-01 cost constraints. |
| Backend API | Node.js, Express | Supports REQ-03, REQ-07, and REQ-08 through system API services |
| Database | Azure SQL Database | Supports REQ-03 and REQ-08 through storage of validated course data. CON-01 |
| Testing | Vitest, pytest | Supports verification of functional and non-functional requirements. |

## Known Constraints

### CON-01 Economic Constraint

GradPath must be developed and deployed using free or open-source technologies and free-tier cloud resources. This constraint rules out paid enterprise software, premium cloud hosting services, and commercial scheduling platforms. It forces the use of open-source tools such as React, Node.js, Requests, BeautifulSoup, and Azure free-tier resources.

### CON-02 Professional Constraint

GradPath may only use publicly available academic information and student-provided degree audits unless additional access is approved by university personnel. This constraint rules out direct access to protected university systems (direct integration with Catalyst and E-curriculum) and student records. It forces the system to rely on publicly accessible UC course catalog information and user-provided audit files.

### CON-03 Security Constraint

GradPath shall not permanently store degree audits or student academic records. This constraint rules out persistent storage of student data and user accounts. It forces degree audit processing to occur locally within the browser and limits stored data to course catalog information only.

### CON-04 Ethical Constraint

GradPath shall be presented as an advising aid and not as a replacement for academic advising. This constraint rules out presenting generated plans as official academic approval. It forces the system to encourage students to verify graduation plans with an academic advisor before making scheduling decisions

## Traceability Matrix

Traces to Requirements Document Version 1.6

| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
|---|---|---|---|---|
| REQ01 | Allow a student to load a degree audit in PDF format. | D0: Scheduler Website (audit upload module using pdf.js, in-browser) | Designed | TBD (Assignment #10) |
| REQ02 | Extract completed, in-progress, and remaining courses from a valid degree audit. | D0: Scheduler Website (audit parser); I5 (Course Data → Scheduler Website); GET /api/v1/courses/lookup | Designed | TBD (Assignment #10) |
| REQ03 | Generate and display a semester-by-semester graduation plan. | D0: Scheduler Website (plan generator, TanStack Table), Course Data, Backend API, Azure Database; I4, I5, I6; GET /courses, GET /courses/lookup; D2: Course, CourseTerm, RequirementNode | Designed | TBD (Assignment #10) |
| REQ04 | Allow students to add, remove, or move courses in a generated plan. | D0: Scheduler Website (schedule editor using dnd-kit) | Designed | TBD (Assignment #10) |
| REQ05 | Evaluate the effect of major or minor changes on the plan. | D0: Scheduler Website; GET /majors/{code}; I8 (major maps); D2: RequirementNode, Curriculum (optional) | Planned | TBD (Assignment #10) |
| REQ06 | Evaluate the effect of transfer credit incorporation on the plan. | TO BE REVIEWED: We talked about transfer students not having access to what-if (transfer students only will have access to degree audit after confirming admission) | Planned | TBD (Assignment #10) |
| REQ07 | Generate a shareable link for an academic advisor to review the plan. | D0: Scheduler Website; I7 (Scheduler Website → Advisor) | Designed | TBD (Assignment #10) |
| REQ08 | Retrieve and maintain current UC course catalog information. | D0: UC Website, Web Scraper, Data Validator, Backend API, Azure Database; I1, I2, I3, I6; POST /imports; D2: Course, CourseTerm, CatalogPage; cron scheduler | Designed | TBD (Assignment #10) |
| NFR01 | Generate a plan within 30 seconds for 95% of valid audit submissions. | D0: Scheduler Website (client-side plan generation, TanStack Query caching); GET /courses/lookup | Designed | TBD (Assignment #10) |
| NFR02 | Process audits locally in the browser; never store them on the server. | D0: Scheduler Website (local pdf.js processing); Backend API (no audit endpoints); D2: no student entities | Designed | TBD (Assignment #10) |
| NFR03 | A first-time user generates a plan in under 10 minutes without assistance. | D0: Scheduler Website (user interface flow) | Planned | TBD (Assignment #10) |
| NFR04 | Successfully process at least 95% of valid audit uploads. | D0: Scheduler Website (audit parser, error handling); I4 (error message) | Planned | TBD (Assignment #10) |
| NFR05 | Provide accessible interactions, including keyboard-accessible schedule editing. | D0: Scheduler Website (dnd-kit, drag and drop-like functionalities) | Designed | TBD (Assignment #10) |
| CON01 | Use only free or open-source technologies and free-tier cloud resources. | Entire stack: React, Vite, Node.js/Express, Python/BeautifulSoup, cron, Azure SQL free tier | Designed | TBD (Assignment #10) |
| CON02 | Use only publicly available academic information and student-provided audits. | D0: UC Website → Web Scraper (I1); Data Validator; I8 (advisor-provided files) | Designed | TBD (Assignment #10) |
| CON03 | Do not permanently store degree audits; no user accounts. | D0: Scheduler Website (local pdf.js processing); D2: schema contains no student data | Designed | TBD (Assignment #10) |
| CON04 | Present GradPath as an advising aid, not a replacement for academic advising. | D0: Scheduler Website (advisor-verification notice in UI); I7 (advisor review link) | Planned | TBD (Assignment #10) |
