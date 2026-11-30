# GradPath Ethics Statement

**Team:** Abhishek Rautela, Oriana Hernandez, Michael McFarland, Ian Collamer  
**Documentation lead (owner):** Oriana Hernandez | **Date:** November 29, 2026  
**Traces to:** Requirements Document v1.6, Technical Specification v1.3 (Database Schema and Technology Stack tables), D0 diagram, Level 1 DFD, D1 and D2 Detailed Design, Test Plan v1.5, Constraints Essay (revised November 29, 2026)

This statement goes deeper on four areas of our constraints essay: Ethical, Legal, Security and Diversity and Cultural. We revised the essay to match this design, so it now says audits are read in the browser and never uploaded, says GradPath builds one plan the student can edit and has new Legal and Diversity and Cultural sections. Some students are left out of the first release. It only covers CS students, transfer students may not have a degree audit until their admission is final (REQ-06 is under review) and plan editing has to work with a keyboard as well as drag-and-drop (NFR-05). Students who see an advisor less often may trust GradPath's plan more, so the upload notice tells every student to review their plan with an advisor (CON-04).

### Professional code of ethics

We use the ACM Code of Ethics and Professional Conduct (2018), which is the code the Week 11 lecture's tenets were taken from. The principle names below are shortened from the code. The table lists the principles that actually changed what we designed and where each one shows up in GradPath.

| ACM principle | What it asks | How it shaped GradPath |
|---|---|---|
| 1.2 Avoid harm | Think about what happens if the system is wrong or misused | A wrong plan could cost a student a semester, so the plan follows UC's official prerequisites and term offerings, every remaining course is either placed in a semester or flagged (AC-01.1) and the notice says GradPath is not an official plan and to review it with an advisor |
| 1.3 Be honest and trustworthy | Don't overstate what the system does, and disclose conflicts of interest | Section 2 marks each control as verified or planned instead of claiming it's done, and the prototype scraper's four problems are listed with owners and due dates. The prototype pretends to be Chrome (finding 2) so the rewrite will identify itself as the GradPath scraper. We have no money or vendor stake in any tool, as React and Azure were picked for team skills and the free tier (ADR-002, ADR-003). The one stake we have is that all four of us are CS students and the first release only covers CS |
| 1.4 Be fair and take action not to discriminate | Check who the system works less well for | Plan editing has to work with a keyboard as well as drag-and-drop for students who can't use a mouse (NFR-05). Students who see an advisor less often may trust the plan more, which is part of why every student gets the advisor notice |
| 1.5 Respect the work of others | Credit other people's code and data and follow their terms | Every dependency is listed with its license in section 3 and we avoid GPL-family packages. UC owns the catalog, so we credit UC, don't republish it in bulk and the rewritten scraper will check `robots.txt` (finding 3) |
| 1.6 Respect privacy | Collect only what the system needs and say what you collect | The audit is read in the browser and never uploaded, and we don't extract the name, UC ID or GPA since planning doesn't use them. ADR-004 chose no logins and no saved user data. The only student data our server sees is course codes in lookup requests, which are logged with IP addresses for 7 days and named in the upload notice (section 1) |
| 2.5 Evaluate systems and disclose risks | State limitations and risks in the project documents | Known limits: only CS is covered, transfer students may not have a degree audit yet and returning students have to load their audit again since nothing is saved (ADR-004). US-05 also points out that students who don't use GradPath could end up competing with GradPath users for the same sections, which we haven't solved since GradPath only plans and doesn't register anyone |
| 2.9 Build secure systems that people can use | Don't leave open endpoints, default passwords or committed secrets | The only write endpoint will need the import API key, the API will use a read-only database user and the rewrite removes `verify=False` so certificate checks are back on (finding 1). Most of this is planned and marked that way in section 2 |

One thing this review turned up is that our D0 component table still says the Azure database stores "validated course data and student plans". That is out of date since ADR-004 and the browser-only design, and we will fix the table so it only lists course data.

## 1. Privacy summary

The degree audit, grades and the plan never leave the student's browser. The only student data that reaches our server is the list of course codes the browser sends to `GET /api/v1/courses/lookup`, and App Service logs those requests with the student's IP address for 7 days. No Technical Specification endpoint accepts a degree audit, grades or a plan and the D2 data model has no student tables. The D1 Student Record and D3 Graduation Plan stores on the Level 1 DFD are browser `sessionStorage` (rows 2 and 3) and not server tables. The database rows below match the Tech Spec Database Schema plus `ScrapeRun` and `RejectedRecord` from the D2 data model. The website and API are being rewritten, so the consent box, Clear my data, the share link dialog and the log retention settings are planned for the rewrite.

