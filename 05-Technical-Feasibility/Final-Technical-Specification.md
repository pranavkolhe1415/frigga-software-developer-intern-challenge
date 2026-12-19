A. Final Product Scope
Confirmed MVP scope

A Student-only /my-activity route.
A Student-only sidebar entry placed immediately after To-Do.
Three activity types:
Assessment
Project Submission
Meeting
Status views:
All
Upcoming
Overdue
Completed
Optional type filter:
Assessment
Submission
Meeting
Date-grouped cards.
Dedicated GET /api/student/timeline endpoint.
Server-normalized, cursor-paginated response.
Existing UI primitives and CSS variables reused.
Explicit exclusions remain in effect

Tasks/problem statements
Raw notifications
Classroom announcements
Calendar-first presentation
Real-time updates
Persisted filters
New timeline database model
Entity-detail routes are not to be invented for this MVP without a separate implementation scope.
Confirmed routing evidence

Existing ProtectedRoute supports role-based access and redirects unauthorized users.
client/src/App.jsx:22-31
Existing routes are declared explicitly before the wildcard redirect.
client/src/App.jsx:34-119
/my-activity can fit without changing router architecture.
The wildcard route only handles unmatched paths.
client/src/App.jsx:119-120
Confirmed navigation evidence

NAV_ITEMS is role-filtered by item.roles.
client/src/components/layout/AppShell.jsx:26-32
The sidebar renders only links applicable to the authenticated role.
client/src/components/layout/AppShell.jsx:137-192
A Student-only item therefore cannot affect Admin or Staff navigation.
---

B. User Stories
As a Student, I want to see assessments, project submissions, and meetings in one chronological view.
As a Student, I want to distinguish upcoming, overdue, and completed activities.
As a Student, I want to filter by activity type.
As a Student, I want to open the relevant existing page for an activity.
As a Student, I want date grouping so I can understand what is due or scheduled soon.
As a Student, I want pagination so the page remains usable as activity history grows.
As a Student, I want clear loading, empty, error, and filtered states.
As a Student, I want accessible controls and screen-reader-readable status and dates.
---

C. Functional Requirements
The endpoint must require authentication and return 403 for non-Students.
Assessment items must come only from classrooms where the user is enrolled.
Project-submission items must come only from submissions owned directly by the student or by a group containing the student.
Meeting items must come only from STAFF_STUDENT meetings whose attendee list contains the student.
The backend must normalize all types into one response shape.
The response must use one stable cursor format and sort order.
The frontend must not merge raw APIs in the initial MVP.
The timeline must show date headings and cards.
Status must be server-calculated.
“All” must include appropriate past-dated items without misclassifying them as completed.
The route must be available only to Students.
Deep links must map only to existing frontend destinations.
Confirmed existing route behavior

/todo is Student-only.
client/src/App.jsx:69-77
Assessment detail accepts Staff or Student but independently verifies enrollment for Students.
client/src/App.jsx:90-98
server/controllers/classroomController.js:346-388
/submissions accepts Staff or Student.
client/src/App.jsx:112-116
/meetings is available to all protected roles.
client/src/App.jsx:117-119
---

D. Status Calculation Rules
Assessment
Source fields

Assessment: title, instructions, dueDate, maxPoints, createdAt, updatedAt
AssessmentSubmission: status, turnedInAt, marks, feedback, gradedAt
Evidence:
server/models/Assessment.js:25-66
server/models/AssessmentSubmission.js:26-66
Rules

textif submission.status in ["Turned In", "Graded"]:
    status = "Completed"

else if dueDate < now:
    status = "Overdue"

else:
    status = "Upcoming"
Display sub-status:

Graded → "Graded"
Turned In → "Submitted"
Missing after deadline → "Overdue"
Otherwise → "Assigned"
The existing To-Do implementation confirms the core calculation:

Turned In or Graded is done.
An incomplete item past due is missing.
Evidence: server/controllers/classroomController.js:318-337
Important: Past deadline + Turned In/Graded is Completed, never Overdue.

Project Submission
Source fields

Submission: status, versions, latestSubmittedAt, marks, feedback, evaluatedAt
Task: title, deadline, mode, proposalStatus
Evidence:
server/models/Submission.js:20-82
server/models/Submission.js:20-82
server/controllers/submissionController.js:8-12
Rules

