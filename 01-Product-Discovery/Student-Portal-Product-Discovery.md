# Student Portal – Product Discovery Report

**Project:** Frigga Cloud – Product Management Intern Challenge  
**Product analyzed:** Student Portal  
**Repository:** https://github.com/pranavkolhe1415/Student_Portal  
**Analysis tool:** Code0  
**Analysis mode:** Read-only repository analysis  
**Status:** Initial product discovery completed

---

## 1. Executive Summary

Student Portal is an academic and project-collaboration platform designed to connect institutional administrators, faculty/staff, and students through a centralized digital environment.

The platform brings together user management, mentor allocation, classrooms, assessments, project groups, submissions, grading, meetings, messaging, notifications, and AI-assisted task analysis.

The Code0 repository analysis identified the product's main architecture, role-based capabilities, backend modules, database relationships, and primary user journeys.

It also revealed ten potential product improvement opportunities related to security, account lifecycle management, testing, file handling, communication, student productivity, notifications, auditability, AI transparency, and production readiness.

These opportunities are based on repository evidence. Their actual user impact and business priority require further validation.

## 2. Product Purpose and Problem Statement

### 2.1 Product Purpose

The product aims to provide a centralized platform for managing academic activities and collaborative student projects.

It connects three major user groups:

- Administrators responsible for institutional governance.
- Staff responsible for teaching and project supervision.
- Students responsible for learning, assessments, and collaborative work.

### 2.2 Problem Statement

Academic activities are often distributed across separate communication channels and management systems.

This can make it difficult to coordinate classroom activities, track assignments, manage student projects, monitor submissions, communicate with mentors, and maintain visibility into academic progress.

Student Portal addresses this challenge by bringing these workflows into a shared platform with role-based access.

### 2.3 Product Value Proposition

A centralized academic workspace that helps institutions manage users, teaching workflows, project collaboration, student submissions, and communication.

## 3. Target Users and Roles

### 3.1 Administrator

**Primary objective:** Manage institutional users and oversee platform operations.

Confirmed capabilities:

- Create, edit, and delete users.
- Activate and deactivate accounts.
- Bulk-import users through CSV.
- Assign Staff mentors to students.
- View institutional metrics.
- Communicate with Staff.

**Evidence:**
- `server/routes/adminRoutes.js:17-26`
- `client/src/App.jsx:39-47`
- `client/src/pages/AdminUsersPage.jsx:1-220`

### 3.2 Staff / Faculty

**Primary objective:** Manage academic activities and supervise student projects.

Confirmed capabilities:

- Create classrooms and assessments.
- Publish announcements.
- Create or approve problem statements.
- Verify project groups.
- Assign and review tasks.
- Evaluate submissions.
- Schedule meetings and manage meeting minutes.

**Evidence:**
- `server/routes/classroomRoutes.js:23-36`
- `server/routes/groupRoutes.js:17-22`
- `server/routes/taskRoutes.js:17-21`
- `server/routes/submissionRoutes.js:16-19`
- `server/routes/meetingRoutes.js:20-27`

### 3.3 Student

**Primary objective:** Participate in academic activities and complete individual or collaborative work.

Confirmed capabilities:

- Join classrooms using joining codes.
- Participate in assessments.
- Submit academic work.
- Create or join project groups.
- Submit project proposals and deliverables.
- View grades and feedback.
- RSVP to meetings and request rescheduling.

**Evidence:**
- `server/routes/classroomRoutes.js:25-32`
- `server/routes/groupRoutes.js:19-21`
- `server/routes/submissionRoutes.js:17`
- `server/routes/meetingRoutes.js:22-24`
- `client/src/pages/TodoPage.jsx`

**Terminology observation:** The code consistently uses the role `Staff`, while the product may refer to faculty. Confirm whether these terms should be standardized.

## 4. Product Architecture

### 4.1 Frontend Architecture

The application uses React and provides role-aware pages for administrators, staff, and students.

Major frontend pages:

| Route | Purpose | Component |
|---|---|---|
| `/login` | User authentication | `LoginPage.jsx` |
| `/` | Role-aware dashboard | `DashboardPage.jsx` |
| `/admin/users` | User and mentor management | `AdminUsersPage.jsx` |
| `/messages` | Admin/Staff messaging | `MessagesPage.jsx` |
| `/classroom` | Classroom listing | `ClassroomPage.jsx` |
| `/classroom/:id` | Classroom details | `ClassroomDetailPage.jsx` |
| `/todo` | Student task list | `TodoPage.jsx` |
| `/assessments/:assessmentId` | Assessment and submission | `AssessmentDetailPage.jsx` |
| `/groups` | Project groups | `GroupsPage.jsx` |
| `/groups/:id` | Group workspace | `GroupWorkspacePage.jsx` |
| `/tasks` | Problem statements and proposals | `TasksPage.jsx` |
| `/submissions` | Deliverables and grading | `SubmissionsPage.jsx` |
| `/meetings` | Meeting management | `MeetingsPage.jsx` |

