# Product Improvement Backlog and Feature Prioritization

**Project:** Frigga Cloud – Product Management Intern Challenge  
**Product:** Student Portal  
**Source:** Initial Code0 Product Discovery Report  
**Status:** Initial prioritization – pending user validation

---

## 1. Objective

The objective of this document is to evaluate the ten product improvement opportunities discovered during repository analysis.

The prioritization considers:

- User impact
- Business value
- Potential risk reduction
- Implementation complexity
- Product feasibility

The goal is to identify three promising feature opportunities and select one for a detailed Product Requirements Document (PRD).

## 2. Prioritization Method

An initial Impact vs. Effort framework is used.

### Impact score

| Score | Meaning |
|---|---|
| 5 | Very high impact |
| 4 | High impact |
| 3 | Moderate impact |
| 2 | Low impact |
| 1 | Very low impact |

### Effort score

| Score | Meaning |
|---|---|
| 5 | Very high implementation effort |
| 4 | High implementation effort |
| 3 | Moderate implementation effort |
| 2 | Low implementation effort |
| 1 | Very low implementation effort |

A higher impact score and lower effort score indicate a more attractive initial opportunity.

These scores are directional estimates. They must be validated with engineering and users.

## 3. Prioritized Product Improvement Backlog

| ID | Improvement opportunity | Primary user | Impact | Effort | Initial priority |
|---|---|---|---:|---:|---|
| F01 | Unified Student Activity Timeline | Student | 5 | 3 | High |
| F02 | Improve Security and Production Configuration | Admin / Institution | 5 | 3 | Critical |
| F03 | Harden File Upload Security | Student / Staff | 5 | 4 | Critical |
| F04 | Automated Test Suite | Engineering / Institution | 4 | 3 | High |
| F05 | Administrative Audit Logging | Admin | 4 | 3 | High |
| F06 | Notification Channels and Preferences | All roles | 4 | 3 | High |
| F07 | Inactivity Policy Improvements | Admin / Users | 4 | 2 | High |
| F08 | AI Task Analysis Transparency | Staff / Student | 4 | 4 | Medium–High |
| F09 | Student-to-Staff Messaging | Student / Staff | 3 | 3 | Medium |
| F10 | Separate Demo and Production Seed Behavior | Admin / Engineering | 5 | 2 | Critical |

## 4. Opportunity Analysis

### F01 – Unified Student Activity Timeline

**Problem hypothesis:** Students may need to visit multiple sections to understand their upcoming deadlines, submissions, meetings, and academic updates.

**Proposed solution:** Provide a single chronological activity feed that combines important student activities.

**Potential benefits:**
- Better visibility into upcoming work.
- Reduced need to navigate multiple pages.
- Easier deadline tracking.
- Improved student planning.

**Success metrics:**
- Percentage of students viewing the timeline weekly.
- Reduction in missed deadlines.
- Time required to find upcoming tasks.
- Student satisfaction with task visibility.

**Dependencies:** Classroom, assessment, task, submission, meeting, and notification data.

### F02 – Improve Security and Production Configuration

**Problem hypothesis:** Default authentication secrets and embedded session policies can create production-security risks.

**Proposed solution:** Introduce explicit production configuration, secure secret management, and a documented authentication policy.

**Potential benefits:**
- Reduced security risk.
- Better deployment reliability.
- Clearer session management.
- Improved institutional confidence.

**Success metrics:**
- No production deployment using fallback secrets.
- Security configuration validation passes.
- Authentication and session tests pass.

### F03 – Harden File Upload Security

**Problem hypothesis:** Academic submissions may contain files that require stronger validation and controlled access.

**Proposed solution:** Improve file validation, access control, storage management, and malware-scanning capabilities.

**Potential benefits:**
- Safer file handling.
- Better protection of submitted work.
- Reduced risk from malicious uploads.

**Success metrics:**
- Percentage of uploads passing security validation.
- Number of unauthorized file-access incidents.
- Upload failure rate.
- Average upload processing time.

### F04 – Automated Test Suite