| Data item | Source | Purpose | Consent | Storage | Access | Retention |
|---|---|---|---|---|---|---|
| Degree audit PDF | Student | Extract courses for planning | Consent checkbox before upload (text below) | Browser memory (`pdf.js`), never uploaded | Student's browser only | Released right after parsing |
| Parsed audit fields (major, catalog year, courses with status, term, grade, credits); DFD store D1 Student Record | Derived from audit | Plan generation; grades only check minimum-grade prerequisites | Covered by upload consent | Browser `sessionStorage` | Student only | Until the tab closes or "Clear my data" is clicked |
| Planning answers and generated plan; DFD store D3 Graduation Plan | Student | Build and edit the plan | Entered by student | Browser `sessionStorage` | Student only | Until the tab closes or "Clear my data" is clicked |
| Course codes in lookup requests | Browser (`GET /api/v1/courses/lookup`) | Fetch catalog rules for needed courses | Disclosed in upload notice | Web server logs only, next to the student's IP address | Team members | 7 days (App Service log retention setting, planned) |
| Advisor share link | Student clicks "Copy advisor link" | Advisor review without sign-in | Warning dialog before copying | URL fragment (`#...`), never sent to our server; no letter grades, name, UC ID or GPA | Whoever has the link | No server copy |
| Course catalog (`Course`, `CourseTerm`, `RequirementNode`), no instructor names | UC public class catalog, scraped daily | Prerequisite and term rules | Not personal data | Azure SQL (encrypted at rest) | API read-only user, import job, team via Azure portal | Replaced each import |
| Scrape history (`CatalogPage`) | Daily scraper | Track changed pages | Not personal data | Azure SQL | Import job, team | Until shutdown |
| Scrape runs (`ScrapeRun`: start time, pages checked and changed, status) | Daily scraper | Spot failed or partial runs | Not personal data | Azure SQL | Import job, team | Until shutdown |
| Rejected records (`RejectedRecord`: source page, reason code) | Data Validator | Fix scraper and catalog problems | Not personal data | Azure SQL | Import job, team | Until shutdown |
| Co-op rules and major maps (`CoopRule`, `Curriculum`) | Advisor's CSVs (I8) | Co-op semesters and graduation map | Advisor agrees by email before loading | Azure SQL; CSVs kept out of the repo | API read-only user, team | Replaced when new files arrive |
| Web server logs (IP, time, path with course codes, status) | Every HTTP request | Troubleshooting | Disclosed in upload notice | App Service logs (no request bodies) | Team members | 7 days (App Service log retention setting, planned) |
| Scraper, validator and failed-import logs | Daily scraper | Troubleshooting | Not personal data | Log files on scraper host | Team members | 14 days, deleted by daily cron job (planned) |
| Import API key | Team | Authenticate `POST /api/v1/imports` | Not personal data | App Service settings and mode 600 env file on scraper host | Team members | Rotated each semester (planned) |

### Fields removed

We never extract the student's name, UC ID or GPA from the audit since planning doesn't need them. Letter grades are left out of advisor share links which only show whether each course meets its minimum grade. We also dropped two earlier ideas that would have put student data on our server. The first was parsing the PDF on the server in memory and the second was the D1 `Graduate Plan` table (`plan_id`, `course_list`), as a stored plan is student data and the plan works fine in the browser. Lastly, the rewritten scraper drops instructor names from catalog pages because the planner never uses them (the prototype still collects them, see finding 4).

### Consent

The upload screen has an unchecked box, and the file picker and drag-and-drop stay disabled until it is checked. The notice next to it says:

> "GradPath reads your degree audit in your browser and never uploads it to our server. We only use your major, catalog year, courses, status, terms, grades and credits. We do not read your name, UC ID or GPA. Your plan stays in this browser tab until you close it or click Clear my data. Course codes from your plan are sent to our server to look up catalog rules and appear in server logs with your IP address for 7 days. GradPath is a planning aid, not an official plan. Review it with your academic advisor."

Before a share link is copied, a warning dialog tells the student that anyone with the link can read the plan and it can't be taken back. Our advisor agrees by email before we load the co-op and major-map CSVs.

