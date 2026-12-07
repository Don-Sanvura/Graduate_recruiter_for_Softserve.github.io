https://github.com/user-attachments/assets/6767a7e7-6cfc-46ef-9953-f1c55787e7f0

# Level Up — Graduate Directory & Management Platform

> **A graduate-focused web application concept built around one simple idea: make graduate information easier to organise, access and maintain.**

Level Up is a full-stack web application created as a graduate-recruitment project inspired by the graduate experience at **SoftServe**. It provides a central place to create, view, update and manage graduate records through a web interface backed by a REST API.

The project explores how a clear user interface, structured data and a maintainable backend can support the administration of graduate information. It is a project implementation and learning exercise, not an official SoftServe product or a live recruitment system.

---


## Functional requirements

The project has a dedicated [Functional Requirements Specification](docs/FUNCTIONAL_REQUIREMENTS.md) covering existing graduate CRUD capabilities and the proposed next stages: secure accounts and permissions, graduate profiles, opportunities, applications, recruiter workflows, reporting, validation, business rules, acceptance criteria, risks and a phased delivery plan.

**Implementation status:** the specification clearly separates functionality described as currently implemented from proposed features. Proposed requirements are not claims that those features already exist.

## The idea behind the project

Graduate recruitment involves more than receiving applications. Teams need reliable information about candidates and a practical way to review and maintain it.

Level Up explores a small part of that challenge: **graduate record management**. Instead of relying on scattered records or manual updates, the application offers a structured directory where graduate information can be created, reviewed, edited and removed.

The current implementation focuses on the graduate directory and its CRUD workflow. It does not yet implement a complete recruitment pipeline, candidate ranking engine or applicant-facing job application process.

## What can the application do?

| Capability | What it does |
|---|---|
| Graduate directory | Displays the available graduate records in a central table |
| Create a record | Captures a graduate's name, surname, contact details and date of birth |
| View details | Opens an individual graduate record and displays key information |
| Update details | Allows an existing graduate record to be edited |
| Delete a record | Provides a confirmation step before removing a record |
| API integration | Connects the React interface to an ASP.NET Core REST API |
| Record timestamps | Tracks when a graduate record was created and last edited |
| Data-provider options | Supports InMemory, SQL Server and JSON-file storage configuration |

## What was built

### 1. Frontend — the graduate experience

The frontend is built with **React 19, JavaScript, Vite, Tailwind CSS 4 and React Router 7**.

The interface uses a space-inspired, comic-book visual direction, with a custom Level Up identity, bold colours, illustrations and responsive layout elements.

The main screens include:

- **Home:** introduces the Level Up experience and links to the graduate directory.
- **Graduate List:** displays graduate names and contact details, with actions to view, update or delete records.
- **Create Graduate:** provides a form for adding a graduate.
- **Graduate Details:** presents an individual graduate's information.
- **Update Graduate:** provides an editing workflow for an existing record.

The frontend also includes loading states and basic error feedback for API requests.

### 2. Backend — the API

The backend uses **ASP.NET Core on .NET 10** and exposes a REST API for graduate records.