**Evidence:** `client/src/App.jsx:22-119`

### 4.2 Backend Architecture

The backend uses Express and separates application capabilities into route modules.

| Backend module | Responsibility |
|---|---|
| `authRoutes.js` | Authentication and user identity |
| `adminRoutes.js` | User administration |
| `classroomRoutes.js` | Classrooms and assessments |
| `groupRoutes.js` | Project group management |
| `taskRoutes.js` | Tasks and proposals |
| `submissionRoutes.js` | Deliverables and grading |
| `meetingRoutes.js` | Meetings and minutes |
| `notificationRoutes.js` | Notifications |
| `messageRoutes.js` | Admin/Staff messaging |
| `socket.js` | Real-time messaging and presence |

API mounting is defined in `server/server.js:68-76`.

### 4.3 Authentication and Authorization

The backend uses JWT authentication and role-authorization middleware.

This separates identity verification from permission checks.

**Evidence:** `server/middleware/auth.js:39-94`

The frontend also applies role restrictions through route-level checks in `client/src/App.jsx:22-119`.

### 4.4 Supporting Services

The repository also includes:

- Local and S3-compatible file storage: `server/services/storageService.js`
- AI-assisted task analysis: `server/services/aiService.js`
- Socket.IO real-time messaging and presence: `server/socket.js`

These services extend the platform beyond basic classroom and submission management.

## 5. Database Models and Relationships

The repository contains several interconnected MongoDB/Mongoose entities.

| Entity | Relationship and responsibility |
|---|---|
| User | Contains user identity, role, and assigned mentor reference |
| Classroom | Owned by a Staff member and contains enrolled students |
| Assessment | Belongs to a classroom and teacher |
| AssessmentSubmission | Connects an assessment, classroom, and student |
| Task | Can reference an individual student or project group |
| Submission | Stores deliverables associated with tasks |
| Group | Maintains leader, members, mentor, verifier, and verification status |
| Meeting | Connects organizers, groups, attendees, and rescheduling requests |
| MessageThread | Connects one Staff member and one Admin |
| Message | Stores sender, recipient, delivery, and read status |
| Notification | Stores recipient, sender, entity link, and metadata |

### Important Relationships

1. User → assignedMentor: A student can reference an assigned Staff mentor.
2. User → Classroom: Staff owns classrooms, while students are enrolled.
3. Classroom → Assessment: Assessments belong to classrooms.
4. Assessment → AssessmentSubmission: A student submits work for an assessment.
5. User/Group → Task: Tasks can be assigned to individuals or groups.
6. Task → Submission: Deliverables are connected to tasks.
7. Group → Members: Groups maintain membership and verification information.
8. Meeting → Group/User: Meetings connect organizers, groups, and attendees.
9. MessageThread → Staff/Admin: Messaging threads connect these roles.
10. Notification → Recipient: Notifications belong to individual recipients.

**Evidence:**

- `server/models/User.js:50-55`
- `server/models/Classroom.js:38-53`
- `server/models/Assessment.js:25-37`
- `server/models/AssessmentSubmission.js:26-66`
- `server/models/Task.js:40-79`
- `server/models/Submission.js:20-66`
- `server/models/Group.js:23-73`
- `server/models/Meeting.js:78-132`
- `server/models/MessageThread.js:3-34`
- `server/models/Message.js:3-40`
- `server/models/Notification.js:3-39`

## 6. Main User Journeys

### 6.1 Administrator Journey

1. Sign in to the platform.
2. View the institutional dashboard.
3. Manage user accounts.
4. Bulk-import users.
5. Assign mentors to student cohorts.
6. Open the Staff communication inbox.
7. Communicate with faculty/staff.

**Evidence:**
- `client/src/pages/AdminUsersPage.jsx:67-219`
- `server/routes/adminRoutes.js:19-26`

### 6.2 Staff Journey

1. Sign in and view the academic/project dashboard.
2. Create or manage classroom activities.
3. Publish announcements and create assessments.
4. Create or approve problem statements.
5. Verify project groups.
6. Evaluate student submissions.
7. Schedule meetings and finalize minutes.

