# Frigga Cloud — Software Developer Intern Technical Assessment

**Assessment Submission Hub:** `https://github.com/pranavkolhe1415/frigga-software-developer-intern-challenge`  
**Application Source Repository:** `https://github.com/pranavkolhe1415/Student_Portal`  
**Feature Branch:** `feature/student-portal-improvements`  
**Open Pull Request:** https://github.com/pranavkolhe1415/Student_Portal/pull/1  

> **Repository Separation:** This repository (`frigga-software-developer-intern-challenge`) is the **Assessment Submission Hub**, while **`Student_Portal`** contains the actual full-stack MERN application source code, tests, engineering documentation, and screenshots. (`/Student_Portal/` is gitignored here so both repositories keep clean, independent histories.)

---

## 1. Assessment Overview & Feature Selected

**Student Portal** is an enterprise academic governance and project collaboration platform connecting **Admins**, **Staff (Faculty)**, and **Students** across classrooms, assessments, project groups, dual-path problem statements, versioned deliverables, real-time messaging, and collaborative meetings with locked Minutes of Meeting (MOM).

### Problem & Feature Selected: **My Activity** (Unified Student Activity Timeline)
Student responsibilities were previously spread across separate pages (`/classroom`, `/todo`, `/submissions`, `/meetings`). The **My Activity** feature adds a student-only chronological timeline at `/my-activity` backed by `GET /api/student/timeline`, unifying **Assessments**, **Project Submissions**, and **Meetings (`STAFF_STUDENT`)** with deterministic status classification, filtering, date grouping, and cursor pagination.

---

## 2. Technology Stack

- **Frontend:** React 18, React Router DOM 6, Vite 6, Lucide React, GSAP, Framer Motion, Socket.IO Client, Vanilla CSS3
- **Backend:** Node.js, Express.js 4, Mongoose 8, JWT (`jsonwebtoken`), `bcryptjs`, `multer`, `csv-parse`, Socket.IO 4, `@aws-sdk/client-s3`
- **Database:** MongoDB (11 Mongoose schemas)
- **Testing:** Node.js built-in test runner (`node --test`)

---

## 3. Key Implementation Details (`Student_Portal`)

- **Student-Only Access & Navigation:** `/my-activity` is placed immediately after **To-Do** in `client/src/components/layout/AppShell.jsx` and guarded by `ProtectedRoute roles={['Student']}` in `client/src/App.jsx` and `protect, authorize('Student')` in `server/routes/studentRoutes.js`. Admin and Staff navigation remains unchanged.
- **Zero New Database Models:** `server/controllers/studentController.js` queries existing `Classroom`, `Assessment`, `AssessmentSubmission`, `Submission`, `Task`, `Group`, and `Meeting` models in parallel and restricts fields via `.select()` projections.
- **Pure Domain Service (`server/services/timelineService.js`):** Encapsulates status mapping (`Upcoming`, `Overdue`, `Completed`, `Past`, `Cancelled`), normalization, multi-bucket deterministic sorting (`Overdue` → `Upcoming` → `Completed`/`Past`/`Cancelled`), and Base64URL cursor pagination (`{ bucket, sortValue, uniqueKey }`).
- **Privacy & Security:** Student identity comes strictly from `req.user._id`; private comments, class comments, file payloads, grades, feedback, attendee arrays, and MOM contents are excluded from timeline responses.

---

## 4. Testing Summary

- **Backend Unit Tests (`npm --prefix server test` / `node --test`):** **27 / 27 passed** (`0` failed, `0` skipped) covering `timelineService.js` status rules, normalization, filters, ordering, cursor pagination, and invalid input rejection.
- **Static & Route Checks:** `node --check` passed on all `server/**/*.js` files; all 10 Express route modules verified.
- **Frontend Production Build (`npm --prefix client run build`):** **Passed** (`vite build`, `2006` modules, `8.84s`).
- **Live API & Browser Verification:** Verified `/api/health` (`200`), unauthenticated `401`, Admin/Staff `403`, Student `200` filter/validation/cursor pagination against MongoDB, Student/Admin/Staff route isolation, mobile responsive layout (`390x844`, `0` horizontal overflow), and `0` browser console/network errors. *(Note: automated controller/MongoDB integration tests and frontend unit tests are not yet automated; details are in `Student_Portal/docs/TESTING_REPORT.md`.)*

---

## 5. Screenshots / Demo Evidence

*(Local execution is required; no public cloud deployment is active.)*

