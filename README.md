# Frigga Cloud Labs — Software Developer Intern Technical Assessment

- **Assessment Submission Hub:** `https://github.com/pranavkolhe1415/frigga-software-developer-intern-challenge`
- **Application Source Repository:** `https://github.com/pranavkolhe1415/Student_Portal`
- **Feature Branch & Pull Request:** [`feature/student-portal-improvements` — PR #1 (`feat: Add Unified Student Activity Timeline`)](https://github.com/pranavkolhe1415/Student_Portal/pull/1)

---

## Repository Roles

This assessment uses two linked GitHub repositories so that historical discovery/planning records remain preserved separately from the production MERN application codebase:

| Repository | Role | Purpose |
|---|---|---|
| **[frigga-software-developer-intern-challenge](https://github.com/pranavkolhe1415/frigga-software-developer-intern-challenge)** *(this repository)* | **Software Developer Intern Assessment Submission Hub** | Serves as the central submission entry point and preserves earlier product discovery and prioritization artifacts (`01-Product-Discovery/`, `02-Product-Prioritization/`). |
| **[Student_Portal](https://github.com/pranavkolhe1415/Student_Portal)** | **Application Source Repository** | Contains the full-stack MERN codebase (`client/` + `server/`), the **My Activity** feature (`feature/student-portal-improvements`), automated unit tests, API/QA/deployment/interview docs, Code0 log, and verified screenshots. |

> **Note:** `/Student_Portal/` is intentionally gitignored in this hub repository so each repository maintains an independent Git history.

---

## Current Software Developer Intern Assessment (`Student_Portal`)

All active engineering work, verification evidence, and documentation for the Software Developer Intern technical assessment live on branch **`feature/student-portal-improvements`** in **[pranavkolhe1415/Student_Portal](https://github.com/pranavkolhe1415/Student_Portal/tree/feature/student-portal-improvements)** (PR [#1](https://github.com/pranavkolhe1415/Student_Portal/pull/1)):

- **Implemented Feature — My Activity:** Student-only `/my-activity` timeline (`client/src/pages/MyActivityPage.jsx`) backed by `GET /api/student/timeline` (`server/controllers/studentController.js`, `server/routes/studentRoutes.js`, `server/services/timelineService.js`), aggregating **Assessments**, **Project Submissions**, and **Meetings (`STAFF_STUDENT`)** with strict student scoping, status/type filtering, date grouping, and Base64URL cursor pagination.
- **Documentation & Verification Package (in `Student_Portal/docs/`):**
  - `README.md` — Project overview, setup, MongoDB integration, API summary, screenshots & Code0 overview
  - `docs/TECHNICAL_ASSESSMENT.md` — Architecture, decisions, privacy controls & scalability limitations
  - `docs/API_DOCUMENTATION.md` — Implemented REST endpoints, parameters, payloads & error codes
  - `docs/TESTING_REPORT.md` — `27/27` `node --test` unit test results, `vite build`, live API & browser verification
  - `docs/MANUAL_TEST_CASES.md` — Executed and non-executed manual QA test matrix
  - `docs/CODE0_DEVELOPMENT_LOG.md` — Honest log of Code0-assisted analysis vs. independent implementation & testing
  - `docs/DEPLOYMENT_GUIDE.md` — Deployment readiness audit & Docker/cloud instructions
  - `docs/INTERVIEW_PREPARATION.md` — Architecture walkthrough & technical interview Q&A
  - `docs/SUBMISSION_CHECKLIST.md` — Final Frigga Cloud Labs verification checklist
  - `docs/screenshots/` — Genuine screenshots from the running app and PR `#1`

---

## Preserved Historical Artifacts (Pre-Implementation Discovery Phase)

The folders tracked in this hub repository are **preserved historical artifacts** from the earlier repository discovery and opportunity-prioritization phase that motivated the **Unified Student Activity Timeline** (`My Activity`) feature. They are retained unchanged for provenance and are distinct from the current Software Developer Intern implementation and QA deliverables in `Student_Portal`:

- `01-Product-Discovery/Student-Portal-Product-Discovery.md` — Historical read-only Code0 repository discovery report (from the earlier product discovery phase).
- `02-Product-Prioritization/Product-Improvement-Backlog.md` — Historical improvement backlog (`F01`–`F10`) that prioritized the Unified Student Activity Timeline for subsequent engineering execution.
