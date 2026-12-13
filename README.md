<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="Muhammad Nawwar Khadafi, Backend Web Engineering and Automated Data Pipelines" src="assets/hero-light.svg" width="100%">
</picture>

<br>

<img src="cat.png" width="84" align="right" alt="Muhammad Nawwar Khadafi mascot">

Applied Bachelor (D4) Informatics Engineering student at Politeknik Negeri Lhokseumawe (5th semester, GPA `3.77/4.00`). I build Django web applications and Python extraction pipelines where data integrity, auditability, and predictable state transitions matter.

Currently working as a **Research Assistant** on regional government financial data extraction and governance (since March 2025), reconciling Indonesian local government balance sheets and budgets for macroeconomic research.

[LinkedIn](https://www.linkedin.com/in/muhammadnawwarkhadafi/) · [Email](mailto:khadafimuhammadnawwar@gmail.com) · [Public Repositories](https://github.com/khadafimuhammadnawwar?tab=repositories)

<br clear="right">

---

## Selected engineering work

### Internship Management Information System (SIM Magang), PNL `Private repository`

Web platform built for the Department of ICT at Politeknik Negeri Lhokseumawe to handle student internship applications from initial draft to company acceptance across three campus offices (Department, Career Development Center, and Rectorate).

- **Sequential approval state machine:** 4-tier review order (Coordinator, Head of Study Program, Department Secretary, Department Head) enforced server-side with `django-fsm-2`, atomic `select_for_update` row locking, and an append-only audit trail.
- **In-browser PDF Review Studio:** Local vendored Mozilla `PDF.js` v3.11.174 paired with an HTML5 canvas annotation layer so reviewers mark revisions digitally and students print only one final copy for wet signatures.
- **Document and access hardening:** Private UUID storage, SHA-256 checksums, `pypdf` active-content filtering, login rate limiting, object-level permission checks, and a PostgreSQL partial unique index enforcing one active proposal per student.
- **Verification:** `179` passing automated Django tests covering workflow transitions, illegal state jumps, and role permission matrices.

`Python` `Django 6.1` `PostgreSQL 16` `HTMX` `Alpine.js` `Tailwind CSS` `PDF.js` `django-fsm-2` `pypdf`

---

### Regional Government Fixed Assets Extraction System (LKPD PDF to Excel) `Private repository`

Automated Python pipeline replacing manual data entry for Indonesian regional government financial reports (BPK RI LKPD), extracting 7 fixed-asset accounts across `1,600+` PDF documents from 34 provinces into standardized Excel workbooks.

- **Three-tier extraction engine:** Combines text parsing, spatial coordinate matching, and OCR fallback to handle inconsistent regional report layouts.
- **Deterministic checksum gate:** Verifies extracted subtotals against official balance sheet totals within a maximum `IDR 1` variance and routes edge cases to a manual review queue rather than guessing numbers.
- **Traceability and accuracy:** Populated `3,034` of `3,042` target rows (`99.74%`), writing cell-level audit notes linking every value back to its source PDF filename and page number.
- **Verification:** `148` automated `Pytest` cases guarding financial table edge cases and protected templates.

`Python` `PyMuPDF` `pdfplumber` `OpenPyXL` `Pandas` `Pytest`

---

### Digital Education Platform (E-Learning) `Private repository`

Modular Django and PostgreSQL platform supporting structured course catalogs, user accounts, and paid subscription access for regional learners.

- **Automated billing:** Midtrans Snap API and QRIS integration with signature-verified webhook handlers to activate and renew enrollments automatically.
- **Adaptive media delivery:** Cloudinary HLS streaming configuration so video lessons remain usable on slower regional connections.

`Python` `Django` `PostgreSQL` `Midtrans API` `Cloudinary HLS` `Tailwind CSS`

---

## System architecture overview

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg">
  <img alt="Architecture overview of SIM Magang sequential approval flow and LKPD 3-tier PDF extraction pipeline" src="assets/architecture-light.svg" width="100%">
</picture>

---

## Technical stack

| Layer | Tools & Technologies |
| :--- | :--- |
| **Languages** | Python, SQL, JavaScript, HTML5, CSS3 |
| **Web & UI** | Django, HTMX, Alpine.js, Tailwind CSS, Mozilla PDF.js |
| **Data & Documents** | Pandas, PyMuPDF, pdfplumber, OpenPyXL, pypdf, Excel |
| **Databases & Infrastructure** | PostgreSQL, Git, GitHub, Docker, Linux (CLI), Postman |
| **Integrations & Security** | Midtrans API (Snap / QRIS), Cloudinary (HLS), Argon2, SHA-256, `django-fsm-2` |
| **Testing & Architecture** | Pytest, Django TestCase, OOP, REST API Integration, Agile |

---

## Public repositories

Selected open repositories you can inspect directly (core campus and research systems above remain private to protect institutional and financial datasets; walkthroughs available on request):

| Repository | Summary |
| :--- | :--- |
| [uibot-builder](https://github.com/khadafimuhammadnawwar/uibot-builder) | Conversational interface generator built with Astro and React for rendering dynamic UI from natural language prompts. |
| [interactive-ai-chatbot](https://github.com/khadafimuhammadnawwar/interactive-ai-chatbot) | AI chat workspace supporting structured bidirectional text and interactive UI components. |

---

## Certifications & training

- **Revolusi Deployment: Secure Cloud & AI Assist**, CODEPOLITAN (2026)
- **Case Study Bootcamp Data Analyst with SQL & Python**, DQLab (2026)
- **Case Study Bootcamp Machine Learning & AI for Beginner**, DQLab (2026)
- **Junior Web Developer**, Indonesian Professional Certification Authority / BNSP (2025)
