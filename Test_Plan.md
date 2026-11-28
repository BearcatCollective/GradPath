# GradPath Test Plan

**Project:** GradPath | **Version:** 1.5 | **Date:** 11/26/2026\
**Team:** Abhishek Rautela, Oriana Hernandez, Michael McFarland (QA/Test Owner), Ian Collamer\
**Traces to:** Requirements Document v1.6, Technical Specification v1.3, D2 Detailed Design, Week 8 milestones

## 1. What is being tested

This cycle we test the Must requirements for the first release which only covers CS students. We also test NFR-03 even though it is a Should, since we already have student sessions planned at IM7 which is where usability gets checked.

| Req ID | Component | Case owner | Test cases |
|---|---|---|---|
| REQ-01 Load degree audit (PDF) | Scheduler Website (audit reader) | Oriana | TC-011 to TC-013 |
| REQ-02 Extract completed, in-progress, remaining courses | Scheduler Website (audit parser) | Oriana | TC-021 to TC-023 |
| REQ-03 Generate semester plan (the advisor-sharing part is tested with REQ-07) | Scheduler Website (Algorithm 1, co-op placement), Backend API | Ian | TC-031 to TC-033 |
| REQ-04 Add, remove, move courses | Scheduler Website (plan editor) | Oriana | TC-041 to TC-043 |
| REQ-08 Retrieve and maintain catalog data | Web Scraper, Data Validator, Backend API, Azure DB | Abhishek | TC-081 to TC-083 |
| NFR-01 Plan in 30 s for 95% of audits | Scheduler Website, GET /courses/lookup | Ian | TC-111 to TC-113 |
| NFR-02 Audit processed in browser, never stored | Scheduler Website, Backend API, Azure DB | Michael | TC-121 to TC-123 |
| NFR-04 85% of valid audits processed | Scheduler Website (audit reader) | Michael | TC-141 to TC-143 |
| NFR-03 First-time user makes a plan in under 10 min (Should) | Scheduler Website (user flow) | Oriana | TC-131 to TC-133 |

### Out of scope this cycle

