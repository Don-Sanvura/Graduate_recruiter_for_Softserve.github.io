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


## 13. Detailed specification for the five selected features

This section expands the requirements for the next major development scope. The requirements below are **proposed** and must not be treated as implemented until the code, tests and acceptance evidence are available.

### 13.1 Feature A — Authentication and role-based access control

**Objective:** Ensure each person has a verified account and can only perform actions and access records permitted by their permissions.

**User stories**

- As a graduate, I want to register and sign in so that I can manage my own career information and applications.
- As a recruiter, I want to sign in to a controlled workspace so that I can manage opportunities and review authorised applications.
- As an administrator, I want to assign and revoke permissions so that access follows the user's responsibilities.
- As a user, I want to sign out and recover access to my account so that my account remains usable and secure.

**Detailed functional requirements**

| ID | Requirement | Priority |
|---|---|---|
| FR-044 | The system shall validate registration details, including a unique email address, required fields and password policy, before creating an account. | Must |
| FR-045 | The system shall store passwords using a recognised, salted password-hashing mechanism and shall never store or return plaintext passwords. | Must |
| FR-046 | The system shall authenticate users and issue a protected session or token with an expiry policy. | Must |
| FR-047 | The system shall support sign-out and invalidate or revoke the relevant session or refresh token where applicable. | Must |
| FR-048 | The system shall support a secure account-recovery process using a time-limited, single-use recovery token. | Should |
| FR-049 | The system shall support the roles Graduate, Recruiter and Administrator, with permissions enforced by the API. | Must |
| FR-050 | The system shall authorise actions using permission checks rather than relying only on frontend route visibility or hard-coded role comparisons. | Must |
| FR-051 | The system shall allow an administrator with the required permission to assign, change and revoke user roles and permissions. | Must |
| FR-052 | The system shall allow authorised administrators to activate, suspend and reactivate accounts. | Must |
| FR-053 | The system shall prevent suspended, disabled or otherwise ineligible accounts from accessing protected functions. | Must |
| FR-054 | The system shall apply record-level authorisation so that graduates can access only their own private profile, documents and applications. | Must |
| FR-055 | The system shall record security-relevant events, including successful and failed sign-in attempts, account status changes and permission changes, without recording passwords or secrets. | Should |

**Permission model**

Permissions should be represented by stable permission codes, for example:

| Permission code | Intended capability |
|---|---|
| `profile.read.own` | Read own graduate profile |
| `profile.update.own` | Update own graduate profile |
| `application.read.own` | Read own applications |
| `application.submit.own` | Submit an application for self |
| `opportunity.read.published` | Read published opportunities |
| `opportunity.manage` | Create, edit, publish and close opportunities |
| `application.read.assigned` | Read applications within the recruiter's authorised scope |
| `application.stage.update` | Change an application stage |
| `application.note.manage` | Create and manage restricted recruiter notes |
| `user.manage` | Manage user accounts |
| `role.permission.manage` | Assign roles and permissions |
| `audit.read` | Read audit history |

Role-to-permission assignments must be configurable and checked by the backend. The examples above are a starting permission catalogue, not a complete production access policy.

**Acceptance criteria**

1. A new user can register with valid details; a duplicate email address is rejected with a clear validation response.
2. A user cannot sign in with an incorrect password, and the response does not reveal whether the email or password was the incorrect part.
3. Passwords are never returned by API responses and are not stored in plaintext.
4. Requests to protected endpoints without valid authentication receive an unauthorised response.
5. An authenticated user without the required permission receives a forbidden response.
6. A graduate cannot access another graduate's profile, documents or applications by changing an ID in the URL or request body.
7. A recruiter can only access applications within the recruiter's authorised scope.
8. An administrator can change a user's role only when the administrator has the relevant permission.
9. A suspended account cannot access protected endpoints, including through a previously issued session after the suspension takes effect.
10. Automated tests cover both allowed and denied access for each sensitive endpoint.

**Business rules**