textif status == "Evaluated":
    status = "Completed"

else if status in ["Submitted", "Late Submitted"]:
    status = "Completed"

else if status == "Non-Submitted":
    if deadline < now:
        status = "Overdue"
    else:
        status = "Upcoming"

else if status == "Pending":
    if deadline < now and versions.length == 0:
        status = "Overdue"
    else:
        status = "Upcoming"
Late Submitted is Completed for timeline purposes because submission exists, even though the original deadline passed.

The existing submission page confirms past-deadline display and submission status separately.

client/src/pages/SubmissionsPage.jsx:155-164
server/models/Submission.js:35-82
Meeting
Source fields

title, agenda, scheduledAt, durationMinutes, venueOrLink
status
mom.momLocked
Evidence: server/models/Meeting.js:76-158
Rules

textif status == "Cancelled":
    status = "Cancelled"
    timelineFilter = All only

else if status == "Completed" or momLocked:
    status = "Completed"

else if scheduledAt > now:
    status = "Upcoming"

else:
    status = "Past"
    timelineFilter = All only
Why meetings do not become Completed or Overdue solely because time passes

Meeting status is an independent host-controlled field.
A meeting can remain Scheduled after scheduledAt.
Completed evidence is status == Completed or locked MOM.
Evidence: server/models/Meeting.js:140-158
The existing UI maps locked MOM to Completed.
client/src/pages/MeetingsPage.jsx:400-420
Meeting Overdue view

The MVP should not automatically include every past meeting as overdue.
Reschedule Pending at a future scheduledAt remains Upcoming.
Past meetings without confirmed completion remain Past and appear only in All.
No meeting type is eligible for Overdue unless a future PRD explicitly defines missed student attendance as overdue.
---

E. API Contract with Example JSON
Endpoint
httpGET /api/student/timeline?status=All&type=All&limit=20&cursor=<opaque>
Authorization: Bearer <token>
Query parameters
Parameter	Values	Default
status	All, Upcoming, Overdue, Completed	All
type	All, Assessment, Submission, Meeting	All
limit	1–50	20
cursor	opaque cursor	omitted
Invalid or unknown values must return 400.

Proposed normalized item
tstype TimelineType = "Assessment" | "Submission" | "Meeting";

interface TimelineItem {
  id: string;
  type: TimelineType;
  title: string;
  description: string;
  status: string;
  deadline: string | null;
  activityAt: string;
  link: string;
  metadata?: {
    classroomName?: string;
    classroomSection?: string;
    groupName?: string;
    meetingType?: string;
    durationMinutes?: number;
    marks?: number | null;
    maxPoints?: number | null;
    submitted?: boolean;
  };
}
Proposed response
json{
  "items": [
    {
      "id": "assessment:64f123...",
      "type": "Assessment",
      "title": "Data Structures Quiz",
      "description": "Complete the linked quiz and submit your answer file.",
      "status": "Overdue",
      "deadline": "2026-12-21T17:00:00.000Z",
      "activityAt": "2026-12-21T17:00:00.000Z",
      "link": "/assessments/64f123",
      "metadata": {
        "classroomName": "Computer Science",
        "classroomSection": "2026-CS-A",
        "marks": null,
        "maxPoints": 100
      }
    },
    {
      "id": "submission:64f456...",
      "type": "Submission",
      "title": "Deterministic State Replay",
      "description": "Submit the implementation package and test evidence.",
      "status": "Completed",
      "deadline": "2026-12-20T23:59:00.000Z",
      "activityAt": "2026-12-19T14:30:00.000Z",
      "link": "/submissions",
      "metadata": {
        "groupName": "Distributed Systems Team",
        "submitted": true,
        "marks": 92,
        "maxPoints": 100
      }
    },
    {
      "id": "meeting:64f789...",
      "type": "Meeting",
      "title": "Project Mentor Review",
      "description": "Review sprint progress and discuss next milestones.",
      "status": "Upcoming",
      "deadline": "2026-12-22T11:30:00.000Z",
      "activityAt": "2026-12-22T11:30:00.000Z",
      "link": "/meetings",
      "metadata": {
        "meetingType": "Staff ↔ Student",
        "durationMinutes": 45
      }
    }
  ],
  "nextCursor": "opaque-base64-cursor",
  "hasMore": true
}
Sorting rules
Confirmed source sorts