| Item | Reason |
|---|---|
| REQ-05 What-If audits, REQ-07 share links, NFR-05 accessibility (Should) | We kept this cycle to the Musts and will add these cases before IM6 when the share links (T13) are built and the full system test (T16) runs |
| REQ-06 transfer credit (Should) | Our advisor told us transfer students do not get a degree audit until admission is final, so this requirement is still being reviewed |
| Catalyst integration, automatic registration, student accounts (Won't) | The Requirements Document lists these as Won't |
| Majors other than CS | The first release is CS only |
| Finding the shortest possible plan | Algorithm 1 does not promise the shortest plan, so we only test that plans follow the rules |
| Third-party libraries and services (React, pdf.js, Express, Beautiful Soup, Azure) | We only test our own use of them |

## 2. Verification and validation strategy

Verification checks that we built the product right by testing each requirement against what the Requirements Document says using the numbers in section 3. Each case is run by someone other than the person who wrote it and Michael (QA/Test Owner) checks the result before it gets marked Pass.

Validation checks that we built the right product so people outside the team decide if GradPath actually does what they need. Our academic advisor looks at 5 generated plans and marks any plan she would not accept because of a prerequisite, policy or co-op mistake (T17). Five CS students who have never used GradPath also try it in timed sessions (T18).

| Req ID | Verified by the team | Validated by users or our advisor |
|---|---|---|
| REQ-01, REQ-02 | Yes: unit tests and TC-011 to TC-023 | No, nothing here needs a stakeholder's opinion |
| REQ-03 | Yes: `check-plan` script and TC-031 to TC-033 | Yes: our advisor reviews 5 plans (T17) |
| REQ-04 | Yes: TC-041 to TC-043 | Yes: students edit their plan in the T18 sessions |
| REQ-08 | Yes: TC-081 to TC-083 and a 20-course spot check | No, UC's catalog is the answer key |
| NFR-01, NFR-02, NFR-04 | Yes: TC-111 to TC-143 | No, these are measured with numbers |
| NFR-03 | No | Yes: students, TC-131 to TC-133 |

Unit and integration tests run on every push in GitHub Actions and system tests run on staging at each milestone in section 7. Acceptance tests, which are the advisor review and the student sessions, run once at IM7.

| Layer | Approx. count | What it covers |
|---|---|---|
| Unit | 100 | Audit parser, Algorithm 1, prerequisite and credit checks, validator |
| Integration | 20 | Scraper to validator to API to database; website to course lookup |
| System | 22 | The cases in section 4 except TC-023, TC-083 (unit) and TC-131 to TC-133 (acceptance), run on staging |
| Acceptance | 10 sessions | 5 advisor plan reviews; 5 student sessions (TC-131 to TC-133) |

## 3. Measurable success criteria

| Metric | Target | How we measure it | Req ID |
|---|---|---|---|
| Valid audit load time and invalid-file rejection | 5 s or less for valid audits; 100% of invalid test files rejected | TC-011 to TC-013 on staging | REQ-01 |
| Parsed courses that match the expected file | 100% | Unit test against `A1.expected.json` | REQ-02 |
| Plan rule breaks (prerequisite, term, over 18 credits) | 0 | `check-plan` script on generated plans | REQ-03 |
| Advisor-reviewed plans she would not accept | 0 of 5 | Advisor review sheet (T17) | REQ-03 |
| Plan edit accuracy and conflict detection | 100% of valid edits update credit totals; 100% of prerequisite breaks flagged | TC-041 to TC-043 on staging | REQ-04 |
| Catalog courses that match the live catalog | 20 of 20 sampled courses | Manual spot check (TC-081) | REQ-08 |
| Time from clicking Generate to the plan showing | 30 s or less in at least 95% of runs (57 of 60) | 20 test audits, 3 runs each, on the reference laptop | NFR-01 |
| Audit data sent to or stored on the server | 0 requests, 0 log entries | Browser network tab, server log search | NFR-02 |
| First-time students who make a plan alone in under 10 min | 5 of 5 | Stopwatch in each student session | NFR-03 |
| Valid audits processed without failing | At least 85% (17 of 20) | 20 test audits | NFR-04 |

## 4. Test cases

Every group has at least one edge or failure case and the EC numbers point to the matching edge case in our D2 design. Most cases run on the staging site. TC-023 and TC-083 are unit tests run on a laptop and TC-131 to TC-133 run on the pilot (live) site. All cases use the synthetic test audits in `test/fixtures/` which are listed in section 5.

`A1_cs.pdf` is our sample audit for a made-up student called "Sample Student" (UC ID M00000000). This student has CS 3003, CS 4071 and CS 4092 in progress, still needs CS 4065, CS 5170, CS 5001, CS 5002 and ENGL 4092, and has done 1 of the 5 required co-ops. ENGL 4092 is not in our catalog data since we only import CS courses so plans flag it instead of placing it.

Every upload starts by checking the consent box on the upload screen since the file picker and drag-and-drop stay disabled until it is checked. Unless a step says otherwise, plans use the default settings: start term Spring 2027, full-time, 15 credits max per semester, no summer classes and 4 planned co-ops (1 done + 4 = the 5 the audit requires).

### REQ-01: Load degree audit

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-011 | Valid audit loads (REQ-01) | 1. Open the staging site in Chrome and verify Upload audit is disabled before consent is checked.<br>2. Check the consent box.<br>3. Click Upload audit and choose `A1_cs.pdf`. | Upload audit stays disabled until step 2. After step 3, the summary screen shows "BS in Computer Science" within 5 s. | Not Run |
| TC-012 | **[Fail]** Non-audit file is rejected (REQ-01, EC-30) | 1. Upload `X1_syllabus.pdf`. | The message "This file isn't a UC degree audit" shows with a link to the steps for downloading the audit. No summary or plan is shown. | Not Run |
| TC-013 | **[Fail]** Unreadable PDF (REQ-01, EC-31) | 1. Upload `A6_corrupt.pdf`.<br>2. In the same tab, upload `A1_cs.pdf`. | After step 1, the message "We can't read this PDF" shows. After step 2, the A1 summary shows as in TC-011. | Not Run |

### REQ-02: Extract courses

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-021 | Courses are extracted correctly (REQ-02) | 1. Upload A1.<br>2. Compare the summary with `A1.expected.json`. | The completed, in-progress and remaining lists match exactly. | Not Run |
| TC-022 | **[Edge]** Repeated and waived courses (REQ-02) | 1. Upload A1. (CS 2071 has an F in Fall 2025 and a B in Spring 2026. CS 1100 is waived.)<br>2. Check the completed and remaining lists on the summary screen. | CS 2071 is listed once as completed from Spring 2026 and the F is not counted. CS 1100 is not listed as remaining. | Not Run |
| TC-023 | Only needed fields are kept (REQ-02) | 1. Run `npm test -- auditParser`.<br>2. Read the list of output fields it prints for A1. | The output has no name, UC ID or GPA. | Not Run |

### REQ-03: Generate plan

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-031 | Plan is generated (REQ-03) | 1. Upload A1 and confirm the summary.<br>2. Click Generate with the default settings.<br>3. Click Export and save `plan.json`.<br>4. Run `node scripts/check-plan.js plan.json`. | The plan shows each semester and a graduation term. `check-plan` reports 0 rule breaks. Every remaining course is placed or flagged. | Not Run |
| TC-032 | **[Edge]** Credit limit (REQ-03) | 1. Upload A1.<br>2. Set max credits to 18 and click Generate.<br>3. Change max credits to 19. | At 18, no semester has more than 18 credits. At 19, a message says more than 18 credits needs approval. | Not Run |
| TC-033 | **[Fail]** Too few co-ops (REQ-03, EC-26) | 1. Upload A1.<br>2. Set planned co-ops to 3 (1 done + 3 = 4, one short of the 5 required).<br>3. Click Generate. | A message says 5 co-ops are required. No plan is generated. | Not Run |

### REQ-04: Edit plan

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-041 | Move a course (REQ-04) | 1. Generate the TC-031 plan.<br>2. Drag CS 5170 (no remaining course depends on it) to another school semester that offers it (check its catalog page). | CS 5170 shows in the new semester. Both semester credit totals change by 3. No conflict is shown. | Not Run |
| TC-042 | Remove and add a course (REQ-04) | 1. Generate the TC-031 plan.<br>2. Remove CS 4065.<br>3. Add CS 4065 to the last school semester. | After step 2, CS 4065 is in the unplaced list with a flag. After step 3, it is in the last school semester and the flag is gone. | Not Run |
| TC-043 | **[Fail]** Edit breaks a prerequisite (REQ-04, EC-25) | 1. Generate the TC-031 plan.<br>2. Drag CS 5002 into the semester before CS 5001. | A conflict message on CS 5002 says CS 5001 is a missing prerequisite. | Not Run |

### REQ-08: Catalog data

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-081 | Scrape matches the catalog (REQ-08) | 1. Reset the staging database with `npm run db:reset`.<br>2. Run `python src/main.py --subject CS`.<br>3. Sort the imported CS courses by course number and take every 8th one (about 20 courses).<br>4. Compare each with its live catalog page on the spot-check sheet. | 20 of 20 match on credits, terms and prerequisites. | Not Run |
| TC-082 | **[Edge]** Only changed pages are scraped (REQ-08, EC-01) | 1. Run `python src/main.py --subject CS`.<br>2. Run it again right away, with no catalog changes in between.<br>3. Open the second run's log. | The second run's log says 0 course pages were scraped. | Not Run |
| TC-083 | **[Fail]** Bad records are rejected (REQ-08, EC-11) | 1. Run `pytest tests/test_validator.py`. This loads `bad_records.json`, which has a record with no credits and a duplicate course. | The record with no credits is rejected with a reason. Only one copy of the duplicate is kept. | Not Run |

### NFR-01: Performance

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-111 | Plan time over 20 audits (NFR-01) | 1. On the reference laptop, open the staging site in Chrome and open DevTools Console.<br>2. For each audit in `corpus/` (C01 to C20), upload it, confirm and click Generate.<br>3. Write down the time the Console prints.<br>4. Do the full set 3 times. | At least 57 of 60 runs take 30 s or less. | Not Run |
| TC-112 | **[Edge]** Slow network (NFR-01) | 1. In Chrome DevTools, set throttling to Fast 4G.<br>2. Generate a plan for `C20_first_year.pdf` (the audit with the most remaining courses). | The plan shows in 30 s or less. | Not Run |
| TC-113 | **[Edge]** Paused database (NFR-01, EC-20) | 1. Stop the staging App Service so nothing connects to the database.<br>2. Wait at least the auto-pause delay (staging uses the 60-minute default).<br>3. Run `az sql db show -g <resource-group> -s <server> -n gradpath-staging --query status` and check that it says "Paused" (or check Status on the database Overview page).<br>4. Start the App Service and generate a plan for A1. | A loading message shows within 2 s. The plan shows within 90 s with no error. | Not Run |

### NFR-02: Audit privacy

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-121 | Audit is not sent (NFR-02) | 1. Open Chrome DevTools and go to the Network tab.<br>2. Upload A1 and generate a plan.<br>3. Click each request and open its Payload tab. | Every request is either a static file (JS, CSS, font) or a GET to `/api/v1/courses/lookup` (course IDs only) or `/api/v1/majors/CS` (co-op rules). No request has a body or contains the PDF. | Not Run |
| TC-122 | Audit is not stored (NFR-02) | 1. After TC-121, open the staging App Service's Kudu log files (Advanced Tools > Debug console > `LogFiles/http/RawLogs`) and search them for "Sample Student" and "M00000000". Web server logging has to be turned on in App Service logs before TC-121 runs.<br>2. Run `SELECT TABLE_NAME FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_TYPE = 'BASE TABLE';` on the staging database. | 0 matches in the logs. The only tables are Course, CourseTerm, RequirementNode, CatalogPage, CoopRule, Curriculum, ScrapeRun and the rejected-records table. | Not Run |
| TC-123 | **[Edge]** Nothing is left after clearing or closing (NFR-02) | 1. With the A1 plan open, click "Clear my data" and check Session storage in DevTools (Application tab).<br>2. Regenerate the A1 plan, close the tab and reopen the site.<br>3. In DevTools (Application tab), check Cookies, Local storage, Session storage and IndexedDB. | After step 1, Session storage has no audit or plan data. After step 3, no audit or plan data is in any of the four storage areas. | Not Run |

### NFR-04: Reliability

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-141 | Success rate (NFR-04) | 1. Upload each audit in `corpus/` (C01 to C20).<br>2. Compare each summary with its `.expected.json` file.<br>3. Count a failure if there is an error, a blank page or any difference from the expected file. | At least 17 of 20 succeed. | Not Run |
| TC-142 | Same input, same output (NFR-04) | 1. Generate the A1 plan 3 times with the default settings.<br>2. Export each one and compare the 3 files. | All 3 plans are the same. | Not Run |
| TC-143 | **[Fail]** Failures are handled cleanly (NFR-04) | 1. Open the DevTools Console.<br>2. Upload `A6_corrupt.pdf`, then `X1_syllabus.pdf`, then any audit that failed in TC-141. | Each file shows "We can't read this PDF" or "This file isn't a UC degree audit", never a blank page. The Console shows no uncaught error. | Not Run |

### NFR-03: Usability (student sessions, IM7)

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-131 | First-time student makes a plan (NFR-03) | 1. Give a CS student who has never used GradPath the task sheet and A1.<br>2. Start a stopwatch and give no help.<br>3. Stop when the plan shows.<br>4. Repeat with 5 students. | All 5 finish in under 10 min with no help. | Not Run |
| TC-132 | **[Fail]** Recovering from the wrong file (NFR-03) | 1. Before starting the TC-131 timer, hand the student `X1_syllabus.pdf` and ask them to upload it (timed separately from TC-131). | Each student gets to a valid upload within 3 min, using only the on-screen instructions. | Not Run |
| TC-133 | Student understands the plan (NFR-03) | 1. After TC-131, ask the student for their graduation term and two courses they still need. | All 5 students answer within 1 min. An answer is correct if the term matches the plan screen and both courses are in the plan as not taken yet. | Not Run |

## 5. Test environment

| | Development | Staging | Pilot |
|---|---|---|---|
| Purpose | Unit and integration tests | System tests (section 4) | Advisor and student sessions, demos |
| Website and API | Our laptops (Vite, Express) | Azure App Service (Free F1) | Azure App Service (Free F1), the live site |
| Database | Azure SQL dev database, reset from the seed file | Azure SQL staging database, reset before each test round | Azure SQL production database |
| Scraper | Laptop, using saved catalog pages | Azure VM with cron *(to create)* | Same VM, runs daily |

The tests use Node.js 22 LTS, Python 3.12, Vitest and pytest. The browsers are Chrome 157 or later, Edge 157 or later and Firefox 160 or later on Windows 11, which were the stable versions in November 2026. We write down the exact browser version with each result.

All timing tests (TC-111 to TC-113) run on one reference laptop so the times can be compared. We will add its CPU, RAM and Windows version here before IM5. Tests run on normal home or campus internet, except TC-112 which uses Chrome DevTools "Fast 4G" throttling.

All test data is synthetic and kept in `test/fixtures/`, so no real student audits are used:

- `corpus/`: 20 valid CS audits, C01 to C20, each with a `.expected.json` file. C01 is A1 and C20 is a first-year audit.
- Bad files: `X1_syllabus.pdf` (a real PDF that is not an audit) and `A6_corrupt.pdf` (a cut-off file).
- Saved CS catalog pages for scraper tests, and `bad_records.json` for the validator.

These are the commands used in the steps. Some still need to be written, as marked.

| Command | What it does |
|---|---|
| `python src/main.py --subject CS` | Runs the scraper for CS only. The current scraper runs every subject, so the `--subject` option needs to be added. |
| `npm run db:reset` | Clears the staging database and loads the seed file *(to create)*. |
| `node scripts/check-plan.js plan.json` | Checks a plan for prerequisite, term and credit-limit breaks (T15, *to create*). |
| Plan time in the Console | The website prints the time from clicking Generate to the plan showing in the DevTools Console for TC-111 to TC-113 *(to create)*. |
| Export button on the plan page | Saves the plan as `plan.json` for `check-plan` (part of T11, *to create*). |
| `npm test -- auditParser` | Runs the audit parser unit tests. |
| `pytest tests/test_validator.py` | Runs the validator unit tests. |

## 6. Pass and fail criteria

Each test gets one of these statuses:

| Status | Meaning |
|---|---|
| Pass | Every expected result shows up as written |
| Fail | Any expected result is different or missing |
| Blocked | The test cannot be run because the environment or test data is not ready |
| Not Run | Nobody has tried the test yet |

A Blocked or Not Run test counts as not passed at sign-off, and a test that fails has to pass when it gets run again before IM8.

Defects get one of three levels:

| Level | Meaning |
|---|---|
| Critical | A wrong plan is shown as valid (a course before its prerequisite, in a term it is not offered or over 18 credits), or audit data is sent to or stored on the server |
| Major | Any other section 4 test fails for a reason other than wording or looks |
| Minor | Only wording or looks are wrong |

The whole plan passes when every test in section 4 passes, every target in section 3 is met and there are no open Critical or Major defects. If any of those is not true, the plan fails.

## 7. Schedule

This schedule updates the Week 8 milestones. IM1 moved from Nov 22, 2026 to Jan 17, 2027 and IM2 moved from Dec 11, 2026 to Jan 21, 2027 so both happen after winter break. IM3 to IM8 stay the same.

We test in order of risk. The catalog data is tested first as every plan depends on it, then the audit reader and scheduling algorithm since they decide if a plan is correct, and lastly the rest of the website.

| Milestone | Date | Test activity | Owner | Evidence |
|---|---|---|---|---|
| IM1 First scrape validated | Jan 17, 2027 | Scraper and validator unit tests; TC-081 | Abhishek, Michael | pytest report, spot-check sheet |
| IM2 Course data in DB | Jan 21, 2027 | Integration: scraper to database; TC-082, TC-083 | Abhishek, Ian, Michael | Test log |
| IM3 API and audit reader | Jan 24, 2027 | Parser unit tests; TC-011 to TC-023 | Oriana, Michael | Test reports |
| IM4 Scheduling algorithm | Feb 7, 2027 | Algorithm unit tests; `check-plan` on 3 test audits | Ian, Michael | `check-plan` output |
| IM5 Website online | Feb 21, 2027 | System: TC-031 to TC-033 (needs co-op placement, T10), TC-041 to TC-043, TC-111 to TC-113 | Michael | Test sheets, timing log |
| IM6 All features done | Mar 7, 2027 | System: all section 4 cases except NFR-03, including TC-121 to TC-143 | Michael | Results table |
| IM7 Advisor and student checks | Mar 29, 2027 | Acceptance: 5 advisor reviews; TC-131 to TC-133 | Abhishek, Oriana | Review and session notes |
| IM8 Release candidate | Apr 12, 2027 | Regression: rerun all tests after fixes | Michael | Final results table |

## 8. Definition of done

### A feature is done when

- [ ] Its unit tests are written and passing
- [ ] Its section 4 cases pass on staging
- [ ] One teammate has reviewed the code
- [ ] The docs are updated if the feature's behavior changed
- [ ] It has no open Critical or Major defects

### The project is done when

- [ ] All section 4 cases pass, all section 3 targets are met and there are no open Critical or Major defects
- [ ] The advisor review and student sessions are done, and every issue is fixed or explained
- [ ] The user guide matches the live site
- [ ] All four team members and our advisor sign off