**Evidence:**
- `server/routes/classroomRoutes.js:23-36`
- `server/routes/taskRoutes.js:17-21`
- `server/routes/groupRoutes.js:20-22`
- `server/routes/submissionRoutes.js:18-19`
- `server/routes/meetingRoutes.js:20-27`

### 6.3 Student Journey

1. Sign in and view classrooms and tasks.
2. Join a classroom using a joining code.
3. Complete assessments and submit work.
4. Create or join a project group.
5. Submit project proposals and deliverables.
6. View grades and feedback.
7. RSVP to meetings or request rescheduling.

**Evidence:**
- `server/routes/classroomRoutes.js:25-32`
- `server/routes/groupRoutes.js:19-21`
- `server/routes/submissionRoutes.js:17`
- `server/routes/meetingRoutes.js:22-24`
- `client/src/pages/TodoPage.jsx`

## 7. Product Improvement Opportunities

The following opportunities were identified through Code0 repository analysis.

### 7.1 Improve Security and Production Configuration

**Observation:** JWT fallback secrets and session-expiry defaults are embedded in application configuration.

**Evidence:**
- `server/middleware/auth.js:3-5, 35-42`
- `server/socket.js:5-6`
- `server/.env.example:3-4`

**Opportunity:**
- Require explicit production secrets.
- Introduce a documented session policy.
- Evaluate refresh-token support.
- Improve secret-management practices.

**Validation required:** Confirm security and session-management requirements.

### 7.2 Review and Automate Inactivity-Based Account Deactivation

**Observation:** The middleware applies different inactivity periods to Students and Staff.

**Evidence:** `server/middleware/auth.js:7-36`

**Opportunity:**
- Make inactivity rules configurable.
- Notify users before deactivation.
- Provide administrator override and reactivation workflows.
- Consider holidays and approved leave.

**Validation required:** Confirm how inactivity is measured and what exemptions are needed.

### 7.3 Introduce an Automated Test Suite

**Observation:** The package manifests do not define test scripts or testing frameworks.

**Evidence:**
- `server/package.json:5-25`
- `client/package.json:5-25`

**Opportunity:**
- Add backend API tests.
- Test role-based authorization.
- Test submission and group workflows.
- Add frontend route and component tests.
- Add regression checks to the development workflow.

### 7.4 Improve File Upload Security and Storage

**Observation:** Local uploads are exposed through `/uploads`, and upload validation includes extension-based checks and a 25 MB limit.

**Evidence:**
- `server/server.js:54-55`
- `server/middleware/upload.js:3-44`
- `server/services/storageService.js:28-69`

**Opportunity:**
- Verify actual file MIME types.
- Consider malware scanning.
- Use private storage and signed URLs where appropriate.
- Introduce storage quotas and lifecycle cleanup.
- Improve file access permissions.

**Validation required:** Confirm the intended production storage approach.

### 7.5 Extend Messaging to Students

**Observation:** Messaging routes currently restrict access to Admin and Staff.

**Evidence:**
- `server/routes/messageRoutes.js:15-19`
- `client/src/App.jsx:48-56`

**Opportunity:**
- Explore student-to-staff messaging.
- Add controlled communication permissions.
- Consider mentor-specific communication.
- Introduce message reporting and moderation if required.

**Validation required:** Confirm whether student messaging is intentionally excluded or planned.

### 7.6 Build a Unified Student Activity Timeline

**Observation:** Classroom activities, project tasks, submissions, meetings, and notifications are represented across separate entities and pages.

**Evidence:**
- `client/src/App.jsx:51-119`
- `server/models/Submission.js`
- `server/models/AssessmentSubmission.js`
- `server/models/Notification.js`

**Opportunity:**
- Combine important student activities in a chronological view.
- Highlight upcoming deadlines.
- Identify overdue work.
- Display submission and feedback updates.
- Show meeting reminders and important announcements.

### 7.7 Add Notification Channels and Preference Controls

**Observation:** Notifications are stored with read/unread state, but additional delivery channels and user preference controls are not visible in the reviewed implementation.

**Evidence:**
- `server/models/Notification.js:3-39`
- `server/routes/notificationRoutes.js`

**Opportunity:**
- Introduce email or push notifications where appropriate.
- Allow users to configure notification preferences.
- Add notification categories.
- Provide daily or weekly digests.

**Validation required:** Identify which channels and notification types users actually need.

### 7.8 Add Audit Logging for Administrative Actions

**Observation:** Sensitive actions such as user management and grade locking exist, but a dedicated audit model or governance event stream was not visible in the reviewed code.

**Evidence:**
- `server/routes/adminRoutes.js:21-26`
- `server/models/Submission.js:66-82`