The current graduate endpoints are:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/graduates` | Retrieve all graduates |
| GET | `/api/graduates/{graduateId}` | Retrieve one graduate |
| POST | `/api/graduates` | Create a graduate |
| PUT | `/api/graduates/{graduateId}` | Update a graduate |
| DELETE | `/api/graduates/{graduateId}` | Delete a graduate |

The API uses dependency injection and separates HTTP controllers from application services and data access.

### 3. Architecture — separation of responsibilities

The backend follows a clean-architecture-inspired structure:

- **Domain:** contains the graduate entity and core model.
- **Application:** contains graduate use cases, services and repository interfaces.
- **Infrastructure:** contains persistence implementations and database configuration.
- **API:** exposes HTTP endpoints and connects the layers.

This separation makes it easier to change the storage provider or extend the application without placing all the logic inside controllers.

### 4. Data storage

The backend is configured to support three storage options:

| Provider | Purpose | Important note |
|---|---|---|
| InMemory | Quick local development and testing | Data is lost when the API process stops |
| SQL Server | Relational, persistent storage | Requires the database connection and migrations to be configured |
| JSON File | Simple file-based persistence | Better suited to small local or demonstration workloads than concurrent production use |

The selected provider is controlled through application configuration.

---

## How does this benefit people?

**For recruitment and HR teams**
- Keeps graduate records in one structured place.
- Makes it easier to find and review contact information.
- Reduces the need to update separate manual records.
- Provides a starting point for a more complete graduate-management workflow.

**For developers and maintainers**
- Demonstrates how a React frontend can communicate with a .NET REST API.
- Shows CRUD operations across the frontend, API, application and persistence layers.
- Uses repository abstractions to reduce dependence on one database provider.
- Provides a foundation for adding authentication, reporting and workflow features.

**For graduates — the future opportunity**

A more complete version could give graduates control over their own profiles, allow them to update skills and qualifications, and help them understand where they are in a recruitment process. These are proposed improvements, not current features.

## Technology stack

| Area | Technologies |
|---|---|
| Frontend | React 19, JavaScript, Vite |
| Styling | Tailwind CSS 4, custom CSS |
| Routing | React Router 7 |
| Backend | ASP.NET Core, .NET 10 |
| API | REST, HTTP JSON |
| Data access | Entity Framework Core, repository pattern |
| Storage options | InMemory, SQL Server, JSON files |
| Development tools | Git, npm, .NET CLI, Swagger |

---

## Project structure

```text
Graduate_recruiter_for-_Softserve.github.io/
├── levelup-app(Don-Sanvura)/
│   ├── public/assets/             # Logos, illustrations, fonts and icons
│   └── src/
│       ├── components/            # Shared interface components
│       ├── pages/                 # Home and graduate screens
│       ├── routes/                # Application routes
│       ├── services/              # API client and graduate service
│       ├── styles/                # Theme and reusable styles
│       └── utils/                 # Shared helper functions
│
├── levelup-api/
│   └── src/
│       ├── LevelUp.Api/           # Controllers and HTTP configuration
│       ├── LevelUp.Application/   # Services and repository contracts
│       ├── LevelUp.Domain/        # Core entities and rules
│       └── LevelUp.Infrastructure/ # Persistence and data providers
│
└── README.md
```

## Run it locally

### Requirements

- Node.js and npm
- .NET 10 SDK
- SQL Server only if you choose the SQL Server provider

### 1. Start the API

Open a terminal:

```powershell
cd levelup-api
dotnet run --project src/LevelUp.Api --launch-profile http
```

The API's Swagger interface is available at:

```text
http://localhost:5045/swagger
```

### 2. Start the frontend

Open a second terminal:

```powershell
cd "levelup-app(Don-Sanvura)"
npm install
npm run dev
```

Open the Vite development URL:

```text
http://localhost:5173
```

The frontend is configured to proxy `/api/*` requests to the API at `http://localhost:5045`. If your API runs elsewhere, configure `VITE_API_PROXY_TARGET` using the supplied `.env.example`.

For SQL Server setup, migrations and database-provider configuration, see the [API README](levelup-api/README.md). For frontend details, see the [frontend README](levelup-app(Don-Sanvura)/README.md).

---

## Challenges and possible problems

A useful project is not only about what works. It is also about understanding what could go wrong as the application grows.

| Risk or limitation | Why it matters | Suggested response |
|---|---|---|
| Personal information exposure | Names, email addresses, phone numbers and dates of birth are personal information | Add authentication, role-based access, authorisation checks and privacy controls before real-world use |
| No visible authentication workflow | The current graduate API does not show login, user roles or access policies | Add secure sign-in and permissions for administrators, recruiters and graduates |
| InMemory data resets | Records disappear when the API stops | Use a persistent database for any deployment where records must be retained |
| JSON file concurrency | File-based storage can become a bottleneck when multiple users write at once | Prefer SQL Server or another production database for multi-user workloads |
| Validation gaps | Incorrect or incomplete data can reduce record quality | Add server-side validation, clear field rules, duplicate checks and consistent error responses |
| API availability | The frontend cannot load or save records if the API is unavailable | Add health checks, structured logging, monitoring and clearer retry behaviour |
| Limited recruitment workflow | The current system manages graduate records rather than the full hiring process | Introduce vacancies, applications, screening stages, interview scheduling and status history |
| Accessibility and device differences | Visual effects or small controls can make the experience harder to use | Test keyboard navigation, screen readers, contrast and mobile layouts |

**Important:** this repository is a development project. It should not be used to store real candidate information until security, privacy, access control, validation, backup and deployment requirements have been reviewed.

## How the project could become better

These are practical next steps, ordered roughly by their value to a real graduate-recruitment platform.

### Priority 1 — Make it safe and reliable
- Implement authentication and role-based access control.
- Protect personal information and restrict who can view or change each record.
- Add server-side validation and consistent API error responses.
- Use SQL Server for persistent multi-user data.
- Add automated tests for API endpoints, services and important frontend flows.

### Priority 2 — Build a proper graduate journey
- Allow graduates to register and maintain their own profiles.
- Add skills, qualifications, institutions, graduation year and CV uploads.
- Introduce job or internship opportunities.
- Let graduates submit applications and track application status.
- Give recruiters tools to review applicants and record interview feedback.

### Priority 3 — Improve recruitment operations
- Add search, filtering and sorting by skills, qualification and graduation year.
- Add a recruitment dashboard with useful statistics.
- Provide an application timeline and status notifications.
- Add audit history so important changes can be traced.
- Support CSV/PDF exports with appropriate access controls.

### Priority 4 — Improve engineering quality
- Add CI checks for builds, linting and automated tests.
- Document API contracts and validation rules.
- Add structured logs, health checks and monitoring.
- Add database backups and a tested recovery process.
- Run accessibility, performance and security checks before release.

## What I learned and explored

This project brings together several practical software engineering ideas:

- Building a frontend that consumes a REST API.
- Implementing create, read, update and delete operations.
- Separating domain, application, infrastructure and API responsibilities.
- Using dependency injection and repository abstractions.
- Working with different data-storage approaches.
- Designing a consistent visual identity and reusable interface components.
- Handling loading, success and error states across an application.

It also highlights an important engineering lesson: **a working feature is only one part of a reliable product.** Security, data quality, accessibility, testing and maintainability matter just as much.

---

## Roadmap

- [ ] Authentication and role-based permissions
- [ ] Graduate profile self-service
- [ ] Search, filters and sorting
- [ ] Persistent production database configuration
- [ ] Automated backend and frontend tests
- [ ] CV and supporting-document uploads
- [ ] Job and internship listings
- [ ] Application tracking and interview management
- [ ] Notifications and reporting dashboard
- [ ] Deployment pipeline, monitoring and backups

## Project links

- **Repository:** [Graduate Recruiter for SoftServe](https://github.com/Don-Sanvura/Graduate_recruiter_for-_Softserve.github.io)
- **Backend documentation:** [Level Up API README](levelup-api/README.md)
- **Frontend documentation:** [Level Up App README](levelup-app(Don-Sanvura)/README.md)

## A final thought

Level Up started as a way to explore how technology can make graduate information easier to manage. The bigger opportunity is to grow it into a secure, accessible platform that helps graduates present their potential and helps recruitment teams manage the journey from profile to opportunity.

**Build with purpose. Learn by doing. Keep levelling up.**

---

*Created by [Don Sanvura](https://github.com/Don-Sanvura) — Software Engineering student exploring practical solutions through software development.*