Assessments: dueDate: 1
Project submissions: updatedAt: -1
Meetings: scheduledAt: 1
Evidence:
server/controllers/classroomController.js:316
server/controllers/submissionController.js:70
server/controllers/meetingController.js:121-137
Proposed unified sort

Upcoming: deadline ascending.
Overdue: deadline ascending.
Completed: activityAt descending.
All: actionable items first by deadline ascending, then past items by activityAt descending.
A more predictable MVP rule:

Sort every item by deadline ascending for assessments and project submissions.
Sort meetings by scheduledAt.
Completed items use activityAt descending only in the Completed view.
Use activityAt and id as a compound cursor across all collections.
Cursor rules
Proposed cursor payload:

json{
  "sortAt": "2026-12-21T17:00:00.000Z",
  "id": "assessment:64f123",
  "status": "All",
  "type": "All"
}
Requirements:

Encode as opaque URL-safe base64.
Reject cursors containing mismatched status/type filters.
Include the normalized item ID.
Use an indexable compound key in each source query.
Deduplicate by normalized type + sourceId.
Return no item more than once when filters or source data change.
Avoid cursor pagination by JavaScript array concatenation unless the result set is intentionally bounded and small.
---

F. Privacy and Authorization Rules
Student scoping
Assessments

Query classrooms with enrolledStudents: req.user._id.
Evidence: server/controllers/classroomController.js:300-316
Fetch assessment submissions using both assessment IDs and student: req.user._id.
Evidence: server/controllers/classroomController.js:318-337
Project Submissions

Fetch submissions where student == req.user._id or group in userMemberGroups.
Evidence: server/controllers/submissionController.js:48-70
Resolve group membership using Group.members.
Evidence: server/models/Group.js:23-50
Meetings

Fetch only STAFF_STUDENT meetings where attendees.user equals the student.
Evidence: server/controllers/meetingController.js:121-137
Use existing MOM and reschedule sanitization.
Evidence: server/controllers/meetingController.js:52-74
Fields that must never be exposed
Other students’ submissions
Other students’ grades or feedback
Assessment class comments
Assessment private comments
Private comments on assessment submissions
Full classroom enrollment arrays
Full student/group member arrays
Student email, roll number, or personal directory data unless explicitly needed
Unlocked MOM discussion points, action items, or summary
Reschedule requests belonging to other users
Raw internal ObjectId structures
Arbitrary notification or external links
Other users’ attendance information
Confirmed existing privacy behavior

Assessment detail verifies enrollment before returning the student submission.
server/controllers/classroomController.js:346-388
Meeting attendee data is returned by populated Meeting API, but MOM and other users’ reschedule requests are sanitized.
server/controllers/meetingController.js:52-74
Project submissions must remain restricted to the direct student or member groups.
server/controllers/submissionController.js:48-70
Authorization behavior
Use protect for authentication.
Use authorize('Student') for /api/student/timeline.
Existing middleware verifies JWT, active status, and inactivity policy.
server/middleware/auth.js:39-94
The endpoint must never accept arbitrary student IDs or classroom IDs to broaden scope.
---

G. Frontend Navigation and Destination Mapping
Existing valid destinations
Activity	Destination	Status
Assessment	/assessments/:assessmentId	Entity-specific and enrollment-checked
Project Submission	/submissions	Valid destination, but no submission-specific route
Meeting	/meetings	Valid destination, but no meeting-specific route
Assessment destination evidence

Route exists in client/src/App.jsx:90-98.
Student enrollment is checked in server/controllers/classroomController.js:346-388.
Assessment page already displays “Your work” and status.
client/src/pages/AssessmentDetailPage.jsx:238-255
Submission destination evidence

/submissions route exists.
client/src/App.jsx:112-116
The page is table-based and supports task/status filters.
client/src/pages/SubmissionsPage.jsx:155-205
There is no /submissions/:id route.
Submissions route only defines collection and task-ID upload/evaluate operations.
server/routes/submissionRoutes.js:14-22
Meeting destination evidence