- BR-AUTH-01: Email addresses used as account identifiers must be unique under a documented normalisation rule.
- BR-AUTH-02: Every protected operation must be authorised by the server; hiding a button is not authorisation.
- BR-AUTH-03: A graduate owns their profile and application data, but cannot alter recruiter-only decisions or internal notes.
- BR-AUTH-04: Recruiter access must be limited by assigned scope, such as assigned opportunities or teams, where that model is adopted.
- BR-AUTH-05: Only a suitably authorised administrator may grant elevated permissions.
- BR-AUTH-06: Authentication secrets, password hashes, recovery tokens and access tokens must never be written to ordinary application logs or audit details.
- BR-AUTH-07: Account suspension and permission revocation must take effect server-side.
- BR-AUTH-08: The system must apply rate limits or equivalent protections to sign-in and account-recovery endpoints.

**Dependencies**

- User identity and account data model.
- Persistent database and database migrations.
- Authentication configuration, secret management and HTTPS.
- Permission catalogue and role-to-permission mapping.
- API authentication/authorisation middleware and frontend protected routes.
- Email delivery or another approved channel for account recovery.
- Audit event recording for security-sensitive actions.

### 13.2 Feature B — Graduate Career Passport

**Objective:** Give each graduate one structured, reusable profile that presents their education, skills, experience and career interests to authorised recruiters.

**User stories**

- As a graduate, I want to build a career profile so that I can present my qualifications and strengths in one place.
- As a graduate, I want to update my skills and projects so that my profile stays accurate.
- As a graduate, I want to upload a CV and supporting documents so that I do not need to repeatedly provide the same information.
- As a recruiter, I want to view the relevant parts of a graduate's passport when reviewing an application so that I can assess the application using consistent information.

**Detailed functional requirements**

| ID | Requirement | Priority |
|---|---|---|
| FR-056 | The system shall create or associate one Career Passport with each graduate account. | Must |
| FR-057 | The Career Passport shall store approved personal/contact details and a profile-completion status. | Must |
| FR-058 | A graduate shall be able to add, edit and remove education entries, including institution, qualification, field of study, start date and completion date/year. | Must |
| FR-059 | A graduate shall be able to add, edit and remove skills, including a skill name and an optional proficiency level or evidence description. | Should |
| FR-060 | A graduate shall be able to record work experience, internships, volunteering and relevant extracurricular experience. | Should |
| FR-061 | A graduate shall be able to add projects with a title, description, technologies, contribution and optional portfolio or source-code URL. | Should |
| FR-062 | A graduate shall be able to record career interests, preferred role types, work locations and availability. | Should |
| FR-063 | A graduate shall be able to upload, replace, download and remove a CV and permitted supporting documents. | Must |
| FR-064 | The system shall validate file type, file size and upload content, and store files using access-controlled storage. | Must |
| FR-065 | The system shall allow a graduate to preview the information that authorised recruiters may see. | Should |
| FR-066 | The system shall calculate profile completeness using documented required fields and display missing sections to the graduate. | Should |
| FR-067 | The system shall show recruiters only the profile information they are authorised to view for a legitimate recruitment purpose. | Must |
| FR-068 | The system shall retain created/updated timestamps for profile sections and document metadata. | Should |

**Acceptance criteria**

1. Each graduate account is linked to one Career Passport; duplicate passports cannot be created for the same account.
2. A graduate can create, update and remove their own education, skills, experience and project entries.
3. Changes are validated by the API, not only by the browser.
4. A graduate cannot edit another person's passport by changing a profile identifier.
5. A recruiter viewing an authorised application can open the linked passport but cannot change the graduate's profile.
6. Private documents require an authorised request to download; knowing a file URL is not enough to access it.
7. Unsupported file types and files above the configured size limit are rejected with a clear message.
8. The profile-completion indicator is calculated from a documented rule and updates after a successful save.
9. Removing a document removes its active association and follows the configured retention policy for stored file data.
10. A graduate can see which profile fields and documents are included in the recruiter-facing view.

**Business rules**

- BR-PASS-01: A Career Passport belongs to one graduate account.
- BR-PASS-02: Graduates control their own profile content, subject to validation and platform policy.
- BR-PASS-03: A recruiter receives read-only access to relevant profile information through an authorised recruitment workflow.
- BR-PASS-04: Profile completeness is an informational measure; it must not automatically reject or rank a graduate.
- BR-PASS-05: Skill proficiency labels must have clear definitions if offered; the system must not imply that self-reported skills have been independently verified.
- BR-PASS-06: Portfolio links must be treated as external links and must not be presented as verified endorsements.
- BR-PASS-07: CVs and supporting documents are private by default.
- BR-PASS-08: Collection, visibility, retention and deletion of personal information must follow the approved privacy policy and applicable POPIA obligations.

