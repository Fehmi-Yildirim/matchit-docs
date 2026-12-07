# MatchIT — System Architecture

**Document:** `architecture.md`  
**Version:** `0.4.0`  
**Status:** Architecture Baseline  
**Last updated:** 2026-12-07

---

# 1. Purpose

This document describes the system architecture of MatchIT and establishes a technical overview of its frontend, backend, database, API, and application responsibilities.

The platform is built around the following technologies:

- React and Vite frontend
- TypeScript
- NestJS backend
- PostgreSQL database
- Prisma ORM
- REST API
- JWT-based authentication
- Role-based authorization
- English and Dutch interface support

The architecture supports the platform's Candidate, Recruiter, and Admin experiences.

This document describes the known architectural structure based on the current frontend and backend repositories. Detailed implementation contracts and domain-specific information are maintained in the corresponding architecture and product documents.

---

# 2. Architecture Overview

MatchIT follows a frontend/backend architecture with a relational database.

```text
User
 │
 ▼
React + Vite
Frontend
 │
 │ HTTP / REST API
 ▼
NestJS
Backend
 │
 ▼
Prisma ORM
 │
 ▼
PostgreSQL
```

The main responsibilities are separated as follows:

- **Frontend:** presentation, navigation, user interaction, and API communication.
- **Backend:** authentication, authorization, validation, business logic, and data access.
- **Database:** persistent storage of application data.
- **Prisma:** database access and schema management within the backend.

The frontend does not access PostgreSQL directly. All application data access is handled through the backend API.

---

# 3. Technology Stack

## 3.1 Frontend

The frontend uses:

- React 19
- React DOM 19
- Vite 8
- TypeScript 6
- React Router 7
- Oxlint
- Prettier
- Vitest 4
- Testing Library

The application also uses:

- TipTap for rich-text editing functionality
- DOMPurify for HTML sanitization
- Lucide React for icons
- An internationalization system for language-specific interface text

The frontend contains application pages, reusable components, product features, services, configuration, types, and internationalization functionality.

The frontend dependencies and scripts are defined in `package.json`.

## 3.2 Backend

The backend uses:

- NestJS 11
- TypeScript
- Prisma 7
- PostgreSQL
- REST API
- Passport and JWT authentication
- Argon2 for password hashing
- class-validator and class-transformer for request validation
- NestJS Throttler for rate limiting
- NestJS Swagger for API documentation

The backend is structured as a modular NestJS application.

It uses environment configuration, request validation, and rate limiting for selected authentication operations.

## 3.3 Database

PostgreSQL is the primary application database.

Prisma provides database access and schema management for the NestJS backend.

The database schema includes domain models for users, candidates, recruiters, companies, jobs, skills, job requirements, matches, applications, system settings, and content.

The database model and relationships are documented separately in `architecture/database.md`.

---

# 4. Repository Architecture

The project is divided into three GitHub repositories:

```text
GitHub
│
├── matchit-frontend
├── matchit-backend
└── matchit-docs
```

Each repository has a separate responsibility.

### `matchit-frontend`

Contains the React/Vite application, including the user interface, frontend features, routing, API services, and internationalization.

Repository: https://github.com/Fehmi-Yildirim/matchit-frontend

### `matchit-backend`

Contains the NestJS API, application modules, backend business logic, authentication, authorization, and database integration.

Repository: https://github.com/Fehmi-Yildirim/matchit-backend

### `matchit-docs`

Contains product documentation, architecture documentation, API and security documentation, and Architecture Decision Records.

Repository: https://github.com/Fehmi-Yildirim/matchit-docs

---

# 5. Frontend Architecture

The frontend is organized around reusable application components and product features.

The main source structure is:

```text
src/
│
├── app/
├── components/
├── config/
├── features/
├── i18n/
├── pages/
├── services/
├── types/
├── index.css
└── main.tsx
```

## 5.1 Application Entry Point

The application starts through `main.tsx`.

The current provider and routing setup is:

```text
React StrictMode
       │
       ▼
AuthProvider
       │
       ▼
RouterProvider
       │
       ▼
Application Routes
```

`AuthProvider` establishes the shared authentication context. `RouterProvider` renders the application using the configured React Router routes.

Internationalization functionality is organized in the frontend's `i18n` area.

## 5.2 App

The `app` area contains application-level functionality, including route configuration and application-level setup.

## 5.3 Components

Reusable interface components are organized in the components area.

## 5.4 Features

Feature-specific functionality is grouped within the features area.

Product areas include functionality related to authentication, candidates, recruiters, jobs, applications, and administration.

## 5.5 Pages

Pages represent the main application views.

The application provides role-specific experiences for candidates, recruiters, and administrators.

## 5.6 Services

Services provide communication between the frontend and backend API.

The frontend uses a configurable API base URL rather than accessing the database directly.

The Vite development configuration also proxies `/api` requests to the local backend at `http://localhost:3000`.

## 5.7 Types

Frontend TypeScript types define the data structures used by the application.

## 5.8 Testing and Code Quality

The frontend uses Vitest and Testing Library for testing.

Oxlint and Prettier support code quality and consistent formatting.

The frontend build runs TypeScript project checks before producing the Vite build.

---

# 6. Frontend Responsibilities

The frontend is responsible for:

- Displaying application interfaces
- Navigation and routing
- Forms and user interaction
- Search and filtering interfaces
- Sorting and pagination interfaces where supported
- Displaying candidate, recruiter, and job information
- Displaying dashboards
- Language selection and translated interface text
- Communicating with the backend API

Business-critical rules and authorization decisions remain the responsibility of the backend.

---

# 7. Internationalization

The frontend contains a shared internationalization system.

The supported interface languages are:

- English
- Dutch

The translation system provides language-specific interface text and fallback behavior.

Conceptually:

```text
Application
    │
    ▼
Language
    │
 ┌──┴──┐
 ▼     ▼
 EN    NL
```

User-facing functionality should use the translation system rather than hard-coded interface text wherever applicable.

The internationalization implementation is maintained in the frontend repository.

---

# 8. Backend Architecture

The backend is implemented with NestJS and follows a modular application structure.

The current application module registers the following functional modules:

```text
src/
│
├── applications/
├── auth/
├── candidates/
├── companies/
├── content/
├── dashboard/
├── database/
├── health/
├── jobs/
├── matching/
├── recruiters/
├── settings/
├── skills/
└── users/
```

The backend also includes shared configuration, infrastructure, and application-level functionality.

The modular structure separates related domain responsibilities while keeping the application within one NestJS backend.

---

# 9. Backend Responsibilities

The backend is responsible for:

- Authentication
- Authorization
- User management
- Candidate functionality
- Recruiter functionality
- Company functionality
- Job functionality
- Application functionality
- Skills management
- Matching functionality
- Dashboard-related functionality
- Content management
- System settings
- Request validation
- Database operations
- API responses
- Business rules
- Health checks

The backend is the authoritative layer for application business logic and access control.

The presence of a registered module does not necessarily mean that every planned feature within that domain is fully implemented.

---

# 10. Authentication Architecture

Authentication is handled by the backend.

The current authentication architecture uses JWT-based authentication with Passport integration.

Passwords are hashed using Argon2 before being stored.

Conceptually, the authentication flow is:

```text
User
 │
 ▼
Register / Login
 │
 ▼
NestJS Authentication Module
 │
 ▼
Credential Verification
 │
 ▼
Argon2 Password Verification
 │
 ▼
JWT Authentication
 │
 ▼
Authenticated API Requests
```

Authentication configuration is managed through environment variables.

The backend also applies rate limiting to selected login and registration operations.

The current example configuration defines:

- Login: 5 requests per 60 seconds
- Registration: 3 requests per 60 seconds

These values are configuration defaults and may differ between environments.

---

# 11. Authorization

The platform uses role-based authorization.

The main application roles are:

```text
CANDIDATE
RECRUITER
ADMIN
```

These roles are defined in the Prisma user model.

Authorization is enforced by the backend.

Conceptually:

```text
User
 │
 ├── CANDIDATE
 │
 ├── RECRUITER
 │
 └── ADMIN
```

Frontend navigation and page access reflect the authenticated user's role.

However, frontend restrictions are not considered a security boundary. The backend remains responsible for enforcing authorization on protected operations.

---

# 12. User Architecture

Users are represented by the backend `User` model.

The current model includes:

- Unique email address
- Password hash
- First and last name
- User role
- User status
- Demo-account indicator
- Creation and update timestamps

A user can be associated with a candidate profile or recruiter profile.

The current user statuses are:

```text
ACTIVE
PENDING
SUSPENDED
DELETED
```

The user architecture supports the platform's main roles:

- Candidate
- Recruiter
- Admin

Detailed user and profile relationships are documented in `architecture/database.md`.

---

# 13. Candidate Architecture

Candidate functionality is connected to the authenticated user through a candidate profile.

The current candidate model includes information such as:

- Professional headline
- Summary
- Location
- Salary expectations
- Currency
- Availability date
- Remote preference
- CV metadata and retention consent

Candidate profiles are also connected to candidate skills, matches, and applications.

Conceptually:

```text
User
 │
 ▼
Candidate Profile
 │
 ├── Professional Information
 ├── Candidate Skills
 ├── CV Information
 ├── Matches
 └── Applications
```

The candidate profile provides the foundation for candidate-facing functionality.

The exact fields and relationships are defined by the database model.

---

# 14. Skills Architecture

Skills are a central domain concept within MatchIT.

The platform maintains structured skill information.

The current database model defines skill categories such as:

- Frontend
- Backend
- Fullstack
- Mobile
- DevOps
- Cloud
- Data
- AI/ML
- Security
- Database
- Testing
- Project Management
- Design
- Other

Candidate skills connect candidates with skills and can include:

- Proficiency level
- Years of experience
- Source
- Confidence
- Verification status

Candidate skill sources include self-reported information, CV extraction, AI extraction, assessments, and recruiter confirmation.

Jobs can also be associated with structured skill requirements:

```text
Candidate
    │
    ▼
Candidate Skills
    │
    ▼
   Skill
    ▲
    │
Job Requirements
    ▲
    │
   Job
```

Job requirements can include a minimum skill level, a required indicator, and an optional weight.

The exact operations and workflows are defined by the backend implementation.

---

# 15. Job Architecture

Jobs represent IT vacancies managed through the recruiter experience.

The current job model includes:

- Title
- Description
- Company
- Creating recruiter
- Location
- Employment type
- Work mode
- Salary range
- Currency
- Status
- Publication date
- Expiration date

The supported employment types include:

- Full-time
- Part-time
- Contract
- Freelance
- Internship

The supported work modes include:

- Remote
- Hybrid
- On-site
- Flexible

The current job statuses are:

```text
DRAFT
PUBLISHED
PAUSED
CLOSED
ARCHIVED
```

Conceptually:

```text
Company
   │
   ▼
Job
   │
   ├── Job Information
   ├── Required Skills
   ├── Preferred / Optional Requirements
   ├── Matches
   └── Applications
```

The actual fields, relationships, and supported operations are defined by the backend implementation.

---

# 16. Company Architecture

Jobs are associated with a company context.

The current company model includes:

- Name
- Unique slug
- Website
- Description
- Location
- Creation and update timestamps

Companies are related to recruiters and jobs.

Conceptually:

```text
Recruiter
    │
    ▼
Company
    │
    ▼
   Jobs
```

Company-related functionality is part of the recruiter experience.

The database documentation defines the detailed relationships.

---

# 17. Matching Architecture

Matching connects candidate information with job information.

The current database model contains a dedicated `Match` entity connecting a candidate and a job.

A match can store:

- Overall score
- Skill score
- Experience score
- Location score
- Salary score
- Availability score
- Preference score
- Explanation data
- Calculation timestamp

Conceptually:

```text
Candidate
 │
 ├── Skills
 ├── Experience
 ├── Location
 ├── Salary
 ├── Availability
 └── Preferences
       │
       ▼
    Matching
       │
       ▼
      Job
```

The database structure supports storing multiple matching dimensions.

The exact matching algorithm, scoring model, calculation triggers, and implementation status should be documented separately when confirmed by the backend implementation.

---

# 18. Application Architecture

Applications connect candidates with jobs.

The current `Application` model contains:

- Job reference
- Candidate reference
- Optional cover letter
- Application status
- Creation and update timestamps

The current application statuses are:

```text
PENDING
REVIEWING
ACCEPTED
REJECTED
WITHDRAWN
```

Conceptually:

```text
Candidate
    │
    ▼
Application
    ▲
    │
   Job
```

Application data is managed by the backend.

The database also retains legacy CV metadata on the application model to preserve existing records. Current candidate CV functionality is represented separately on the candidate model.

The exact application workflows and transition rules are defined by the backend implementation.

---

# 19. Dashboard Architecture

The frontend provides role-specific dashboard experiences.

Conceptually:

```text
Authenticated User
       │
       ▼
      Role
       │
 ┌─────┼─────┐
 ▼     ▼     ▼
Candidate Recruiter Admin
Dashboard Dashboard Dashboard
```

## Candidate Dashboard

The candidate dashboard is designed to present candidate-related information, such as profile information, applications, matches, and job discovery.

## Recruiter Dashboard

The recruiter dashboard is designed to present recruiter-related information, such as company and job information and application activity.

## Admin Dashboard

The admin dashboard provides access to administrative functionality.

The exact dashboard content depends on the available backend functionality and frontend implementation.

---

# 20. Job Discovery Architecture

Job discovery is provided through the frontend and backend API.

The conceptual flow is:

```text
Candidate
   │
   ▼
Job Discovery
   │
   ├── Search
   ├── Location
   ├── Work Mode
   ├── Employment Type
   ├── Salary
   ├── Skills
   ├── Sorting
   └── Pagination
   │
   ▼
Job Results
   │
   ▼
Job Details
```

The frontend sends supported search and filter parameters to the backend.

The backend is responsible for processing the request and returning the corresponding results.

The exact supported filters and query parameters are maintained in `architecture/api.md`.

---

# 21. API Architecture

The frontend communicates with the backend through a REST API.

The backend uses the `/api/v1` global API prefix.

```text
React + Vite
      │
      │ HTTP
      ▼
NestJS REST API
      │
      ▼
Prisma
      │
      ▼
PostgreSQL
```

The API is the communication boundary between frontend and backend.

The frontend does not directly access database tables.

The frontend API base URL is configurable through environment configuration. For local development, the Vite configuration proxies `/api` requests to the backend.

Detailed endpoint information is maintained in `architecture/api.md`.

---

# 22. Backend API Areas

The backend application currently registers modules for the following areas:

- Applications
- Authentication
- Candidates
- Companies
- Content
- Dashboard
- Health
- Jobs
- Matching
- Recruiters
- Settings
- Skills
- Users

The database module provides the database integration layer.

The API exposes functionality through these modules as implementation progresses.

The exact endpoints, HTTP methods, request schemas, response schemas, and authorization requirements are documented separately in `architecture/api.md`.

---

# 23. Content Architecture

MatchIT includes a content module for managing localized content.

The current database structure separates content pages from their language-specific translations.

A content page can have multiple translations.

Each translation includes information such as:

- Locale
- Slug
- Title
- Content
- Publication status
- Publication timestamp
- Last updating user

The current content statuses are:

```text
DRAFT
PUBLISHED
PRIVATE
ARCHIVED
```

Conceptually:

```text
Content Page
     │
     ├── English Translation
     │
     └── Dutch Translation
```

