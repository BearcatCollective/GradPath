# **GradPath - Task List** 

## **Assignment #5** 

Each task is scoped to one or two weeks and identifies one team member with primary responsibility. 

1. Research **UC Website** catalog structure, prerequisite notation, semester availability, and scraping restrictions to define reliable extraction rules for **Web Scraper** (1 week) — Ian Collamer. 

2. Develop **Web Scraper** course extraction using Requests and BeautifulSoup to collect course identifiers, titles, descriptions, credits, prerequisites, and offered semesters (2 weeks) — Ian Collamer. 

3. Develop **Data Validator** normalization and validation rules for course identifiers, credits, semester names, prerequisite references, and malformed records (2 weeks) — Abhishek Rautela. 

4. Develop **Web Scraper** scheduled execution using cron on the Azure VM, including timeout handling, bounded retries, and failure logging (1 week) — Abhishek Rautela. 

5. Test **Web Scraper** and **Data Validator** against representative catalog pages, missing fields, prerequisite cycles, duplicate courses, and changed HTML structures (2 weeks) — Michael McFarland. 

6. Design **Azure Database** course tables, prerequisite relationships, constraints, and indexes while keeping student information and graduation plans session-only (2 weeks) — Abhishek Rautela. 

7. Specify **Backend API** contracts for GET `/api/v1/courses` and GET `/api/v1/courses/lookup` , including pagination, required scheduling metadata, validation, errors, and versioning (1 week) — Abhishek Rautela. 

8. Develop **Backend API** ingestion of validated course records into **Azure Database** , including transactional updates and import-status reporting (2 weeks) — Abhishek Rautela. 

9. Develop **Backend API** paginated course retrieval and identifier-based lookup with input validation and consistent JSON responses (1 week) — Ian Collamer. 

10. Test **Backend API** and **Azure Database** integration for successful imports, invalid requests, missing courses, database outages, and indexed lookup performance (2 weeks) — Michael McFarland. 

11. Design **Course Data** page layouts and interaction states for course browsing, sorting, filtering, pagination, selection, loading, and errors (1 week) — Oriana Hernandez. 

12. Develop **Course Data** retrieval through TanStack Query with caching, retries, and loading states while keeping API access centralized in this component (2 weeks) — Oriana Hernandez. 

13. Develop **Course Data** course browsing using React and TanStack Table with sorting, filtering, pagination, and accessible controls (2 weeks) — Oriana Hernandez. 

14. Develop **Course Data** course-selection and lookup interfaces that provide complete course metadata to **Scheduler Website** through React state or props (1 week) — Oriana Hernandez. 

15. Test **Course Data** browsing and scheduler integration for pagination boundaries, empty results, failed requests, stale data, and keyboard accessibility (2 weeks) — Oriana Hernandez. 

16. Design **Scheduler Website** semester-plan views, degree-requirement blocks, credit-limit controls, and warnings for courses that cannot be scheduled (1 week) — Michael McFarland. 

17. Develop **Scheduler Website** browser-only degree-audit reading with pdf.js and parsing rules for completed courses, unsatisfied requirements, and requirement blocks (2 weeks) — Michael McFarland. 

18. Develop **Scheduler Website** greedy scheduling with bounded backtracking to prioritize requirement coverage and prerequisite unlocking while respecting semester availability and credit limits (2 weeks) — Ian Collamer. 

19. Develop **Scheduler Website** course addition, removal, and drag-and-drop editing with dnd-kit, including immediate prerequisite, availability, and credit-limit checks (2 weeks) — Ian Collamer. 

20. Test **Scheduler Website** generation and editing for empty audits, unavailable courses, prerequisite cycles, tied schedules, credit limits, and session-only data handling (1 week) — Michael McFarland. 