### When the project ends

We plan to turn GradPath off after the Senior Expo at the end of Senior Design 2 (Spring 2027) or hand it to UC if the university wants it. Audits, grades and plans are never stored on the server. The only personal data we hold is the App Service logs, which keep IP addresses and the course codes from lookup requests for 7 days, so both options have to deal with those logs.

By default we shut it down. Four weeks before, we post a notice on the site telling students to save their plan with the Export button. Then we delete the GradPath Azure resource group (App Service, Azure SQL, scraper host and logs) which removes the App Service logs with the IP addresses and course codes in them. We revoke the import key and check the Azure portal to make sure nothing is left. Share links stop working at that point since the page that reads the link and rebuilds the plan (D2) is deleted with the App Service. Exported plan files are not affected.

If UC wants GradPath, we only hand it to a named UC owner who agrees in writing. Before the transfer we clear the App Service logs so no student IP addresses or course codes are passed to UC. Then we transfer the repo and Azure resources, remove team access and rotate every secret so UC has the only credentials. Share links keep working under UC.

## 2. Security summary

The application code is being rewritten from scratch to match the Technical Specification, so each mechanism below is marked as either verified in Azure or planned for the rewrite.

- Default credentials: There are no user accounts so there are no user passwords. App Service FTP and SCM basic-auth publishing are disabled (verified in Azure on November 18, 2026). The Azure SQL admin will use a unique setup-only password, and the app will use a read-only user for the API and a separate write user for imports (planned). The scraper host only accepts SSH keys (planned).
- Unauthenticated endpoints: `GET /api/v1/courses`, `GET /api/v1/courses/lookup` and `GET /api/v1/majors/{code}` are public and read-only on purpose. Inputs are checked against the Tech Spec ranges (`page` 1-999, `pageSize` 30-100, 1-999 course codes) and anything else returns `400 COULD_NOT_PROCESS` (planned).
- Authentication and token lifetime: `POST /api/v1/imports` is the only write endpoint. It needs the import API key in a request header, which is compared in constant time, and returns `401 NOT_ALLOWED` without it (planned). The key will be rotated each semester and whenever a member leaves the team (planned).
- Secrets in source control: Secrets will live in App Service application settings and a mode 600 env file on the scraper host, and the I8 load script reads the database login from a gitignored config file (planned). There is no root `.gitignore` in the repo yet. We will commit one that covers `.env`, that config file and `.idea/` before any of these secrets exist (planned).
- HTTPS and network: App Service "HTTPS Only" is on with minimum TLS 1.2 (verified November 18, 2026). The database connection uses `encrypt=true` and the Azure SQL firewall only allows the App Service and the scraper host (planned).
- Rate limiting: `express-rate-limit` at 100 requests per IP per 15 minutes (planned).

### Git history search

On November 29, 2026 we searched all 71 commits on all three branches (`main`, `demo/v1` and `feature/web-scraper`) including deleted files. We used `git log --all -p` to look for passwords, secrets, API keys, tokens, connection strings, Azure account keys, private keys and AWS, GitHub and OpenAI key patterns and found 0 secrets. The only side finding is IDE files. `.idea/workspace.xml` was committed early on and removed in commit `8c25ea7`, and `.idea/.gitignore` and `.idea/vcs.xml` are still on `feature/web-scraper`. None of them have secrets in them. The last two will be removed when the scraper is rewritten and the planned root `.gitignore` keeps `.idea/` out after that. We repeat this search before each submission.

### Prototype scraper findings

Reviewing the prototype scraper (`src/main.py` on `feature/web-scraper`) turned up four issues that we fix in the rewrite:

| # | Finding | Fix | Owner | Due |
|---|---|---|---|---|
| 1 | `verify=False` turns off HTTPS certificate checks and hides the warning | Remove `verify=False` and `urllib3.disable_warnings` | Abhishek Rautela | Jan 17, 2027 (IM1) |
| 2 | User-Agent pretends to be Chrome on a Mac | Identify as `"GradPath-scraper (UC senior design project)"` with a contact email | Abhishek Rautela | Jan 17, 2027 (IM1) |
| 3 | Scraper ignores `robots.txt` | Check `robots.txt` with `urllib.robotparser` before each run | Abhishek Rautela | Jan 17, 2027 (IM1) |
| 4 | Scraper saves instructor names, which the planner never uses | Drop the `instructor` field before records reach the validator | Abhishek Rautela | Jan 17, 2027 (IM1) |

