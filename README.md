# Beyond the Road Toll
Who ends up in hospital after Australian road crashes, 2011–2021.
COS30045 Data Visualisation Project, Semester 2 2026, Swinburne University of Technology.
- **Team:** Group 7
- **Members:** Michelle Mei Xuan Tan (104394341), Darrien Man Rui Chan (104393704)
- **Live site:** https://dv-assignment-road-injury-vis.vercel.app
## About
An interactive data story, built with D3.js v7, about people hospitalised after road crashes in Australia. It answers five questions: the national trend, road user types, age and sex, states and territories, and First Nations Peoples.
Data sources:
- Bureau of Infrastructure and Transport Research Economics (BITRE), Hospitalised Injury, https://www.bitre.gov.au/publications/ongoing/hospitalised-injury
- Australian Bureau of Statistics (ABS), National, state and territory population (June estimated resident population, 2011–2021), used for rates per 100,000 people
## Folder structure
| Folder | Contents |
|---|---|
| `index.html` | Home page (intro, About the data, links to each question) |
| `pages/` | One page per question (`trend`, `road-users`, `age-sex`, `states`, `first-nations`) |
| `css/` | Stylesheet |
| `js/` | D3 chart code (one file per chart, shared helpers in `main.js`) |
| `data/raw/` | Original BITRE workbooks, Data Dictionary and ABS population file (unchanged) |
| `data/processed/` | 7 CSV files exported from KNIME for D3 |
| `knime/` | KNIME workflow export (.knwf) |
| `docs/` | Wireframes and storyboard |
## Run locally
D3 loads CSV files with `fetch`, so open the site through a local server, not by double-clicking `index.html`:
- VS Code: install the **Live Server** extension, then right-click `index.html` and choose **Open with Live Server**, or
- Terminal: `python -m http.server 8000`, then open http://localhost:8000
## How we work
- One branch per task, then a pull request merged into `main`.
- Vercel redeploys automatically when `main` changes.
## Generative AI use
Generative AI use is declared in Appendix A of the Design Book.