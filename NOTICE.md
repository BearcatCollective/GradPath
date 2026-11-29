# GradPath Notice and Attribution

GradPath is licensed under the MIT License (see `LICENSE` in the repository root). This file lists the third-party libraries, datasets and non-code assets GradPath uses or plans to use. It matches the attribution list in `Ethics_Statement.md`.

## Third-party libraries

- **React and react-dom** (19.3.1, MIT) - https://github.com/facebook/react
- **Vite and @vitejs/plugin-react** (8.3.8 / 6.3.0, MIT) - https://github.com/vitejs/vite
- **lightningcss** (1.33.0, MPL-2.0, build-time dependency via Vite, unmodified and not redistributed) - https://github.com/parcel-bundler/lightningcss
- **@tanstack/react-table** (9.3.1, MIT) - https://github.com/TanStack/table
- **@tanstack/react-query** (5.108.1, MIT) - https://github.com/TanStack/query
- **pdfjs-dist** (6.5.438, Apache-2.0) - https://github.com/mozilla/pdf.js
- **@dnd-kit/core and @dnd-kit/sortable** (6.3.1 / 10.0.0, MIT) - https://github.com/clauderic/dnd-kit
- **Node.js** (22 LTS, MIT) - https://nodejs.org
- **Express** (5.3.0, MIT) - https://github.com/expressjs/express
- **express-rate-limit** (8.7.5, MIT) - https://github.com/express-rate-limit/express-rate-limit
- **mssql** (12.7.16, MIT) - https://github.com/tediousjs/node-mssql
- **dotenv** (18.0.10, BSD-2-Clause) - https://github.com/motdotla/dotenv
- **Vitest** (5.1.1, MIT) - https://github.com/vitest-dev/vitest
- **Python** (3.12, PSF-2.0) - https://www.python.org
- **requests** (2.34.2, Apache-2.0) - https://github.com/psf/requests
- **urllib3** (2.8.0, MIT) - https://github.com/urllib3/urllib3
- **beautifulsoup4** (4.15.0, MIT) - https://www.crummy.com/software/BeautifulSoup/
- **pytest** (9.2.0, MIT) - https://github.com/pytest-dev/pytest

## Design references and non-code assets

- **Cal.com DESIGN.md** (Nov 2026, MIT) - https://github.com/VoltAgent/awesome-design-md
- **Inter font** by Rasmus Andersson (5.3.0, OFL-1.1) via Fontsource - https://fontsource.org
- **Cal Sans font** by Cal.com (5.3.0, OFL-1.1) via Fontsource - https://fontsource.org
- **D0, D1 and D2 diagrams** - Made by the GradPath team

## Datasets

- **UC Class Catalog** (`https://classes.catalyst-services.uc.edu/browse/`) - Owned by the University of Cincinnati. The prototype scraper ignores `robots.txt` right now. The rewritten scraper will check `robots.txt` before each run and only fetch pages that changed (due January 17, 2027). We don't republish the catalog in bulk.
- **Co-op rules and major maps** - Provided by our UC academic advisor for internal GradPath use only. The source CSVs are not published in this repository.