**Dependencies**

- Authentication and record-level authorisation (Feature A).
- Graduate profile and education/skill/experience domain models.
- Secure document storage, metadata records and download authorisation.
- File validation and, where available, malware scanning.
- Profile completeness rules and frontend forms.
- Privacy notice, consent/processing basis review, retention and deletion procedures.

### 13.3 Feature C — Job and internship management

**Objective:** Allow authorised recruiters to create and manage graduate opportunities and allow graduates to discover current opportunities.

**User stories**

- As a recruiter, I want to create and publish a job or internship so that suitable graduates can apply.
- As a recruiter, I want to save an opportunity as a draft so that I can review it before publication.
- As a graduate, I want to search and filter opportunities so that I can find roles relevant to my interests.
- As a graduate, I want to see the closing date and requirements so that I can decide whether to apply.

**Detailed functional requirements**

| ID | Requirement | Priority |
|---|---|---|
| FR-069 | The system shall allow authorised recruiters to create an opportunity with a title, description, opportunity type and required details. | Must |
| FR-070 | The system shall support opportunity types such as graduate programme, internship, learnership and entry-level job. | Must |
| FR-071 | The system shall allow an opportunity to be saved as a draft before publication. | Must |
| FR-072 | The system shall allow authorised recruiters to edit, publish, close, archive and, where policy permits, reopen an opportunity. | Must |
| FR-073 | Each opportunity shall support location, work arrangement, department/team, requirements, responsibilities, closing date and contact/process information where applicable. | Must |
| FR-074 | The system shall display only published opportunities to visitors and graduates. | Must |
| FR-075 | The system shall allow graduates to search and filter opportunities by title/keyword, type, location, work arrangement and closing date. | Should |
| FR-076 | The system shall display the current opportunity status and relevant dates clearly. | Must |
| FR-077 | The system shall prevent new applications after an opportunity is closed or its closing date has passed. | Must |
| FR-078 | The system shall allow authorised recruiters to view applications received for their opportunities. | Must |
| FR-079 | The system shall record important opportunity changes, including publication, closure and edits to material fields. | Should |

**Acceptance criteria**

1. A recruiter with the required permission can create and save a valid draft.
2. A draft is not visible in the public opportunity listing or searchable by graduates.
3. A recruiter can publish a valid opportunity; it becomes visible to eligible users.
4. A recruiter without opportunity-management permission cannot create, edit, publish or close opportunities.
5. Published opportunity details include the required description, requirements, type and closing date.
6. Search and filters return only opportunities that match the supplied criteria and are visible to that user.
7. Closed, archived and expired opportunities cannot accept new applications.
8. The API checks the opportunity status and closing date at submission time; frontend disabling alone is insufficient.
9. Changes to material opportunity details are traceable to the acting user and timestamp.
10. Existing applications remain available for authorised review after an opportunity closes.

**Business rules**

- BR-JOB-01: Every opportunity must have an owner or responsible recruiter/team.
- BR-JOB-02: An opportunity must pass required-field validation before publication.
- BR-JOB-03: Draft and archived opportunities are not publicly visible.
- BR-JOB-04: An opportunity is not eligible for new applications when closed or expired.
- BR-JOB-05: The server's configured time zone and date comparison rule must be used consistently for closing dates.
- BR-JOB-06: Closing an opportunity does not automatically delete applications already submitted.
- BR-JOB-07: Only authorised users may change the status or material details of an opportunity.
- BR-JOB-08: Any change to requirements after applications have been received must be traceable and visible to authorised recruiters.

**Dependencies**

- Authentication and recruiter permissions (Feature A).
- Persistent opportunity data model and database migrations.
- Graduate-facing opportunity listing, search and filtering.
- Opportunity lifecycle/status rules.
- Application model and relationship to opportunities (Feature D).
- Audit history for publishing, edits and closure (Feature E).

### 13.4 Feature D — Application tracking pipeline