### Self-audit checklist

The Status column says whether the answer is checked now or depends on work planned for the rewrite.

| Self-audit question | Answer | Status |
|---|---|---|
| Any default or shared passwords? | None in Azure today since App Service basic-auth publishing is off. The separate SQL read and write logins and the SSH-key-only scraper host don't exist yet | Partly verified (basic-auth off, November 18, 2026), rest planned |
| Any endpoint that changes data without authentication? | Not by design. `POST /api/v1/imports` will be the only write endpoint and will need the import API key, but the rewritten API isn't built yet so this can't be tested | Planned |
| Any secrets in the repo or its history? | No. 0 secrets in all 71 commits | Verified (November 29, 2026), repeated before each submission |
| All traffic over HTTPS? | Only on App Service (TLS 1.2+). SQL `encrypt=true` is planned and the prototype scraper currently turns certificate checks off (finding 1) | Partly verified (App Service, November 18, 2026), rest planned |
| Personal data written to disk or logs? | Yes. App Service logs keep the IP address and request path, which includes course codes from lookup requests, for 7 days (disclosed in the upload notice). Audits are parsed in the browser and never uploaded, and logs have no request bodies | 7-day retention setting planned |

## 3. Licensing summary

Our project uses the MIT license, which the team agreed on. The `LICENSE` file isn't in the repository yet and will be added at the root before coding starts (planned). MIT is compatible with every open-source row below. The two NOASSERTION datasets aren't licensed to us so we use them without republishing them.

The only copyleft package in our stack is `lightningcss` (MPL-2.0). Vite uses it at build time only so it never ships to users. We decided to keep Vite, never modify or redistribute `lightningcss` and not use any GPL-family packages.

Coding hasn't started so there is no `package.json` or lockfile yet. The JavaScript rows come from the Tech Spec Technology Stack table plus the libraries it leaves out (express-rate-limit, mssql, dotenv and the fonts), and the Python rows come from the imports in the prototype scraper. We checked versions on npm and PyPI on November 19, 2026 (urllib3 on November 29) and will pin them when coding starts.

| Name | Version | License (SPDX) | Type | Obligation |
|---|---|---|---|---|
| React, react-dom | 19.3.1 | MIT | Permissive | Keep copyright and license notice |
| Vite, @vitejs/plugin-react | 8.3.8, 6.3.0 | MIT | Permissive | Keep notice |
| lightningcss (via Vite) | 1.33.0 | MPL-2.0 | Weak copyleft (build-time only) | Unmodified, not redistributed |
| @tanstack/react-table | 9.3.1 | MIT | Permissive | Keep notice |
| @tanstack/react-query | 5.108.1 | MIT | Permissive | Keep notice |
| pdfjs-dist | 6.5.438 | Apache-2.0 | Permissive | Keep license and NOTICE |
| @dnd-kit/core, @dnd-kit/sortable | 6.3.1, 10.0.0 | MIT | Permissive | Keep notice |
| Node.js | 22 LTS | MIT | Permissive | Keep notice |
| Express | 5.3.0 | MIT | Permissive | Keep notice |
| express-rate-limit | 8.7.5 | MIT | Permissive | Keep notice |
| mssql | 12.7.16 | MIT | Permissive | Keep notice |
| dotenv | 18.0.10 | BSD-2-Clause | Permissive | Keep notice and disclaimer |
| Vitest | 5.1.1 | MIT | Permissive | Keep notice |
| Python | 3.12 | PSF-2.0 | Permissive | Keep notice |
| requests | 2.34.2 | Apache-2.0 | Permissive | Keep license and NOTICE |
| urllib3 (imported by the scraper) | 2.8.0 | MIT | Permissive | Keep notice |
| beautifulsoup4 | 4.15.0 | MIT | Permissive | Keep notice |
| pytest | 9.2.0 | MIT | Permissive | Keep notice |
| Inter, Cal Sans fonts (Fontsource) | 5.3.0 | OFL-1.1 | Permissive font | Keep license; don't sell the fonts on their own |
| Cal.com DESIGN.md (VoltAgent/awesome-design-md) | Nov 2026 | MIT | Permissive | Keep notice |
| UC class catalog data | Scraped daily | NOASSERTION (owned by UC) | Not open | Credit UC, follow `robots.txt` (planned, see finding 3), no bulk republishing |
| Advisor co-op rules and major maps | From advisor | NOASSERTION | Not open | Internal use only, not published in repo |
| Azure SQL, App Service | Free tiers | Proprietary service | Proprietary | Follow Azure for Students terms |