**Opportunity:**
- Record important administrative actions.
- Capture actor, action, timestamp, and affected entity.
- Provide searchable audit history.
- Support accountability and incident investigation.

**Validation required:** Confirm retention, reporting, and institutional compliance requirements.

### 7.9 Improve AI Task Analysis Transparency and Accuracy

**Observation:** AI analysis includes heuristic/fallback behavior, and Ollama JSON parsing is best-effort.

**Evidence:**
- `server/services/aiService.js:6-7`
- `server/services/aiService.js:29-63`
- `server/services/aiService.js:65-83`

**Opportunity:**
- Show analysis confidence or limitations.
- Allow Staff to review AI suggestions.
- Track prompt and model versions.
- Support configurable evaluation rubrics.
- Clearly distinguish AI recommendations from final academic decisions.

**Validation required:** Confirm whether AI is advisory or can influence grading and approval.

### 7.10 Separate Demo and Seed Behavior from Production Startup

**Observation:** Demo credentials and placeholder upload files are seeded, and startup behavior can populate an empty database.

**Evidence:**
- `README.md:20-29`
- `server/server.js:38-52, 80-85`
- `server/seed.js`

**Opportunity:**
- Separate seed scripts from application startup.
- Prevent demo accounts from being created in production.
- Require explicit production initialization.
- Document environment-specific setup.

## 8. Initial Product Prioritization

This is an initial product-management assessment, not a measured prioritization based on customer research.

| Opportunity | Potential impact | Initial priority |
|---|---|---|
| Security and production configuration | High | P0 |
| File-upload security | High | P0 |
| Automated testing | High | P1 |
| Audit logging | High | P1 |
| Student activity timeline | High | P1 |
| Notification preferences | Medium–High | P1 |
| Inactivity policy improvements | Medium–High | P1 |
| AI analysis transparency | Medium–High | P1 |
| Student messaging | Medium | P2 |
| Seed and demo separation | High for production readiness | P0 |

Priorities should be revisited after validating user needs, business impact, implementation effort, and risk.

## 9. Confirmed Findings vs. Assumptions

### Confirmed by Repository Evidence

- The platform supports Admin, Staff, and Student roles.
- The application contains role-aware frontend routes.
- Backend routes cover classroom, group, task, submission, meeting, messaging, and notification workflows.
- The database contains interconnected academic and collaboration models.
- JWT authentication and role authorization are implemented.
- Socket.IO and AI-related services are present in the repository.
- The package manifests reviewed do not define automated test scripts or test frameworks.

### Requires Further Validation

- Whether Student messaging is required.
- Whether inactivity-based deactivation matches institutional policy.
- Which notification channels users prefer.
- Whether AI recommendations can influence academic decisions.
- Audit-log retention and regulatory requirements.
- Mobile responsiveness priorities.
- Whether demo accounts should be available in any deployed environment.
- Whether Staff and Faculty should be treated as equivalent terminology.

## 10. Product Discovery Recommendations

Based on the initial repository review, the following areas deserve further investigation:

1. Interview students to understand how they track deadlines and academic activities.
2. Interview Staff to understand submission evaluation and communication challenges.
3. Interview administrators to understand governance and audit requirements.
4. Validate the security and file-storage requirements for production.
5. Observe actual notification usage and communication workflows.
6. Evaluate the usefulness and trustworthiness of AI-generated task analysis.
7. Test the main journeys for all three user roles.
8. Measure workflow completion time and user friction before proposing major changes.

## 11. Code0 Usage and Methodology

Code0 was used to explore the repository and identify relationships between source files.

The analysis included:

- Repository discovery and overview.
- Dependency mapping.
- Reading frontend and backend files.
- Inspecting API route definitions.
- Exploring database models and relationships.
- Searching for TODO, FIXME, placeholder, mock, and fallback references.
- Checking package manifests for test tooling.
- Reviewing role-based workflows.

The analysis was performed in read-only mode. Code0 reported that no project files were modified.

The report uses source-file paths and line references to make findings traceable.

## 12. Conclusion

Student Portal provides a broad foundation for academic management and student collaboration through role-based workflows.

The initial Code0 analysis identified ten potential product opportunities. The most promising areas for deeper product investigation include student productivity, security, file management, automated quality assurance, notification experience, and administrative traceability.

The next stage should validate user problems and compare the expected product value of these opportunities before selecting features for detailed proposals and PRD development.

---

**Document status:** Initial Product Discovery  
**Next deliverable:** Prioritized Product Improvement Backlog and Three Feature Proposals