**Objective:** Manage the journey of an application from submission to a recorded outcome, while giving graduates an appropriate view of progress and recruiters a controlled review workflow.

**User stories**

- As a graduate, I want to apply for an open opportunity so that recruiters can consider my application.
- As a graduate, I want to see the current status of my applications so that I understand where I am in the process.
- As a recruiter, I want to review applications and move them through recruitment stages so that the process is organised.
- As a recruiter, I want to record internal notes and interview feedback so that authorised colleagues can understand the review history.
- As an administrator, I want application stage changes to be traceable so that the process can be reviewed.

**Proposed initial pipeline**

`Submitted → Under Review → Shortlisted → Assessment → Interview → Offer → Hired`

Terminal or alternative outcomes: `Unsuccessful` and `Withdrawn`.

The initial workflow should be implemented as a controlled set of allowed transitions. Configurable stages can be considered after the fixed workflow is tested and stable.

**Detailed functional requirements**

| ID | Requirement | Priority |
|---|---|---|
| FR-080 | A signed-in graduate shall be able to submit an application to an open opportunity. | Must |
| FR-081 | The system shall capture the graduate, opportunity, submission timestamp and relevant version/snapshot of submitted application information. | Must |
| FR-082 | The system shall prevent duplicate active applications by the same graduate for the same opportunity. | Must |
| FR-083 | The system shall validate that the opportunity is published, open and within its application period at the time of submission. | Must |
| FR-084 | A graduate shall be able to view a list of their own applications and each application's current graduate-visible status. | Must |
| FR-085 | A graduate shall be able to view a dated status timeline for each of their applications, excluding internal-only notes. | Must |
| FR-086 | A graduate shall be able to withdraw an application while it is in a stage where withdrawal is permitted. | Should |
| FR-087 | An authorised recruiter shall be able to view and filter applications for opportunities within their assigned scope. | Must |
| FR-088 | An authorised recruiter shall be able to move an application through permitted pipeline transitions. | Must |
| FR-089 | The system shall reject invalid stage transitions and preserve the previous valid state. | Must |
| FR-090 | Every stage change shall record the previous stage, new stage, actor, timestamp and optional reason. | Must |
| FR-091 | An authorised recruiter shall be able to add internal notes to an application. | Should |
| FR-092 | An authorised recruiter shall be able to record structured assessment/interview feedback against an application. | Should |
| FR-093 | The system shall allow an authorised recruiter to record an outcome, including Hired or Unsuccessful, with an optional reason where policy permits. | Must |
| FR-094 | The system shall display internal notes and restricted feedback only to users with the relevant permission. | Must |
| FR-095 | The system shall notify the graduate of configured significant status changes without disclosing internal notes. | Should |
| FR-096 | The system shall preserve application history when an opportunity is closed or archived. | Must |
| FR-097 | The system shall support filtering application queues by opportunity, stage and submission date. | Should |

**Acceptance criteria**

1. A graduate can submit an application only when signed in and the opportunity is open.
2. The application is linked to exactly one graduate and one opportunity.
3. Repeated submissions for the same opportunity are rejected while an active application exists, including concurrent submission attempts.
4. A graduate can see their own applications but cannot view another graduate's application by changing an identifier.
5. A recruiter can only view and update applications within their authorised opportunity/team scope.
6. A recruiter can move an application only through an allowed transition.
7. An invalid transition returns a clear conflict or validation response and leaves the current stage unchanged.
8. Each successful transition creates an immutable history entry containing actor, timestamp, previous stage and new stage.
9. Graduates can see the current status and permitted timeline but cannot see internal recruiter notes or confidential assessment details.
10. A recruiter can record a final outcome only with the required permission.
11. Withdrawing an application updates its state and history; it does not silently delete the application.
12. Notifications are generated only for configured events and contain no restricted internal content.
13. Application history remains available to authorised users after the opportunity closes.
14. Automated tests cover duplicate submissions, expired opportunities, invalid transitions, concurrent updates and record-level access.

**Business rules**