This structure allows localized content to be managed independently for each language.

The available public and administrative operations are documented in `architecture/api.md`.

---

# 24. Database Architecture

PostgreSQL is used as the relational database.

Prisma is used by the NestJS backend to access the database.

The current Prisma schema contains models for:

- User
- Candidate
- Recruiter
- Company
- Job
- Skill
- CandidateSkill
- JobRequirement
- Match
- Application
- SystemSetting
- ContentPage
- ContentTranslation

The database stores structured application data used by the platform.

```text
NestJS
   │
   ▼
Prisma
   │
   ▼
PostgreSQL
```

The detailed database model, entities, relationships, enums, indexes, and constraints are documented in:

`architecture/database.md`

---

# 25. Data Flow

A typical application request follows this flow:

```text
User
 │
 ▼
Frontend
 │
 ▼
API Request
 │
 ▼
NestJS Controller
 │
 ▼
Backend Service
 │
 ▼
Prisma
 │
 ▼
PostgreSQL
 │
 ▼
Backend Response
 │
 ▼
Frontend
 │
 ▼
User
```

The backend validates and processes incoming requests.

Business logic and database operations are executed on the backend.

The frontend presents the resulting response to the user.

---

# 26. Validation

Input validation is handled by the backend.

The backend uses NestJS `ValidationPipe` with the following configuration:

- `whitelist: true`
- `transform: true`
- `forbidNonWhitelisted: true`

This configuration:

- Removes properties that are not allowed by the validation metadata.
- Transforms incoming values where applicable.
- Rejects requests containing non-whitelisted properties.

The frontend may also provide immediate form validation to improve the user experience.

Frontend validation does not replace backend validation.

---

# 27. Security Architecture

Security is applied across the application layers.

```text
Frontend
   │
   ▼
API Boundary
   │
   ▼
Authentication
   │
   ▼
Authorization
   │
   ▼
Validation
   │
   ▼
Business Logic
   │
   ▼
Database
```

Important security principles include:

- Argon2 password hashing
- JWT-based authentication
- Role-based authorization
- Server-side validation
- Protected API endpoints
- Controlled data access
- Rate limiting for selected authentication operations
- Explicit CORS configuration
- Secure handling of environment variables and secrets
- Controlled CV upload configuration

The backend uses CORS origins configured through environment variables. Credentials are enabled, and wildcard origins are not permitted by the documented configuration.

Detailed security requirements and implementation information are documented in:

`architecture/security.md`

---

# 28. Backend Module Structure

The backend uses a modular structure within one NestJS application.

```text
NestJS Application
│
├── Applications
├── Auth
├── Candidates
├── Companies
├── Content
├── Dashboard
├── Database
├── Health
├── Jobs
├── Matching
├── Recruiters
├── Settings
├── Skills
└── Users
```

The module structure keeps related functionality separated while allowing the application to operate as one backend.

Shared functionality and infrastructure are organized separately from the domain modules.

---

# 29. Frontend-to-Backend Separation

The application maintains a clear separation between presentation and business logic.

```text
Frontend
│
├── UI
├── Navigation
├── Forms
├── Authentication Context
├── Internationalization
└── API Services
        │
        ▼
Backend
│
├── Authentication
├── Authorization
├── Validation
├── Business Logic
├── Domain Modules
└── Database Access
        │
        ▼
    PostgreSQL
```

This separation allows the frontend and backend to evolve independently while communicating through a defined API contract.

---

# 30. Deployment Architecture

The application is designed to run as separate frontend and backend applications.

Conceptually:

```text
GitHub
  │
  ├───────────────┐
  ▼               ▼
Frontend         Backend
  │               │
  ▼               ▼
Deployment       Deployment
  │               │
  └───────┬───────┘
          ▼
      PostgreSQL
```

Vercel is a suitable deployment option for the frontend.

The exact production hosting provider, backend infrastructure, database hosting, networking, and deployment pipeline are configured separately from the application architecture.