## 4. Attribution list

The same list is kept in `NOTICE.md` at the repository root.

Libraries:

- React / react-dom (`https://github.com/facebook/react`), Vite / `@vitejs/plugin-react` (`https://github.com/vitejs/vite`), `lightningcss` (`https://github.com/parcel-bundler/lightningcss`)
- `@tanstack/react-table` (`https://github.com/TanStack/table`), `@tanstack/react-query` (`https://github.com/TanStack/query`), `pdfjs-dist` (`https://github.com/mozilla/pdf.js`), `@dnd-kit/core` / `@dnd-kit/sortable` (`https://github.com/clauderic/dnd-kit`)
- Node.js (`https://nodejs.org`), Express (`https://github.com/expressjs/express`), `express-rate-limit` (`https://github.com/express-rate-limit/express-rate-limit`), `mssql` (`https://github.com/tediousjs/node-mssql`), `dotenv` (`https://github.com/motdotla/dotenv`), Vitest (`https://github.com/vitest-dev/vitest`)
- Python (`https://www.python.org`), `requests` (`https://github.com/psf/requests`), `urllib3` (`https://github.com/urllib3/urllib3`), Beautiful Soup (`https://www.crummy.com/software/BeautifulSoup/`), `pytest` (`https://github.com/pytest-dev/pytest`)

Adapted code: none so far. Our visual design tokens (colors, typography and spacing) are based on Cal.com's `DESIGN.md` from `https://github.com/VoltAgent/awesome-design-md` (MIT).

Datasets: the UC class catalog (`https://classes.catalyst-services.uc.edu/browse/`) is owned by UC. The prototype scraper collects it but ignores `robots.txt` right now (finding 3). The rewritten scraper will check `robots.txt` before each run and only fetch pages that changed (due January 17, 2027). We don't republish the catalog in bulk. The co-op rules and major maps come from our academic advisor for internal GradPath use only and are kept out of the repository.

Non-code assets: the Inter font by Rasmus Andersson (OFL-1.1) and the Cal Sans font by Cal.com (OFL-1.1), both from Fontsource (`https://fontsource.org`). The D0, D1 and D2 diagrams were made by the GradPath team.

## 5. AI-use disclosure

> "Generative AI tools may be used for drafting and code assistance but not for the design decisions or written analysis that are assessed in this course."

| Tool | Used by | Task | Column | How verified |
|---|---|---|---|---|
| Claude (Anthropic) | Abhishek Rautela | Organizing our decisions into written form for this statement (including the ACM code table), `NOTICE.md` and the revised constraints essay from our design documents; license lookups, the git history search and checking the statement against our repo | Not a substitute for (assessed written analysis) | What we did about it: the decisions were made before Claude was used, either as group decisions or as personal decisions that were brought to the team first. Claude only wrote them up. We gave it detailed prompts with what we wanted, what we already had and our limitations, so nothing it wrote had to be thrown out, and we tweaked the wording to what we preferred. The team went over the ACM code table together and agreed with it. Abhishek reviewed everything it wrote and then the other three members checked it for errors and made-up facts. Facts were checked against our Technical Specification, D0 to D2 diagrams, Test Plan, Azure settings and package registries |
| None | Oriana Hernandez | No AI tools used | Not applicable | Not applicable |
| None | Michael McFarland | No AI tools used | Not applicable | Not applicable |
| None | Ian Collamer | No AI tools used | Not applicable | Not applicable |

Our team made every design decision in GradPath, including reading audits in the browser, dropping the name, UC ID and GPA, having no logins, the CS-only first release and our choice of tools and licenses. AI tools did not make any of these decisions. They only helped us organize the decisions we had already made and put them on paper, and we checked everything they wrote against our own documents. Each member confirms that GradPath's architecture, data model, priorities and design rationale were the team's own:

- Abhishek Rautela: ___Abhishek Rautela_________________
- Oriana Hernandez: _**Oriana Hernandez Alvarado**_
- Michael McFarland: ____________________
- Ian Collamer: ____________________