- BR-APP-01: One application links one graduate to one opportunity.
- BR-APP-02: A graduate may have only one active application per opportunity. A later reapplication policy, if required, must be explicitly defined.
- BR-APP-03: The opportunity's open/closed state and closing date are checked by the API at submission time.
- BR-APP-04: The application status can only change through an allowed transition.
- BR-APP-05: Every status change must be recorded; history must not be overwritten when the current status changes.
- BR-APP-06: Only authorised recruiters may add internal notes or assessment feedback.
- BR-APP-07: Internal notes and confidential feedback are never included in graduate-facing API responses.
- BR-APP-08: A graduate may withdraw an application only while the application is in a permitted stage; the exact permitted stages must be confirmed before implementation.
- BR-APP-09: Hired, Unsuccessful and Withdrawn are terminal outcomes in the initial workflow unless an administrator-approved correction process is defined.
- BR-APP-10: A correction to a recorded outcome must create a traceable correction event rather than erase the original decision history.
- BR-APP-11: Recruitment decisions remain human decisions; the platform records workflow information and does not automatically decide who is hired.
- BR-APP-12: Concurrent stage updates must not silently overwrite one another; use concurrency control such as a row version or equivalent.

**Dependencies**

- Authentication and fine-grained authorisation (Feature A).
- Career Passport and secure document access (Feature B).
- Published opportunities and lifecycle rules (Feature C).
- Application, stage and stage-history domain models.
- Transactional persistence and concurrency handling.
- Audit history (Feature E).
- Notification service if email or in-app status alerts are included.

### 13.5 Feature E — Audit trail and activity history

**Objective:** Provide a reliable record of important actions so that authorised administrators and reviewers can understand who changed what and when.

**User stories**

- As an administrator, I want to review important system actions so that I can investigate unexpected changes.
- As a recruiter, I want to see the history of an application so that I can understand its progress.
- As a graduate, I want to see the status history of my own applications so that I can follow the recruitment process.
- As a security reviewer, I want sensitive administrative actions recorded so that access and data changes can be investigated.

**Detailed functional requirements**

| ID | Requirement | Priority |
|---|---|---|
| FR-098 | The system shall create an audit event for defined security, account, permission, opportunity and application actions. | Must |
| FR-099 | Each audit event shall record an event identifier, timestamp, actor identity where known, action, target entity and target record identifier. | Must |
| FR-100 | The system shall record the outcome of relevant actions, such as success or failure, without storing secrets or unnecessary personal data. | Must |
| FR-101 | The system shall record relevant before-and-after values for material changes where this is safe and necessary. | Should |
| FR-102 | Audit records shall be append-only through normal application operations; ordinary users and administrators shall not be able to edit or delete historical events. | Must |
| FR-103 | The system shall restrict audit-history access to authorised users. | Must |
| FR-104 | An authorised administrator shall be able to search and filter audit events by date range, actor, action and target record. | Should |
| FR-105 | A graduate shall be able to view a safe, graduate-facing activity timeline for their own profile and applications. | Should |
| FR-106 | Recruiters shall be able to view the application-stage history for applications within their authorised scope. | Must |
| FR-107 | The system shall record role and permission changes, account suspension/reactivation and significant opportunity lifecycle changes. | Must |
| FR-108 | The system shall apply a documented retention and archival policy to audit data. | Must |

**Minimum audit event fields**

| Field | Purpose |
|---|---|
| AuditEventId | Unique event identifier |
| OccurredAtUtc | Consistent event timestamp in UTC |
| ActorUserId | User or system process that performed the action, where known |
| Action | Stable action code, e.g. `application.stage.changed` |
| TargetType | Type of record affected |
| TargetId | Identifier of the affected record |
| Outcome | Success, denied or failure |
| CorrelationId | Connects related events from one request or workflow |
| ChangeSummary | Safe summary of the change; avoid unnecessary personal data |
| Source | Optional system component or request origin where appropriate |

**Acceptance criteria**

1. A successful application-stage change creates an audit event.
2. A permission or role change creates an audit event identifying the actor, affected account, change and timestamp.
3. A failed or denied sensitive action is recorded where the event is in the defined audit scope.
4. Audit events are created by trusted server-side code, not by accepting arbitrary audit data from the browser.
5. Standard application endpoints do not provide update or delete operations for audit events.
6. An unauthorised user cannot read audit history.
7. An authorised administrator can filter audit events by date, actor, action and target.
8. A graduate-facing activity timeline does not expose internal notes, other users' data, tokens, passwords or sensitive security metadata.
9. Audit timestamps use UTC and are displayed in the user's configured/local presentation time where needed.
10. A failure to write a required audit event for a critical transaction is handled according to a documented reliability policy; the system must not silently claim the action is fully audited when it is not.
11. Retention and archival rules are documented and tested.
12. Tests verify that historical audit entries cannot be modified through ordinary application access.