**Problem hypothesis:** Missing automated test infrastructure can make it harder to detect regressions in important academic workflows.

**Proposed solution:** Add automated backend and frontend testing for authentication, permissions, submissions, groups, and navigation.

**Potential benefits:**
- Earlier bug detection.
- More reliable releases.
- Better development confidence.

**Success metrics:**
- Critical workflow test coverage.
- Regression defects detected before release.
- Test execution success rate.

### F05 – Administrative Audit Logging

**Problem hypothesis:** Administrators may need a reliable history of sensitive actions such as account changes and grade locking.

**Proposed solution:** Create an audit trail that records who performed an action, what changed, and when it happened.

**Potential benefits:**
- Better accountability.
- Easier investigation of incidents.
- Improved administrative transparency.

**Success metrics:**
- Percentage of sensitive actions recorded.
- Time required to investigate administrative changes.
- Audit record completeness.

### F06 – Notification Channels and Preferences

**Problem hypothesis:** Users may miss important updates when notifications are only visible inside the application.

**Proposed solution:** Introduce configurable notification preferences and additional delivery channels.

**Potential benefits:**
- Better communication.
- Fewer missed academic updates.
- Greater control over notifications.

**Success metrics:**
- Notification delivery success rate.
- Notification engagement rate.
- Reduction in missed important updates.
- User preference adoption.

### F07 – Inactivity Policy Improvements

**Problem hypothesis:** Fixed inactivity periods may deactivate legitimate accounts during holidays, approved leave, or extended academic breaks.

**Proposed solution:** Provide configurable inactivity policies, advance warnings, and administrative exceptions.

**Potential benefits:**
- Fewer accidental account deactivations.
- Better institutional flexibility.
- Improved user experience.

**Success metrics:**
- Number of accidental deactivations.
- Account reactivation requests.
- Percentage of users receiving advance warnings.

### F08 – AI Task Analysis Transparency

**Problem hypothesis:** Users may not understand the limitations or reliability of AI-generated task analysis.

**Proposed solution:** Provide transparent AI recommendations, confidence or uncertainty indicators where technically justified, and Staff review.

**Potential benefits:**
- Greater trust.
- Better oversight.
- More responsible AI usage.

**Success metrics:**
- Staff acceptance rate of AI recommendations.
- Frequency of corrected AI suggestions.
- User trust feedback.
- AI analysis failure rate.

### F09 – Student-to-Staff Messaging

**Problem hypothesis:** Students may need a direct and structured way to communicate with their mentors or Staff.

**Proposed solution:** Extend the messaging experience with controlled student-to-staff communication.

**Potential benefits:**
- Easier academic communication.
- Better mentor accessibility.
- Fewer fragmented communication channels.

**Success metrics:**
- Message response time.
- Student messaging adoption.
- Percentage of resolved communication requests.

### F10 – Separate Demo and Production Seed Behavior

**Problem hypothesis:** Demo credentials and seed behavior may create risks if they are enabled in production environments.

**Proposed solution:** Separate demo data initialization from normal server startup and prevent demo accounts from being created in production.

**Potential benefits:**
- Safer deployment.
- Clearer environment management.
- Reduced exposure of demo accounts.

**Success metrics:**
- Production startup passes environment checks.
- No unintended demo account creation.
- Deployment configuration validation passes.

## 5. Three Selected Feature Proposals

The following three opportunities are selected for deeper product exploration.

### Proposal 1 – Unified Student Activity Timeline

**Target users:** Students

**Problem:** Students may need to navigate multiple sections to track tasks, assessments, meetings, submissions, and announcements.

**Proposed feature:** A centralized activity timeline that presents important academic activities in chronological order.

**Core capabilities:**
- Upcoming deadlines.
- Overdue tasks.
- Assessment updates.
- Submission status.
- Meeting reminders.
- Important announcements.
- Filters by activity type and status.

**Expected value:** Help students understand what needs attention without navigating multiple sections.

**MVP scope:**
- Chronological activity list.
- Upcoming and overdue sections.
- Activity-type filters.
- Links to the original activity.
- Clear empty and loading states.