/meetings route exists.
client/src/App.jsx:117-119
Meeting cards are rendered in a list.
client/src/pages/MeetingsPage.jsx:400-455
No /meetings/:id route exists.
Meeting routes only operate against a meeting ID through mutation endpoints.
server/routes/meetingRoutes.js:15-28
My Activity navigation

Add a Student-only item after To-Do in NAV_ITEMS.
Evidence: client/src/components/layout/AppShell.jsx:26-32
Add /my-activity to Routes.
Evidence: client/src/App.jsx:34-119
Add matching PAGE_META entry for topbar title/subtitle.
Evidence: client/src/components/layout/AppShell.jsx:34-44
---

H. UI States and Accessibility Requirements
Loading
Initial load: 3–5 skeleton cards.
Filter controls remain visible and can disable during initial fetch.
Pagination load: append new cards and show an inline loader.
Existing To-Do loading pattern uses a skeleton card.
client/src/pages/TodoPage.jsx:89-94
Empty
Use EmptyState.
client/src/components/common/EmptyState.jsx:1-24
Required variants:
No activities.
No upcoming activities.
No overdue activities.
No completed activities.
No results for the selected type.
Include a relevant primary action, such as “Open To-Do”.
Error
Initial error: card with retry action.
Pagination error: retain loaded cards and show retry for the next page.
Use existing toast infrastructure for refresh failures.
client/src/context/ToastContext.jsx:20-46
Rendering fallback already exists.
client/src/components/common/ErrorBoundary.jsx:32-78
Filtered state
Show the active status and type values.
Show result count when available.
Preserve the All default.
Provide a clear/reset control.
Do not silently replace a filter’s result with an empty list.
Pagination state
Show Load more or intersection-based loading.
Disable the action while loading.
Hide it when hasMore === false.
Prevent duplicate requests for the same cursor.
Preserve the existing cards while loading the next page.
Keyboard accessibility
Use semantic <a> elements for navigation destinations.
Use real <button> elements for filters and load more.
Do not make <div> cards keyboard-dependent.
Add visible :focus-visible styles.
Add clear action names such as:
“Open Data Structures assessment”
“Open project submissions”
“Open meetings”
Keep status text separate from color.
Screen-reader requirements
Use <time dateTime={iso}> for deadlines and meeting dates.
Add aria-live="polite" for loading/result updates.
Announce filter changes and result counts.
Existing toast stack already uses aria-live="polite".
client/src/context/ToastContext.jsx:25-26
Announce pagination completion and failures.
Responsive requirements
Sidebar becomes off-canvas below 860 px.
Evidence: client/src/styles/layout.css:411-428
Workspace padding becomes 16 px on mobile.
Evidence: client/src/styles/layout.css:420-427
Grid helpers collapse at mobile widths.
Evidence: client/src/styles/layout.css:428-433
Timeline cards must wrap status and action content.
Primary actions should become full-width on narrow screens.
Avoid horizontal page overflow.
Reduced motion
Respect prefers-reduced-motion.
Avoid required animations for filtering or pagination.
Existing components use GSAP and Framer Motion; new timeline transitions must not be essential.
Evidence:
client/src/context/ToastContext.jsx:7-46
client/src/components/layout/NotificationDrawer.jsx:13-28
---

I. Proposed Implementation File List
Likely backend changes
server/routes/studentRoutes.js
New proposed file
Add protected router.get('/timeline', ...).
server/controllers/studentController.js
New proposed file
Query and normalize assessments, submissions, and meetings.
server/server.js
Mount /api/student.
Evidence: existing API mounts at server/server.js:68-76.
server/middleware/auth.js
Reuse protect and authorize.
No likely functional change required.
server/models/Assessment.js
Read-only source model.
No new fields required.
server/models/AssessmentSubmission.js
Read-only source model.
No new fields required.
server/models/Submission.js
Read-only source model.
No new fields required.
server/models/Task.js
Read-only source needed to get project-submission deadlines.
No new fields required.
server/models/Meeting.js
Read-only source model.
No new fields required.
server/models/Classroom.js
Read-only source needed for assessment enrollment.
server/models/Group.js
Read-only source needed for project-submission group membership.
Likely frontend changes
client/src/App.jsx
Add /my-activity route with ProtectedRoute roles={['Student']}.
Evidence: existing route pattern at client/src/App.jsx:22-119.
client/src/components/layout/AppShell.jsx
Add Student-only NAV_ITEMS entry after To-Do.
Add PAGE_META['/my-activity'].
client/src/pages/MyActivityPage.jsx
New proposed file
Fetch timeline, manage filters, grouping, and pagination.
client/src/components/...
New proposed component
Timeline card or date-group component.
Reuse StatusPill and EmptyState.
client/src/services/api.js
Add a typed timeline request method or call api.get(...).
client/src/styles/components.css
Add timeline card and date-heading classes or a dedicated CSS module.
client/src/styles/layout.css
Add responsive timeline layout if not handled by existing grid helpers.
No required data-model changes
No new timeline collection
No timeline audit table
No timeline cache model
No notification migration
No announcement migration
---