**Business rules**

- BR-AUD-01: Audit events are generated on the server for actions in the approved audit scope.
- BR-AUD-02: Audit events are append-only for normal application users and administrators.
- BR-AUD-03: Audit history must identify the actor, action, affected record and time wherever that information is available.
- BR-AUD-04: Passwords, access tokens, recovery tokens, secrets and full payment/security credentials must never be recorded.
- BR-AUD-05: Store only the minimum before-and-after information needed to explain a change.
- BR-AUD-06: Audit access is permission-controlled and may itself be audited.
- BR-AUD-07: Application-stage history is a business record and must remain available according to the approved retention policy.
- BR-AUD-08: System-generated events must identify the system process as the actor rather than pretending that a human performed the action.
- BR-AUD-09: Corrections must be represented by a new event; historical events must not be silently rewritten.
- BR-AUD-10: Retention periods and lawful deletion/archival procedures must be reviewed against applicable privacy and record-keeping obligations.

**Dependencies**

- Stable user identity and authentication (Feature A).
- Audit event schema and persistent storage.
- Server-side event-writing mechanism and transaction strategy.
- Application stage history (Feature D).
- Permission checks for audit readers.
- Retention, archival, backup and monitoring policies.

### 13.6 Cross-feature requirements and integration rules

The five features are connected and must use shared rules rather than implement separate, conflicting versions of identity, ownership and history.

| Integration ID | Requirement |
|---|---|
| FR-109 | The system shall use one authenticated user identity across profiles, opportunities, applications and audit events. |
| FR-110 | The system shall enforce record ownership and recruiter scope consistently across all API routes. |
| FR-111 | Application submission shall use the graduate's current Career Passport and retain a defined snapshot or version reference for the submitted application. |
| FR-112 | Opportunity closure shall prevent new applications but shall not remove existing applications or their history. |
| FR-113 | Application-stage changes shall create both application-stage history and the corresponding audit event, without creating contradictory records. |
| FR-114 | User, role and permission changes shall be auditable and shall take effect for subsequent protected requests. |
| FR-115 | The system shall use consistent UTC timestamps for persisted events and a consistent date/time policy for opportunity deadlines. |
| FR-116 | The system shall provide consistent validation and error response formats across the five feature areas. |

**Cross-feature acceptance criteria**

- A graduate can use one account to manage one Career Passport and submit applications.
- A recruiter can manage only the opportunities and applications within their authorised scope.
- A graduate-facing application view never exposes recruiter-only notes or audit metadata.
- Closing an opportunity prevents new submissions but leaves existing applications reviewable.
- A stage update creates a coherent status-history entry and audit event.
- Revoking a permission prevents the next protected operation that requires that permission.
- All critical flows have automated API tests, and the main graduate and recruiter journeys have end-to-end tests.

## 14. Updated delivery phases and implementation sequence

The phases below are ordered to reduce rework. A later phase must not bypass the security and data foundations established earlier.