**Out of scope for MVP:**
- AI-generated study schedules.
- Calendar synchronization.
- External messaging integrations.

**Success metrics:**
- Weekly active timeline users.
- Reduction in missed deadlines.
- Time to locate the next required activity.

### Proposal 2 – Notification Preferences and Delivery

**Target users:** Students, Staff, and Administrators

**Problem:** Users may miss important updates or receive notifications that are not relevant to their preferences.

**Proposed feature:** A notification preference center with configurable categories and delivery options.

**Core capabilities:**
- Notification category controls.
- In-app notification settings.
- Email delivery preferences, subject to infrastructure support.
- Important notification rules.
- Notification history.

**Expected value:** Improve communication and give users control over their notification experience.

**MVP scope:**
- Notification settings page.
- Category-based preferences.
- In-app notification controls.
- Clear delivery status.

**Out of scope for MVP:**
- SMS delivery.
- Complex automation rules.
- Third-party messaging integrations.

**Success metrics:**
- Notification engagement.
- Delivery success rate.
- Preference adoption.
- User satisfaction.

### Proposal 3 – Administrative Audit Logging

**Target users:** Administrators and institutional operators

**Problem:** Sensitive administrative actions may require a traceable history for accountability and investigation.

**Proposed feature:** A centralized audit log for sensitive administrative and academic actions.

**Core capabilities:**
- Record action type.
- Record actor identity.
- Record affected user or entity.
- Record timestamp.
- Search and filter audit history.
- Restrict access to authorized administrators.

**Expected value:** Improve transparency and accountability.

**MVP scope:**
- Audit record model.
- Logging for selected sensitive actions.
- Admin-only audit history page.
- Search and date filters.

**Out of scope for MVP:**
- Advanced compliance reporting.
- External SIEM integrations.
- Automated anomaly detection.

**Success metrics:**
- Percentage of selected sensitive actions recorded.
- Audit-log completeness.
- Time required to find an action.

## 6. Comparative Feature Evaluation

| Evaluation factor | Activity Timeline | Notification Preferences | Audit Logging |
|---|---|---|---|
| Main beneficiary | Students | All roles | Administrators |
| User-facing value | High | High | Medium |
| Risk reduction | Medium | Medium | High |
| Initial implementation effort | Medium | Medium | Medium |
| Main dependency | Existing activity data | Notification infrastructure | Audit event architecture |
| MVP feasibility | High | Medium–High | High |

## 7. Recommended Feature for Detailed PRD

### Recommended: Unified Student Activity Timeline

**Reason for selection:**

1. It addresses a visible student workflow spanning several existing modules.
2. It can reuse existing academic activity data.
3. It provides a clear user-facing experience.
4. Its MVP can be scoped without replacing existing modules.
5. Its impact can be evaluated through measurable student engagement and deadline-related metrics.

The feature should be validated with actual students and Staff before final scope approval.

## 8. Assumptions and Validation Plan

The prioritization currently uses repository evidence and product hypotheses.

Before implementation, validate:

- Whether students currently struggle to track deadlines.
- Which activities should appear in the timeline.
- Whether students prefer chronological or priority-based ordering.
- Whether existing activity records contain sufficient information.
- Whether Staff need a corresponding view.
- Whether the feature should be available on mobile devices.

### Suggested research activities

1. Interview 5–8 students.
2. Interview 2–3 Staff members.
3. Observe how students currently track deadlines.
4. Review existing dashboard and to-do workflows.
5. Validate the proposed timeline with a simple wireframe.
6. Collect feedback before finalizing the PRD.

## 9. Next Deliverable

The next stage is a detailed Product Requirements Document for the Unified Student Activity Timeline.

It will define:

- User problem and goals.
- Personas.
- User stories.
- Functional requirements.
- Non-functional requirements.
- User flow.
- Acceptance criteria.
- MVP scope.
- Success metrics.
- Risks and dependencies.

---

**Document status:** Initial prioritization and feature selection  
**Selected feature for PRD:** Unified Student Activity Timeline  
**Next deliverable:** Product Requirements Document (PRD)