J. Acceptance Criteria
A Student can open /my-activity from the sidebar.
Admin and Staff do not see “My Activity”.
Direct Admin or Staff navigation to /my-activity redirects to /.
The endpoint returns 401 without a valid token.
The endpoint returns 403 for a valid non-Student user.
Assessment items are limited to enrolled classrooms.
Project submissions are limited to direct or group membership.
Meetings are limited to STAFF_STUDENT meetings containing the Student.
A Turned In or Graded assessment is Completed even when past its deadline.
A Submitted, Late Submitted, or Evaluated project submission is Completed.
A Pending project submission past deadline is Overdue.
A past meeting is not Overdue unless an explicit future status rule says it is.
A Cancelled meeting appears only in All and never in Upcoming or Overdue.
A locked MOM or Completed meeting is Completed.
Every returned item contains id, type, title, description, status, deadline, activityAt, and link.
Cursor pagination never returns the same normalized item twice.
Filters are applied server-side before pagination.
Assessment cards open the correct assessment-detail route.
Submission cards open /submissions.
Meeting cards open /meetings.
No raw comments, other-submission data, full attendance, or restricted MOM content is returned.
Loading, empty, error, filtered-empty, and load-more states are visually distinct.
Every primary action is keyboard reachable and visibly focused.
Status is announced by text and not only by color.
Timeline layout works without horizontal overflow at the 860 px breakpoint.
Reduced-motion mode does not require animation.
---

K. Remaining Risks and Open Questions
Should past submitted-but-unreviewed assessments be Completed or Upcoming?
Confirmed existing status distinguishes Turned In and Graded.
Proposed rule uses both as Completed.
Should Non-Submitted project submissions be overdue or a separate status?
They are currently an explicit submission status and should remain Overdue after deadline.
Should group-submission cards show group name and marks?
The model supports group metadata.
server/models/Submission.js:20-82
Confirmed only if privacy-safe.
Should meeting attendance/past meetings remain timeline items?
The source has no distinct Past enum.
Proposed normalized Past status is safest.
Is MOM lock an accurate completion signal for meetings?
It is existing UI behavior.
client/src/pages/MeetingsPage.jsx:400-420
How should the “All” order combine future and past items?
This is an open product decision.
Recommended: actionable future/overdue items first, then completed/past items.
Should submission cards include full feedback and marks?
The student owns the submission, but marks/feedback availability may vary.
The PRD may expose these only after evaluation.
Is assessment submission access already capable of opening by ID?
Yes, /assessments/:assessmentId exists.
client/src/App.jsx:90-98
Can Submission and Meeting cards be entity-specific?
Not in the current UI.
/submissions and /meetings are the only valid destinations.
The PRD should not promise selection/highlighting until those routes are implemented.
Cursor filtering across collections
Needs server-side cursor encoding and stable sorting.
There is no existing cursor abstraction.
Index requirements
Assessment, submission, and meeting queries already have useful indexes, but the union endpoint may need compound or cursor-aware indexes.
Evidence:
server/models/Assessment.js:25-66
server/models/Submission.js:20-82
server/models/Meeting.js:118-158
Timezone behavior
All dates are stored as JavaScript/Mongo dates.
Date-group labels should use the Student’s browser timezone, with server ISO values preserved.
Duplicate handling
The MVP should use normalized type + sourceId IDs and exclude duplicate assessment/submission records if source data repeats.