Verified screenshots are published in **`Student_Portal`** on branch `feature/student-portal-improvements`:
- [Student Dashboard & Sidebar](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/docs/screenshots/student-dashboard.png)
- [My Activity — All View](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/docs/screenshots/my-activity-all.png)
- [My Activity — Completed Filter](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/docs/screenshots/my-activity-completed-filter.png)
- [Pull Request #1](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/docs/screenshots/github-pr-1.png)

---

## 6. Technical Engineering Evidence

The development process is documented across three distinct stages (without rewriting earlier planning specs):

1. **Code0-Assisted Codebase Exploration (Read-Only Baseline):** [`01-Product-Discovery/Student-Portal-Product-Discovery.md`](01-Product-Discovery/Student-Portal-Product-Discovery.md) — Maps the existing MERN routes, RBAC middleware (`server/middleware/auth.js`), 11 Mongoose models, role workflows, and initial code-quality/security findings.
2. **Pre-Implementation Technical Specification:** [`05-Technical-Feasibility/Final-Technical-Specification.md`](05-Technical-Feasibility/Final-Technical-Specification.md) — Pre-implementation feasibility, schema/privacy review, status-rule analysis, and API/UI plan prepared before writing the feature code (preserved unchanged as historical pre-implementation evidence; it originally proposed a `{ sortAt, id, status, type }` cursor).
3. **Final Implementation (`Student_Portal` on `feature/student-portal-improvements`):** The final implemented code diverges cleanly from the earlier specification where engineering improvements were needed—specifically, `server/services/timelineService.js` (`encodeCursor`) implements a bucketed `{ bucket, sortValue, uniqueKey }` Base64URL cursor and deterministic multi-bucket sort (`Overdue` → `Upcoming` → `Completed`/`Past`/`Cancelled`). See [`docs/TECHNICAL_ASSESSMENT.md`](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/docs/TECHNICAL_ASSESSMENT.md) and [`docs/CODE0_DEVELOPMENT_LOG.md`](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/docs/CODE0_DEVELOPMENT_LOG.md) for the complete comparison and independent verification log.

---

## 7. Known Limitations

- **In-Memory Pagination Scalability:** `GET /api/student/timeline` fetches all privacy-scoped records for the student and sorts/paginates them in memory before slicing rather than using database-level cross-collection pagination.
- **Coarse Deep Links for Submissions/Meetings:** Cards navigate to `/submissions` and `/meetings` because entity-specific `/submissions/:id` and `/meetings/:id` routes do not exist yet.
- **Demo DB Coverage:** The seeded `student@portal.edu` demo account currently has `0` enrolled classrooms in the local/configured database, so Assessment and Overdue card behavior was verified via unit tests rather than populated Assessment UI records.

---

## 8. Documentation Index & Local Setup

Full setup instructions, `.env.example` variables, and MongoDB prerequisites are documented in the **[Student_Portal README](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/README.md)**, alongside:
- [`docs/TECHNICAL_ASSESSMENT.md`](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/docs/TECHNICAL_ASSESSMENT.md)
- [`docs/API_DOCUMENTATION.md`](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/docs/API_DOCUMENTATION.md)
- [`docs/TESTING_REPORT.md`](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/docs/TESTING_REPORT.md)
- [`docs/MANUAL_TEST_CASES.md`](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/docs/MANUAL_TEST_CASES.md)
- [`docs/CODE0_DEVELOPMENT_LOG.md`](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/docs/CODE0_DEVELOPMENT_LOG.md)
- [`docs/DEPLOYMENT_GUIDE.md`](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/docs/DEPLOYMENT_GUIDE.md)
- [`docs/INTERVIEW_PREPARATION.md`](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/docs/INTERVIEW_PREPARATION.md)
- [`docs/SUBMISSION_CHECKLIST.md`](https://github.com/pranavkolhe1415/Student_Portal/blob/feature/student-portal-improvements/docs/SUBMISSION_CHECKLIST.md)

---

## 9. Archived Historical Materials (Pre-Implementation Discovery Phase)

The folders below are **archived historical artifacts** from an earlier Product Management discovery and prioritization exercise that preceded and motivated this Software Developer Intern implementation. They are preserved untouched for reference and are distinct from the current Software Developer Intern deliverables in `Student_Portal`:

- [`01-Product-Discovery/Student-Portal-Product-Discovery.md`](01-Product-Discovery/Student-Portal-Product-Discovery.md)
- [`02-Product-Prioritization/Product-Improvement-Backlog.md`](02-Product-Prioritization/Product-Improvement-Backlog.md)
