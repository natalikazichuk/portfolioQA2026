# QA Natali Kazichuk

Interactive QA Portfolio by Natali.

## Concept
QA NK is a portfolio that demonstrates QA skills through an interactive product experience: Bug Hunt, QA Quest, case studies, API testing, AI/LLM evaluation, and QA documentation.

## Current projects
- VeteranJobPortal — primary QA case study ([docs](docs/vjp/README.md): test plan, user stories, test cases, RTM)
- Navkolo — business SaaS, registration/login checklist, user scenarios, API checks ([case study](docs/navkolo/README.md))
- Guru99 Bank — training project: New Customer form test cases, Jira bug reports, requirements checklist ([docs](docs/guru99/README.md))
- Snake Eye — web/data project
- SchoolKingdoms — educational platform ([case study](docs/schoolkingdoms/README.md): bug report SK-BUG-143, [test automation](docs/schoolkingdoms/AUTOMATION.md): Playwright e2e + CI)

## Checklists
Interactive checklists (Ukrainian) that run in the browser and save progress locally. Each one is a preview version: it shows half of the checks in every section.
- [Website testing template](public/checklists/site-testing.html) — 82 of 148 checks shown, 26 sections, functional and non-functional ([live](https://natalikazichuk.github.io/portfolioQA2026/checklists/site-testing.html))
- [Login form](public/checklists/login-form.html) — 40 of 77 checks shown, 10 sections ([live](https://natalikazichuk.github.io/portfolioQA2026/checklists/login-form.html))
- [Registration & login](public/checklists/registration-login.html) — 124 of 237 checks shown, 30 sections ([live](https://natalikazichuk.github.io/portfolioQA2026/checklists/registration-login.html))
- [Google Forms](public/checklists/google-form.html) — 115 of 217 checks shown, 35 sections ([live](https://natalikazichuk.github.io/portfolioQA2026/checklists/google-form.html))

## Bug report samples
- [Request can be sent with an invalid phone number](public/bug-reports/bug-report-phone-validation.pdf): PDF, 1 page, Ukrainian, product name hidden ([live](https://natalikazichuk.github.io/portfolioQA2026/bug-reports/bug-report-phone-validation.pdf))

## Roadmap
- [ ] Portfolio shell
- [ ] Project case studies
- [ ] Bug Hunt
- [ ] Bug Museum
- [ ] QA Lab
- [ ] AI Lab
- [ ] Recruiter Mode
- [ ] Responsive/mobile QA
- [ ] Deployment

## Stack
React + Vite, JavaScript, CSS, JSON data.

## Run locally
```bash
npm install
npm run dev
```

## Deploy (GitHub Pages)
```bash
npm run build   # output in dist/
```
Publish `dist/` (e.g. GitHub Actions or the `gh-pages` branch). Navigation uses URL hashes (`#recruiter`), so direct links work on static hosting.

## Content
Edit `src/data/profile.json` (summary, highlights, tools, CV/GitHub/email links). Contact buttons stay hidden until their URL is set.
