# Level Up — Functional Requirements Specification

**Document type:** Functional Requirements Specification (FRS)  
**Project:** Level Up — Graduate Directory & Management Platform  
**Version:** 1.0  
**Status:** Proposed specification for the next development stages  
**Repository:** [Graduate Recruiter for SoftServe](https://github.com/Don-Sanvura/Graduate_recruiter_for-_Softserve.github.io)

> This document defines the intended behaviour of Level Up. It distinguishes functionality already described in the repository from proposed functionality. A requirement marked **Implemented** should still be verified against the current code and tests before being treated as production-ready.

## 1. Purpose and scope

Level Up is a graduate information management platform concept. Its purpose is to provide a structured way to maintain graduate profiles and, in later releases, support the wider graduate recruitment journey.

The current repository describes a graduate directory with create, read, update and delete (CRUD) operations, a React frontend and an ASP.NET Core REST API.

The proposed scope extends this foundation with secure user access, graduate self-service, opportunity listings, applications, recruitment-stage tracking and recruiter administration.

### 1.1 Goals

- Centralise graduate profile information.
- Reduce duplicate and inconsistent records.
- Give authorised users appropriate access to graduate information.
- Support a clear application journey from opportunity discovery to outcome.
- Help recruiters manage applications and recruitment stages.
- Make important actions traceable and testable.

### 1.2 Out of scope for the initial release

- Automated candidate rejection or hiring decisions.
- AI-based candidate ranking as a substitute for human review.
- Payroll, employee performance management or HR employee records.
- Direct integration with external job boards unless separately approved.
- Production use of real personal information before security and privacy controls are implemented.

## 2. User roles

The following roles are proposed. Role names and permissions must be enforced by the backend, not only hidden or shown in the frontend.

| Role | Main responsibilities |
|---|---|
| Visitor | View public information and published opportunities |
| Graduate | Register, manage own profile, browse opportunities and manage own applications |
| Recruiter | Review authorised applications, update recruitment stages and record feedback |
| Administrator | Manage accounts, roles, opportunities, configuration and system-wide records |

A user must only access actions and records permitted by their assigned permissions. A graduate must not be able to view or edit another graduate's private profile or application.

## 3. Functional requirements

Priority meanings: **Must** = essential for a usable secure release; **Should** = valuable next-stage capability; **Could** = later enhancement.

### 3.1 Existing graduate directory and record management

| ID | Requirement | Priority | Baseline status |
|---|---|---|---|
| FR-001 | The system shall display a list of graduate records available through the API. | Must | Described as implemented |
| FR-002 | The system shall allow an authorised user to create a graduate record. | Must | Described as implemented |
| FR-003 | The system shall allow a user to view an individual graduate record. | Must | Described as implemented |
| FR-004 | The system shall allow an authorised user to update an existing graduate record. | Must | Described as implemented |
| FR-005 | The system shall allow an authorised user to delete a graduate record after confirmation. | Must | Described as implemented |
| FR-006 | The system shall record creation and last-update timestamps for graduate records. | Should | Described as implemented |
| FR-007 | The system shall show loading, success and error feedback when graduate data is requested or changed. | Must | Basic feedback described |

**Acceptance criteria**
- A valid graduate record can be created and is returned by the list endpoint.
- Selecting a record opens the correct graduate details.
- Updating a record changes the stored values and the updated values are displayed.
- Deleting a record requires confirmation and the deleted record is no longer returned.
- Requests for records that do not exist return a suitable not-found response.
- API failures are communicated without showing misleading success messages.

### 3.2 Accounts, authentication and access control

| ID | Requirement | Priority | Baseline status |
|---|---|---|---|
| FR-008 | The system shall allow a graduate to register an account using validated details. | Must | Proposed |
| FR-009 | The system shall allow registered users to sign in and sign out securely. | Must | Proposed |
| FR-010 | The system shall provide an account recovery process. | Should | Proposed |
| FR-011 | The system shall assign roles and permissions to user accounts. | Must | Proposed |
| FR-012 | The system shall restrict private profile and application access to the owner and authorised staff. | Must | Proposed |
| FR-013 | The administrator shall be able to activate, suspend and manage user accounts. | Must | Proposed |

**Acceptance criteria**
- Invalid credentials do not create an authenticated session.
- Protected API endpoints reject unauthenticated requests.
- A graduate cannot read, change or delete another graduate's private data by changing an identifier in a request.
- Recruiter and administrator actions are checked by the API against permissions.
- Suspended accounts cannot sign in or continue using protected functions.

### 3.3 Graduate profiles

| ID | Requirement | Priority | Baseline status |
|---|---|---|---|
| FR-014 | A graduate shall be able to view their own profile. | Must | Proposed |
| FR-015 | A graduate shall be able to update permitted personal and contact details. | Must | Proposed |
| FR-016 | A graduate shall be able to add education history, institution, qualification and graduation year. | Should | Proposed |
| FR-017 | A graduate shall be able to add skills, interests and relevant experience. | Should | Proposed |
| FR-018 | A graduate shall be able to upload, replace and remove a CV or supporting document. | Should | Proposed |
| FR-019 | The system shall validate profile fields and permitted document types and sizes. | Must | Proposed |

**Acceptance criteria**
- Graduates can edit only their own profile.
- Required fields are clearly identified and validated on both client and server.
- Uploaded files are checked for allowed type and size and are not made publicly accessible by default.
- A user receives clear feedback when a profile is saved or validation fails.

### 3.4 Opportunities and vacancies

| ID | Requirement | Priority | Baseline status |
|---|---|---|---|
| FR-020 | Visitors and graduates shall be able to view published opportunities. | Must | Proposed |
| FR-021 | Users shall be able to search and filter opportunities by relevant fields such as title, location, category and closing date. | Should | Proposed |
| FR-022 | Recruiters shall be able to create, edit, publish, close and archive opportunities. | Must | Proposed |
| FR-023 | Each opportunity shall display its description, requirements, location, closing date and status. | Must | Proposed |
| FR-024 | The system shall prevent applications to closed or expired opportunities. | Must | Proposed |

**Acceptance criteria**
- Only published opportunities are visible to the public.
- Recruiters can save a draft before publishing it.
- Closed or expired opportunities cannot receive new applications.
- Search and filters return results matching the selected criteria.

### 3.5 Applications and recruitment workflow

| ID | Requirement | Priority | Baseline status |
|---|---|---|---|
| FR-025 | A graduate shall be able to submit an application to an open opportunity. | Must | Proposed |
| FR-026 | The system shall prevent duplicate active applications by the same graduate for the same opportunity. | Must | Proposed |
| FR-027 | A graduate shall be able to view the status of their own applications. | Must | Proposed |
| FR-028 | A recruiter shall be able to view applications assigned or authorised to them. | Must | Proposed |
| FR-029 | A recruiter shall be able to move an application through configured recruitment stages. | Must | Proposed |
| FR-030 | The system shall retain a dated history of application-stage changes. | Must | Proposed |
| FR-031 | A recruiter shall be able to record internal notes and interview feedback with appropriate access restrictions. | Should | Proposed |
| FR-032 | The system shall notify a graduate when a significant application status changes. | Should | Proposed |
| FR-033 | An authorised recruiter shall be able to record the final outcome of an application. | Must | Proposed |

Suggested initial stages: **Submitted → Under Review → Shortlisted → Interview → Offer → Hired**, with **Unsuccessful** and **Withdrawn** as terminal outcomes. Administrators should be able to configure stages later.

**Acceptance criteria**
- An application is linked to exactly one graduate and one opportunity.
- A graduate cannot submit an application after the closing date.
- A graduate can only see their own application status and graduate-facing messages.
- Internal recruiter notes are not exposed to graduates.
- Every stage change records who made the change and when.
- The system does not automatically make hiring decisions.

### 3.6 Search, reporting and administration

| ID | Requirement | Priority | Baseline status |
|---|---|---|---|
| FR-034 | Recruiters shall be able to search and filter graduate records they are authorised to access. | Should | Proposed |
| FR-035 | Recruiters shall be able to filter applications by opportunity, stage and submission date. | Should | Proposed |
| FR-036 | The system shall provide a dashboard showing useful counts, such as active opportunities and applications by stage. | Should | Proposed |
| FR-037 | Administrators shall be able to manage roles, permissions and account status. | Must | Proposed |
| FR-038 | The system shall allow authorised users to export permitted records and reports. | Could | Proposed |
| FR-039 | The system shall record significant administrative and recruitment actions in an audit history. | Should | Proposed |

**Acceptance criteria**
- Search and filters only return records the signed-in user is allowed to access.
- Dashboard totals are calculated from stored records and reflect the selected reporting period.
- Exports follow the same access rules as on-screen records.
- Audit entries identify the actor, action, affected record and timestamp.

### 3.7 Validation and error handling

| ID | Requirement | Priority | Baseline status |
|---|---|---|---|
| FR-040 | The API shall validate incoming data before saving it. | Must | Proposed enhancement |
| FR-041 | The system shall return consistent error responses for validation, unauthorised, forbidden, not-found and server errors. | Must | Proposed enhancement |
| FR-042 | The system shall prevent invalid state transitions in the application workflow. | Must | Proposed |
| FR-043 | The system shall handle unavailable API or storage services and provide useful feedback. | Must | Basic handling described; improvement proposed |

**Acceptance criteria**
- Invalid data is rejected by the server even if client-side validation is bypassed.
- Validation responses identify the fields that need correction.
- A failed save does not display a success message.
- Invalid recruitment-stage changes are rejected and do not alter the application history.

## 4. Core business rules

1. Each graduate account is associated with one graduate profile.
2. A graduate may only manage their own private profile and applications.
3. Only authorised recruiters and administrators may access recruitment-management functions.
4. Only published and open opportunities may accept applications.
5. A graduate may not have more than one active application for the same opportunity.
6. Application status changes must follow the configured workflow.
7. Internal recruiter notes and interview feedback must remain restricted to authorised staff.
8. Important changes to applications, permissions and accounts should be traceable.
9. Personal information must only be collected where there is a defined business need.
10. Human recruiters remain responsible for recruitment decisions.

## 5. Main data entities

The proposed system will use the following core entities:

| Entity | Purpose | Example relationships |
|---|---|---|
| User | Login identity and account status | Has a role; may own a graduate profile |
| Role / Permission | Defines authorised actions | Assigned to users |
| GraduateProfile | Graduate contact, education and skills information | Belongs to a user |
| Document | CV or supporting file metadata | Belongs to a graduate profile |
| Opportunity | Published graduate role or internship | Receives applications |
| Application | A graduate's application to an opportunity | Links graduate and opportunity |
| ApplicationStageHistory | Records recruitment-stage changes | Belongs to an application |
| RecruiterNote | Restricted internal review notes | Belongs to an application |
| Notification | Message about an application or account event | Belongs to a user |
| AuditEvent | Records important system actions | References actor and affected record |

These are proposed domain concepts, not a claim that all corresponding database tables currently exist.

## 6. Main user workflows

### Graduate workflow

1. Register and sign in.
2. Complete a graduate profile.
3. Add education, skills and supporting documents.
4. Browse and filter opportunities.
5. Open an opportunity and review its requirements.
6. Submit an application.
7. View application progress and notifications.
8. Update permitted profile details.

### Recruiter workflow

1. Sign in with recruiter permissions.
2. Create and publish an opportunity.
3. Review applications they are authorised to access.
4. Filter applications and open candidate profiles.
5. Record internal notes or interview feedback.
6. Update application stages.
7. Record the final outcome.

### Administrator workflow

1. Sign in with administrator permissions.
2. Manage user accounts, roles and permissions.
3. Review system records and audit events.
4. Manage platform configuration and opportunity access.
5. Monitor system-level activity.

## 7. API direction

The current API exposes graduate CRUD routes. The following route groups are a proposed direction for future implementation; they are not all available today.

| Area | Example route | Purpose |
|---|---|---|
| Authentication | `POST /api/auth/register` | Register an account |
| Authentication | `POST /api/auth/login` | Sign in |
| Profile | `GET /api/profile/me` | Get the signed-in graduate's profile |
| Profile | `PUT /api/profile/me` | Update own profile |
| Opportunities | `GET /api/opportunities` | List published opportunities |
| Opportunities | `POST /api/opportunities` | Create an opportunity (recruiter) |
| Applications | `POST /api/opportunities/{id}/applications` | Apply for an opportunity |
| Applications | `GET /api/applications/me` | List own applications |
| Applications | `PATCH /api/applications/{id}/stage` | Update stage (authorised recruiter) |
| Administration | `GET /api/admin/users` | List users (administrator) |

All protected routes must enforce authentication and authorisation on the server.

## 8. Non-functional requirements to support the functional scope

These requirements describe quality attributes rather than user-facing functions.

- **Security:** use secure password handling, protected sessions/tokens, server-side authorisation, input validation and safe file handling.
- **Privacy:** minimise personal data collection, restrict access, define retention and deletion rules, and review applicable privacy obligations such as POPIA before real candidate data is processed.
- **Performance:** paginate larger lists and avoid loading every graduate or application at once.
- **Availability:** provide health checks, useful logging, backups and a recovery process.
- **Accessibility:** support keyboard use, visible focus, readable contrast, semantic forms and assistive technologies.
- **Maintainability:** keep API, application logic, domain rules and persistence responsibilities separated.
- **Testability:** automate tests for business rules, API permissions, validation and critical user journeys.

## 9. Risks and controls

| Risk | Impact | Proposed control |
|---|---|---|
| Unauthorised access to personal data | Privacy breach and loss of trust | Server-side role and record-level authorisation |
| Weak authentication | Account compromise | Secure authentication, password hashing and account recovery controls |
| Malicious or unsafe uploads | Malware or data exposure | File type/size validation, safe storage and malware scanning where available |
| Duplicate or inaccurate records | Poor recruitment decisions | Validation, duplicate detection and clear update ownership |
| Incorrect application-stage changes | Confusing or unfair process | Controlled state transitions and stage history |
| Data loss | Loss of graduate and application records | Persistent database, backups and restore testing |
| Poor performance as records grow | Slow searches and dashboards | Pagination, indexes and query optimisation |
| Unclear retention practices | Unnecessary storage of personal information | Defined retention, deletion and access-review processes |

## 10. Delivery plan

| Release | Scope | Completion evidence |
|---|---|---|
| Release 1 — Foundation | Verify and test current graduate CRUD functionality; improve validation and error handling | Passing API and UI tests for graduate CRUD |
| Release 2 — Secure access | Registration, sign-in, roles and record-level authorisation | Permission tests prove users cannot access unauthorised records |
| Release 3 — Graduate profiles | Profile self-service, education, skills and documents | Graduate profile journey passes end-to-end tests |
| Release 4 — Opportunities | Opportunity creation, publishing, search and closing | Recruiter and graduate opportunity workflows pass |
| Release 5 — Applications | Apply, status tracking, recruiter review and stage history | Application workflow and access-control tests pass |
| Release 6 — Operations | Dashboard, notifications, audit history, monitoring and reporting | Operational checks, accessibility review and test evidence |

## 11. Definition of done

A functional requirement is complete only when:

- The feature is implemented in the correct application layer.
- Server-side validation and authorisation are in place where required.
- Success and failure cases are handled.
- Automated tests cover the main behaviour and important edge cases.
- The user interface provides clear feedback.
- Relevant API and user documentation is updated.
- The requirement's acceptance criteria have been demonstrated.

## 12. Traceability

Use the requirement IDs in GitHub issues, pull requests and test names. For example:

- Issue: `FR-025 — Submit an application`
- API test: `FR025_SubmitApplication_WhenOpportunityIsOpen_ReturnsCreated`
- UI test: `FR025_GraduateCanSubmitApplication`

This creates a traceable link from the requirement to implementation and verification.

---

**Document note:** This FRS is a proposed product specification based on the repository's documented graduate CRUD foundation. Confirm each baseline status against the source code and automated tests before treating it as verified functionality.