| Phase | Scope | Main deliverables | Exit evidence |
|---|---|---|---|
| 0 — Verify the foundation | Review existing graduate CRUD, API structure, storage configuration and tests | Confirm actual baseline; fix critical validation and persistence gaps; agree data model and coding conventions | Existing CRUD behaviour has repeatable tests; known gaps are documented |
| 1 — Identity and access | Authentication, account lifecycle, roles, permission codes and record-level authorisation | User model, authentication endpoints, protected API, permission policies and protected frontend routes | Authentication and positive/negative authorisation tests pass |
| 2 — Career Passport | Graduate profile, education, skills, experience, projects, career interests and documents | Passport data model, profile APIs, forms, secure document storage and completeness indicator | Graduate can manage own passport; recruiter access is read-only and scoped |
| 3 — Opportunity management | Drafting, publishing, editing, searching, closing and archiving opportunities | Opportunity model, recruiter management screens, public listing and deadline validation | Recruiter and graduate opportunity journeys pass; closed opportunities reject submissions |
| 4 — Application pipeline | Submission, duplicate prevention, graduate tracking, recruiter queues, stage transitions, notes and outcomes | Application model, stage workflow, history, concurrency controls and optional notifications | End-to-end application journey passes, including invalid transitions and access tests |
| 5 — Audit and operational hardening | Append-only audit events, audit search, activity timelines, retention and security review | Audit event service, restricted audit screens, monitoring and documented retention | Critical actions are traceable; audit access and immutability tests pass |
| 6 — Release readiness | Full regression, accessibility, privacy, performance, backup/restore and deployment checks | Release checklist, technical documentation, test evidence and deployment configuration | Release criteria are met and outstanding risks are explicitly accepted |

### 14.1 Phase dependencies

- Phase 0 must be completed before adding new domain features so that the existing architecture and persistence behaviour are understood.
- Phase 1 is a prerequisite for all features that expose private graduate, recruiter or administrative data.
- Phase 2 depends on Phase 1 because Career Passport data is private and ownership-controlled.
- Phase 3 depends on Phase 1; it can be developed alongside parts of Phase 2 only if the shared authentication and permission contracts are already stable.
- Phase 4 depends on Phases 1 and 3, and uses Career Passport data from Phase 2.
- Phase 5 should be designed early, with audit event contracts agreed in Phase 1, then completed across all feature areas as they are implemented.
- Phase 6 depends on the completion and integration of the earlier phases.

### 14.2 Suggested implementation order inside each phase

1. Confirm the user story and requirement IDs.
2. Agree domain entities, relationships and business rules.
3. Add or update database migrations.
4. Implement domain/application logic and validation.
5. Implement API endpoints and server-side authorisation.
6. Add automated unit and integration tests.
7. Build the frontend workflow and error/success feedback.
8. Add end-to-end tests for the complete user journey.
9. Update API documentation, README and traceability evidence.
10. Demonstrate every acceptance criterion before marking the requirement complete.

## 15. Requirement traceability matrix for selected features

| Feature | Requirement IDs | Primary test evidence |
|---|---|---|
| Authentication and role-based access | FR-044–FR-055, FR-109–FR-110, FR-114 | Registration/login tests, token/session tests, permission matrix tests, ownership and suspension tests |
| Graduate Career Passport | FR-056–FR-068, FR-111 | Profile CRUD tests, ownership tests, file validation and download authorisation tests |
| Job and internship management | FR-069–FR-079, FR-112 | Draft/publish lifecycle tests, search/filter tests, closing-date and permission tests |
| Application tracking pipeline | FR-080–FR-097, FR-113 | Submission, duplicate, transition, history, concurrency and privacy tests |
| Audit trail and activity history | FR-098–FR-108, FR-113–FR-115 | Audit creation, access restriction, append-only behaviour, retention and sensitive-data exclusion tests |
| Cross-feature consistency | FR-109–FR-116 | Integrated graduate, recruiter and administrator end-to-end tests |

### 15.1 Example test naming convention

- `FR044_Register_WithDuplicateEmail_ReturnsConflict`
- `FR050_UserWithoutPermission_CannotManageOpportunity`
- `FR054_Graduate_CannotReadAnotherGraduatesPassport`
- `FR064_Upload_RejectsUnsupportedFileType`
- `FR071_Recruiter_CanSaveOpportunityAsDraft`
- `FR077_ExpiredOpportunity_RejectsApplication`
- `FR082_Graduate_CannotCreateDuplicateActiveApplication`
- `FR089_InvalidStageTransition_DoesNotChangeApplication`
- `FR090_StageChange_CreatesImmutableHistoryEntry`
- `FR098_ApplicationStageChange_CreatesAuditEvent`
- `FR103_UnauthorisedUser_CannotReadAuditHistory`

**Specification control:** New requirements in Sections 13–15 extend the earlier high-level requirements. If a detailed requirement clarifies or tightens an earlier statement, implement the more specific rule and update the earlier section during the next document review. Requirement status remains **Proposed** until implementation and verification evidence are linked.