No specific production infrastructure should be assumed unless it is documented in the deployment configuration or a corresponding Architecture Decision Record.

---

# 31. Environment Configuration

Environment-specific configuration must not be committed to source control.

The frontend uses environment configuration for the backend API endpoint.

Example:

```text
VITE_API_BASE_URL=http://localhost:3000/api/v1
```

The Vite development server also proxies `/api` requests to `http://localhost:3000`.

The backend uses environment configuration for application and infrastructure settings, including:

```text
NODE_ENV=
PORT=
DATABASE_URL=
JWT_SECRET=
CORS_ORIGIN=
```

Additional backend configuration includes:

```text
AUTH_LOGIN_TTL_MS=
AUTH_LOGIN_LIMIT=
AUTH_REGISTER_TTL_MS=
AUTH_REGISTER_LIMIT=
CV_UPLOAD_DIR=
CV_MAX_FILE_SIZE_BYTES=
```

The backend example configuration also includes optional settings for demo data and E2E test accounts.

Actual secret values must remain outside the repository.

Example environment files should contain placeholders or safe development defaults only.

---

# 32. Development Structure

The project uses separate repositories for frontend, backend, and documentation.

The local development architecture follows this structure:

```text
Frontend Application
        │
        ▼
Backend API
        │
        ▼
PostgreSQL Database
```

The frontend communicates with the backend API.

The backend communicates with PostgreSQL through Prisma.

The backend repository provides scripts for installation, database setup, seeding, and local E2E testing.

Changes to frontend functionality must use the backend API rather than direct database access.

---

# 33. Architecture Principles

## 33.1 Separation of Responsibilities

Frontend, backend, and database responsibilities remain clearly separated.

## 33.2 Backend-Owned Business Logic

Business-critical rules and authorization decisions are handled by the backend.

## 33.3 API-Based Communication

Frontend and backend communicate through the REST API.

## 33.4 Role-Based Access

Platform functionality is organized around Candidate, Recruiter, and Admin roles.

## 33.5 Structured Data

Candidates, skills, jobs, companies, matches, content, and applications are represented as structured platform data.

## 33.6 Modular Design

Related functionality is organized into logical NestJS modules.

## 33.7 Multilingual Interface

User-facing functionality supports the platform's English and Dutch languages.

## 33.8 Configuration Outside Source Code

Environment-specific configuration and secrets are managed outside committed application source code.

## 33.9 Implementation-Based Documentation

Architecture documentation should distinguish between implemented functionality, database structures, and planned product capabilities.

---

# 34. Current Architecture Summary

The MatchIT architecture can be summarized as follows:

```text
                    MatchIT
                       │
          ┌────────────┴────────────┐
          │                         │
       Frontend                  Backend
          │                         │
      React 19                   NestJS 11
      Vite 8                     TypeScript
      TypeScript                 Domain Modules
      React Router               JWT Authentication
      Oxlint                     Argon2
      Vitest                     Validation
          │                         │
          └─────── REST API ────────┘
                                    │
                                  Prisma
                                    │
                                    ▼
                               PostgreSQL
```

The main product domains include:

```text
Authentication
Users
Candidates
Recruiters
Companies
Skills
Jobs
Matching
Applications
Dashboards
Content Management
Administration
Internationalization
```

These domains describe the platform's functional scope. Their presence in this overview does not imply that every planned capability is fully implemented.

---

# 35. Architecture Status

**Version:** 0.4.0  
**Status:** Architecture Baseline  
**Last updated:** 2026-12-07

This document describes the known architecture of MatchIT based on the current frontend and backend repositories.

Detailed implementation information is maintained in:

- `architecture/database.md`
- `architecture/api.md`
- `architecture/security.md`

Product functionality is defined in:

- `product/vision.md`
- `product/requirements.md`
- `product/roadmap.md`

Architecture documentation must remain consistent with the current frontend and backend implementations.

When implementation changes affect system structure, API behavior, security, or data relationships, the relevant documentation should be reviewed and updated accordingly.