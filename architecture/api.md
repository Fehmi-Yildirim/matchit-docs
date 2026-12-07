# MatchIT — API Specification

**Document:** `api.md`  
**Version:** `0.5.0`  
**Status:** Current API Specification  
**Last updated:** 2026-12-07

---

# 1. Purpose

This document describes the REST API of the MatchIT platform.

The API is the communication layer between the frontend and backend.

```text
matchit-frontend
       │
       │ HTTP / JSON
       ▼
matchit-backend
       │
       ▼
Prisma / PostgreSQL
```

The frontend does not access PostgreSQL directly.

The backend is responsible for:

- Authentication
- Authorization
- Request validation
- Business logic
- Database access
- User management
- Candidate profiles
- Recruiter profiles
- Company management
- Skills
- Job management
- Job requirements
- Applications
- Candidate skills
- Candidate/job matching
- CV management
- Content management
- Platform settings
- Dashboard functionality

The actual NestJS controllers, DTOs, guards, services, automated tests, and generated Swagger documentation are the implementation source of truth.

This document describes the documented API contract and must be updated when the backend implementation changes.

---

# 2. API Base Path

The backend uses the global API prefix:

```text
/api/v1
```

Examples:

```http
POST /api/v1/auth/login
GET  /api/v1/jobs
GET  /api/v1/skills
GET  /api/v1/matches/me
```

The global prefix is configured in the NestJS application bootstrap.

---

# 3. Local API

The backend listens on the configured application port.

The default local configuration is:

```text
http://localhost:3000
```

The local API base URL is therefore:

```text
http://localhost:3000/api/v1
```

The port can be changed through backend environment configuration.

---

# 4. API Format

The API uses JSON for normal requests and responses.

```http
Content-Type: application/json
```

File upload endpoints may use multipart form data.

The API uses UUID identifiers for domain resources where defined by the Prisma schema and corresponding DTOs.

The exact request and response structures are defined by the backend implementation.

---

# 5. Authentication

Authentication uses JWT bearer tokens.

The login operation returns an authentication result containing the information required for authenticated API requests.

Protected requests use the following header:

```http
Authorization: Bearer <accessToken>
```

The backend validates the token before allowing access to protected endpoints.

Authentication is implemented using:

- JWT authentication guard
- JWT strategy
- Bearer authentication
- Role-based guards where required

Authentication configuration is managed through backend environment variables.

Selected authentication operations are protected by rate limiting.

The frontend must never be treated as the authority for authentication or authorization decisions.

---

# 6. Roles

The platform supports the following application roles:

```text
CANDIDATE
RECRUITER
ADMIN
```

Role-based authorization is enforced by the backend.

The frontend may adapt its navigation and user interface according to the authenticated role.

Frontend restrictions are not a security boundary. The backend remains authoritative for access control.

---

# 7. Request Validation

Incoming requests are validated using NestJS validation mechanisms.

The global validation configuration enables:

```text
whitelist
transform
forbidNonWhitelisted
```

This means:

- DTO validation is applied to incoming data.
- Known values can be transformed to expected types.
- Unsupported properties are rejected.

Validation rules are defined by individual DTOs.

The frontend may also provide immediate form validation, but backend validation remains authoritative.

---

# 8. Authentication API

The authentication controller exposes registration, login, and demo login operations.

## 8.1 Register

```http
POST /api/v1/auth/register
```

Creates a user account.

The request is validated by the registration DTO.

The exact accepted fields, permitted registration roles, and response structure are defined by the current backend implementation.

**Security requirement:** Public registration must not allow users to grant themselves administrative privileges. The backend must enforce permitted registration roles independently of client input.

## 8.2 Login

```http
POST /api/v1/auth/login
```

Authenticates a user.

The endpoint validates credentials and returns the authentication result.

Protected API requests use JWT bearer authentication.

## 8.3 Demo Login

```http
POST /api/v1/auth/demo-login
```

Provides the demo-login operation exposed by the authentication controller.

The accepted request fields, account restrictions, and response structure must be taken from the corresponding DTO and service implementation.

---

# 9. Users API

The Users API manages platform user accounts.

## 9.1 Current User

```http
GET /api/v1/users/me
```

Authentication required.

Returns information about the authenticated user.

## 9.2 Update Current User

```http
PATCH /api/v1/users/me
```

Authentication required.

Updates the authenticated user's information according to the accepted user update DTO.

## 9.3 Create User

```http
POST /api/v1/users
```

Creates a user account.

Authentication and authorization requirements are enforced by the backend.

## 9.4 List Users

```http
GET /api/v1/users
```

Returns user accounts available to the authorized requester.

## 9.5 Get User

```http
GET /api/v1/users/:id
```

Returns a specific user according to the backend authorization rules.

## 9.6 Update User

```http
PATCH /api/v1/users/:id
```

Updates a user account according to the backend authorization rules.

## 9.7 Delete User

```http
DELETE /api/v1/users/:id
```

Deletes a user account according to the backend authorization rules.

---

# 10. Candidate API

Candidate functionality is exposed through the Candidates resource.

## 10.1 Get My Candidate Profile

```http
GET /api/v1/candidates/me
```

Returns the candidate profile belonging to the authenticated user.

## 10.2 Create Candidate Profile

```http
POST /api/v1/candidates
```

Creates a candidate profile.

The user relationship should be derived from the authenticated request wherever required by the backend implementation.

## 10.3 Update Candidate Profile

```http
PATCH /api/v1/candidates/me
```

Updates the candidate profile belonging to the authenticated user.

The exact request fields and validation rules are defined by the current Candidate DTO.

---

# 11. Candidate CV API

The Candidates controller exposes CV management operations.

## 11.1 Upload CV

```http
POST /api/v1/candidates/me/cv
```

Uploads a CV for the authenticated candidate.

The endpoint supports CV upload functionality.

The exact multipart field name, accepted file types, file size limits, and response structure are defined by the backend implementation.

## 11.2 Get My CV

```http
GET /api/v1/candidates/me/cv
```

Retrieves the CV associated with the authenticated candidate.

The exact response format depends on the implementation.

## 11.3 Delete My CV

```http
DELETE /api/v1/candidates/me/cv
```

Deletes the CV associated with the authenticated candidate.

CV storage, retention, and deletion behavior are controlled by the backend.

---

# 12. Candidate Skills API

Candidate skills are exposed through the Candidate Skills controller.

The controller base path is:

```text
/api/v1/candidates/me/skills
```

These endpoints manage skills associated with the authenticated candidate.

## 12.1 List My Skills

```http
GET /api/v1/candidates/me/skills
```

Returns the skills associated with the authenticated candidate.

## 12.2 Add Candidate Skill

```http
POST /api/v1/candidates/me/skills
```

Adds a skill to the authenticated candidate's profile.

The accepted fields and validation rules are defined by the corresponding DTO.

## 12.3 Update Candidate Skill

```http
PATCH /api/v1/candidates/me/skills/:id
```

Updates an existing candidate skill relationship.

## 12.4 Remove Candidate Skill

```http
DELETE /api/v1/candidates/me/skills/:id
```

Removes a skill from the authenticated candidate's profile.

Candidate skill ownership must be enforced by the backend.

---

# 13. Recruiter API

Recruiter functionality is exposed through the Recruiters resource.

## 13.1 Get My Recruiter Profile

```http
GET /api/v1/recruiters/me
```

Returns the recruiter profile belonging to the authenticated user.

## 13.2 Update My Recruiter Profile

```http
PATCH /api/v1/recruiters/me
```

Updates the authenticated recruiter's profile.

Recruiter data includes the recruiter's company relationship and may include additional profile fields.

The exact accepted fields are defined by the current backend DTOs.

---

# 14. Company API

Companies are managed through the authenticated recruiter context.

## 14.1 Create Company

```http
POST /api/v1/companies
```

Creates a company.

The backend manages the association between the company and the authenticated recruiter according to its business rules.

## 14.2 Get My Company

```http
GET /api/v1/companies/me
```

Returns the company associated with the authenticated recruiter.

## 14.3 Update My Company

```http
PATCH /api/v1/companies/me
```

Updates the company associated with the authenticated recruiter.

The exact request fields and validation rules are defined by the current backend DTOs.

The documented API does not expose a company deletion endpoint.

---

# 15. Skills API

Skills are shared platform resources.

## 15.1 List Skills

```http
GET /api/v1/skills
```

Returns available platform skills.

Supports the query parameters defined by the corresponding DTO.

## 15.2 Get Skill

```http
GET /api/v1/skills/:id
```

Returns a specific skill.

## 15.3 Create Skill

```http
POST /api/v1/skills
```

Creates a platform skill.

## 15.4 Update Skill

```http
PATCH /api/v1/skills/:id
```

Updates a platform skill.

## 15.5 Delete Skill

```http
DELETE /api/v1/skills/:id
```

Deletes a platform skill.

Administrative authorization is enforced by the backend where required.

---

# 16. Jobs API

Jobs are managed through the Jobs resource.

The Jobs API supports recruiter job management and candidate job discovery.

## 16.1 Create Job

```http
POST /api/v1/jobs
```

Creates a new job according to the authenticated recruiter's permissions and company relationship.

Ownership information is managed by the backend.

The exact request fields and validation rules are defined by the job creation DTO.

## 16.2 Get Jobs

```http
GET /api/v1/jobs
```

Returns jobs according to the authenticated user's role and the backend access rules.

Candidate job discovery and recruiter job management are handled through this resource.

## 16.3 Get Job

```http
GET /api/v1/jobs/:jobId
```

Returns a specific job according to the backend authorization rules.

## 16.4 Update Job

```http
PATCH /api/v1/jobs/:jobId
```

Updates a job according to the authenticated user's permissions and job ownership.

---

# 17. Job Status Operations

The Jobs controller exposes the following status operations.

## 17.1 Publish Job

```http
POST /api/v1/jobs/:jobId/publish
```

Publishes a job according to the backend's permitted status transitions.

## 17.2 Pause Job

```http
POST /api/v1/jobs/:jobId/pause
```

Pauses a job.

## 17.3 Resume Job

```http
POST /api/v1/jobs/:jobId/resume
```

Resumes a paused job.

## 17.4 Close Job

```http
POST /api/v1/jobs/:jobId/close
```

Closes a job.

## 17.5 Reopen Job

```http
POST /api/v1/jobs/:jobId/reopen
```

Reopens a job according to the backend's permitted status transitions.

The exact status transition rules and resulting timestamps are defined by the Jobs service.

---

# 18. Job Requirements API

Job requirements connect jobs with platform skills.

The Jobs controller exposes the following operations.

## 18.1 Get Requirements

```http
GET /api/v1/jobs/:jobId/requirements
```

Returns the requirements belonging to the specified job.

## 18.2 Create Requirement

```http
POST /api/v1/jobs/:jobId/requirements
```

Creates a job requirement.

## 18.3 Update Requirement

```http
PATCH /api/v1/jobs/:jobId/requirements/:requirementId
```

Updates an individual job requirement.

## 18.4 Replace Requirements

```http
PATCH /api/v1/jobs/:jobId/requirements
```

Replaces the job's requirement configuration.

## 18.5 Remove Requirement

```http
DELETE /api/v1/jobs/:jobId/requirements/:skillId
```

Removes a requirement associated with the specified skill.

The exact request fields, validation rules, and transaction behavior are defined by the backend implementation.

---

# 19. Applications API

Applications connect candidates with jobs.

## 19.1 Create Application

```http
POST /api/v1/jobs/:jobId/applications
```

Creates an application for the specified job.

Candidate ownership is managed by the backend.

## 19.2 List Candidate Applications

```http
GET /api/v1/applications
```

Returns applications available to the authenticated candidate.

## 19.3 Get Candidate Application

```http
GET /api/v1/applications/:applicationId
```

Returns an application according to the backend authorization rules.

## 19.4 Withdraw Application

```http
PATCH /api/v1/applications/:applicationId/withdraw
```

Withdraws an application according to the backend's business rules.

---

# 20. Application CV API

The Applications controller exposes an operation for retrieving an application-related CV.

```http
GET /api/v1/applications/:applicationId/cv
```

Retrieves the CV associated with the specified application.

Access must be restricted according to the authenticated user's relationship with the application.

The exact response format and file delivery behavior are defined by the backend implementation.

---

# 21. Recruiter Applications API

Recruiters have a separate application view.

## 21.1 List Recruiter Applications

```http
GET /api/v1/recruiter/applications
```

Returns applications associated with jobs belonging to the authenticated recruiter's company.

## 21.2 Get Recruiter Application

```http
GET /api/v1/recruiter/applications/:applicationId
```

Returns an application according to recruiter ownership and backend authorization rules.

## 21.3 Update Application Status

```http
PATCH /api/v1/recruiter/applications/:applicationId/status
```

Updates an application's status.

The documented application status values and valid transitions must be verified against the current application DTOs and service implementation.

---

# 22. Matching API

Matching functionality is exposed through the Matches controller.

The controller base path is:

```text
/api/v1/matches
```

The backend exposes matching operations for candidates and recruiters.

## 22.1 Get My Matches

```http
GET /api/v1/matches/me
```

Returns matching information associated with the authenticated candidate.

## 22.2 Get My Match for a Job

```http
GET /api/v1/matches/me/jobs/:jobId
```

Returns matching information for the authenticated candidate and the specified job.

## 22.3 Get Recruiter Job Matches

```http
GET /api/v1/matches/recruiter/jobs
```

Returns matching information for jobs available to the authenticated recruiter.

## 22.4 Get Candidates for a Job

```http
GET /api/v1/matches/jobs/:jobId/candidates
```

Returns candidate matching information for the specified job.

The matching algorithm, scoring rules, filters, sorting, and response structure are defined by the matching service and corresponding DTOs.

The existence of these routes confirms that matching functionality is exposed through the REST API. It does not by itself define the algorithm or guarantee a particular score interpretation.

---

# 23. Dashboard API

The platform provides role-specific dashboard functionality.

## 23.1 Candidate Dashboard

```http
GET /api/v1/candidates/me/dashboard
```

Returns dashboard information for the authenticated candidate.

## 23.2 Recruiter Dashboard

```http
GET /api/v1/recruiters/me/dashboard
```

Returns dashboard information for the authenticated recruiter.

The exact response fields are defined by the backend implementation.

---

# 24. Content API

The platform exposes a public content endpoint.

## 24.1 Get Content

```http
GET /api/v1/content/:slug/:locale
```

Retrieves content using its slug and locale.

The exact supported locales, publication rules, and response fields are defined by the content service.

---

# 25. Admin Content API

Administrative content management is exposed through the Admin Content controller.

The controller base path is:

```text
/api/v1/admin/content
```

## 25.1 List Content

```http
GET /api/v1/admin/content
```

Returns content records available to the authorized administrator.

## 25.2 Create Content

```http
POST /api/v1/admin/content
```

Creates a content record.

## 25.3 Get Content Record

```http
GET /api/v1/admin/content/:id
```

Returns a specific content record.

## 25.4 Update Translation

```http
PATCH /api/v1/admin/content/:id/translations/:locale
```

Updates a translation for the specified content record and locale.

## 25.5 Update Translation Status

```http
PATCH /api/v1/admin/content/:id/translations/:locale/status
```

Updates the status of a content translation.

## 25.6 Publish Translation

```http
POST /api/v1/admin/content/:id/translations/:locale/publish
```

Publishes a content translation.

## 25.7 Unpublish Translation

```http
POST /api/v1/admin/content/:id/translations/:locale/unpublish
```

Unpublishes a content translation.

## 25.8 Delete Translation

```http
DELETE /api/v1/admin/content/:id/translations/:locale
```

Deletes a translation.

## 25.9 Delete Content

```http
DELETE /api/v1/admin/content/:id
```

Deletes a content record.

All administrative authorization and publication rules are enforced by the backend.

---

# 26. Settings API

The Settings controller exposes CV retention settings.

## 26.1 Get CV Retention Settings

```http
GET /api/v1/settings/cv-retention
```

Returns the configured CV retention settings.

## 26.2 Update CV Retention Settings

```http
PATCH /api/v1/settings/cv-retention
```

Updates the CV retention settings according to the backend's validation and authorization rules.

The exact fields and permitted values are defined by the settings DTO.

---

# 27. Health API

The backend provides a health endpoint.

```http
GET /api/v1/health
```

The health controller exposes the backend health operation.

The exact response structure and checks are defined by the health controller.

---

# 28. Swagger / OpenAPI

The backend exposes generated Swagger documentation.

The documented Swagger path is:

```text
/api/docs
```

Swagger availability depends on the backend environment configuration. The documentation is not necessarily exposed in production.

The generated OpenAPI specification should be used to verify:

- Registered endpoints
- HTTP methods
- Request schemas
- Response schemas
- Query parameters
- Authentication requirements
- Available DTO properties

The generated Swagger specification should remain consistent with the backend controllers and DTOs.

---

# 29. HTTP Status Codes

The backend uses standard HTTP status codes according to the operation.

Common responses include:

| Status | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 400 | Invalid request or business rule |
| 401 | Authentication required or invalid |
| 403 | Insufficient permissions |
| 404 | Resource not found |
| 409 | Resource conflict |
| 500 | Internal server error |

The exact status returned by each endpoint is defined by the implementation.

---

# 30. Authorization Model

Authorization is enforced by the backend.

The documented domain access model is:

```text
Candidate
    │
    ├── Own candidate profile
    ├── Own CV
    ├── Own candidate skills
    ├── Own applications
    ├── Job discovery
    └── Candidate matching

Recruiter
    │
    ├── Own recruiter profile
    ├── Own company
    ├── Own company jobs
    ├── Own company applications
    └── Job candidate matching

Admin
    │
    ├── User management
    ├── Skill management
    ├── Content management
    └── Platform settings
```

This diagram represents the documented domain access model. Exact role and ownership requirements must be verified against the guards and authorization decorators on individual routes.

---

# 31. Resource Ownership

The API avoids relying on client-provided ownership identifiers when those values can be derived from authentication.

Examples include:

```text
companyId
createdByRecruiterId
candidateId
```

The backend is responsible for validating ownership and access to resources.

Clients must not be trusted to determine which users, companies, candidates, or applications they are allowed to access.

---

# 32. Frontend API Usage

The frontend communicates with the backend through HTTP API requests.

The frontend API base URL is configured through:

```text
VITE_API_BASE_URL
```

The documented frontend integration areas include:

- Authentication
- User information
- Candidate profiles
- Candidate CV management
- Candidate skills
- Recruiter profiles
- Companies
- Jobs
- Job discovery
- Job requirements
- Applications
- Skills
- Matching
- Dashboards
- Content

Frontend components must not access the database directly.

The frontend must handle authentication and API errors according to the backend contract.

---

# 33. API and Database Separation

The API contract is independent of the Prisma database representation.

The backend follows this general request flow:

```text
HTTP Request
     │
     ▼
Controller
     │
     ▼
DTO / Validation
     │
     ▼
Guard / Authorization
     │
     ▼
Service
     │
     ▼
Prisma
     │
     ▼
PostgreSQL
     │
     ▼
HTTP Response
```

Database entities are not automatically exposed as public API contracts.

Controllers and response DTOs define the external API behavior.

---

# 34. Error Handling

The backend uses NestJS exception handling and request validation.

Invalid requests can result in validation or business-rule errors.

The exact response structure is determined by the current NestJS implementation.

This document does not assume a custom error format unless it is implemented and documented by the backend.

---

# 35. Pagination and Filtering

Pagination, filtering, and sorting are implemented where required by individual endpoints.

The Jobs discovery endpoint supports the filters defined by its query DTO.

Matching endpoints may expose additional filtering and sorting capabilities as defined by their DTOs.

The exact query parameter names, accepted values, defaults, and response structures must be verified against the corresponding DTOs and services.

Other endpoints should only document pagination or filtering when supported by their controller and DTO.

---

# 36. API Security

The backend applies authentication and authorization to protected resources.

Security responsibilities include:

- JWT authentication
- Role-based authorization
- DTO validation
- UUID validation where applicable
- Resource ownership checks
- Protected company access
- Protected job access
- Protected application access
- Protected candidate CV access
- Protected candidate skill access
- Rate limiting for selected authentication operations
- Trusted CORS origin configuration

Database credentials and backend secrets remain backend-only.

Public registration must not allow unauthorized role escalation.

CV files and other candidate information must only be accessible to authorized users.

---

# 37. Current API Resources

The following resource areas are exposed by the backend controllers.

| Resource | Documented functionality |
|---|---|
| Authentication | Registration, login, demo login |
| Users | Current user, user administration |
| Candidates | Candidate profile |
| Candidate CV | Upload, retrieve, delete |
| Candidate Skills | List, add, update, remove |
| Recruiters | Recruiter profile |
| Companies | Create, retrieve, update |
| Skills | List, retrieve, create, update, delete |
| Jobs | Create, list, retrieve, update |
| Job Status | Publish, pause, resume, close, reopen |
| Job Requirements | Create, read, update, replace, remove |
| Applications | Apply, list, retrieve, withdraw |
| Application CV | Retrieve application CV |
| Recruiter Applications | List, retrieve, update status |
| Matching | Candidate and recruiter matching |
| Dashboard | Candidate and recruiter dashboards |
| Content | Public localized content |
| Admin Content | Content and translation management |
| Settings | CV retention settings |
| Health | Backend health check |

The table describes controller-level functionality. Actual availability, authorization, and response behavior remain subject to the backend implementation.

---

# 38. Current Endpoint Overview

The following table summarizes the endpoint paths exposed by the current backend controllers.

The table is a controller-level inventory. Exact authentication requirements, DTO schemas, and response structures must be verified against the implementation.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/auth/register` | Register |
| POST | `/api/v1/auth/login` | Login |
| POST | `/api/v1/auth/demo-login` | Demo login |
| GET | `/api/v1/users/me` | Current user |
| PATCH | `/api/v1/users/me` | Update current user |
| POST | `/api/v1/users` | Create user |
| GET | `/api/v1/users` | List users |
| GET | `/api/v1/users/:id` | Get user |
| PATCH | `/api/v1/users/:id` | Update user |
| DELETE | `/api/v1/users/:id` | Delete user |
| GET | `/api/v1/candidates/me` | Get candidate profile |
| POST | `/api/v1/candidates` | Create candidate profile |
| PATCH | `/api/v1/candidates/me` | Update candidate profile |
| POST | `/api/v1/candidates/me/cv` | Upload CV |
| GET | `/api/v1/candidates/me/cv` | Retrieve CV |
| DELETE | `/api/v1/candidates/me/cv` | Delete CV |
| GET | `/api/v1/candidates/me/skills` | List candidate skills |
| POST | `/api/v1/candidates/me/skills` | Add candidate skill |
| PATCH | `/api/v1/candidates/me/skills/:id` | Update candidate skill |
| DELETE | `/api/v1/candidates/me/skills/:id` | Remove candidate skill |
| GET | `/api/v1/recruiters/me` | Get recruiter profile |
| PATCH | `/api/v1/recruiters/me` | Update recruiter profile |
| POST | `/api/v1/companies` | Create company |
| GET | `/api/v1/companies/me` | Get company |
| PATCH | `/api/v1/companies/me` | Update company |
| GET | `/api/v1/skills` | List skills |
| GET | `/api/v1/skills/:id` | Get skill |
| POST | `/api/v1/skills` | Create skill |
| PATCH | `/api/v1/skills/:id` | Update skill |
| DELETE | `/api/v1/skills/:id` | Delete skill |
| POST | `/api/v1/jobs` | Create job |
| GET | `/api/v1/jobs` | List jobs |
| GET | `/api/v1/jobs/:jobId` | Get job |
| PATCH | `/api/v1/jobs/:jobId` | Update job |
| POST | `/api/v1/jobs/:jobId/publish` | Publish job |
| POST | `/api/v1/jobs/:jobId/pause` | Pause job |
| POST | `/api/v1/jobs/:jobId/resume` | Resume job |
| POST | `/api/v1/jobs/:jobId/close` | Close job |
| POST | `/api/v1/jobs/:jobId/reopen` | Reopen job |
| GET | `/api/v1/jobs/:jobId/requirements` | Get requirements |
| POST | `/api/v1/jobs/:jobId/requirements` | Create requirement |
| PATCH | `/api/v1/jobs/:jobId/requirements` | Replace requirements |
| PATCH | `/api/v1/jobs/:jobId/requirements/:requirementId` | Update requirement |
| DELETE | `/api/v1/jobs/:jobId/requirements/:skillId` | Remove requirement |
| POST | `/api/v1/jobs/:jobId/applications` | Apply to job |
| GET | `/api/v1/applications` | Candidate applications |
| GET | `/api/v1/applications/:applicationId` | Candidate application detail |
| PATCH | `/api/v1/applications/:applicationId/withdraw` | Withdraw application |
| GET | `/api/v1/applications/:applicationId/cv` | Retrieve application CV |
| GET | `/api/v1/recruiter/applications` | Recruiter applications |
| GET | `/api/v1/recruiter/applications/:applicationId` | Recruiter application detail |
| PATCH | `/api/v1/recruiter/applications/:applicationId/status` | Update application status |
| GET | `/api/v1/matches/me` | Candidate matches |
| GET | `/api/v1/matches/me/jobs/:jobId` | Candidate match for job |
| GET | `/api/v1/matches/recruiter/jobs` | Recruiter job matches |
| GET | `/api/v1/matches/jobs/:jobId/candidates` | Candidates matched to job |
| GET | `/api/v1/candidates/me/dashboard` | Candidate dashboard |
| GET | `/api/v1/recruiters/me/dashboard` | Recruiter dashboard |
| GET | `/api/v1/content/:slug/:locale` | Get localized content |
| GET | `/api/v1/admin/content` | List content |
| POST | `/api/v1/admin/content` | Create content |
| GET | `/api/v1/admin/content/:id` | Get content |
| PATCH | `/api/v1/admin/content/:id/translations/:locale` | Update translation |
| PATCH | `/api/v1/admin/content/:id/translations/:locale/status` | Update translation status |
| POST | `/api/v1/admin/content/:id/translations/:locale/publish` | Publish translation |
| POST | `/api/v1/admin/content/:id/translations/:locale/unpublish` | Unpublish translation |
| DELETE | `/api/v1/admin/content/:id/translations/:locale` | Delete translation |
| DELETE | `/api/v1/admin/content/:id` | Delete content |
| GET | `/api/v1/settings/cv-retention` | Get CV retention settings |
| PATCH | `/api/v1/settings/cv-retention` | Update CV retention settings |
| GET | `/api/v1/health` | Health check |

---

# 39. API Flow

The main documented platform API flows are:

## Candidate

```text
Register / Login
      │
      ▼
Candidate Profile
      │
      ├── CV Management
      │
      ├── Candidate Skills
      │
      ▼
Job Discovery
      │
      ▼
Matching
      │
      ▼
Job Details
      │
      ▼
Application
      │
      ▼
Application Status
```

## Recruiter

```text
Register / Login
      │
      ▼
Recruiter Profile
      │
      ▼
Company
      │
      ▼
Create Job
      │
      ▼
Job Requirements
      │
      ▼
Publish Job
      │
      ▼
Matching
      │
      ▼
Applications
      │
      ▼
Application Status
```

## Admin

```text
Login
  │
  ├── User Management
  │
  ├── Skill Management
  │
  ├── Content Management
  │
  └── Platform Settings
```

---

# 40. API Source of Truth

The backend implementation is authoritative for API behavior.

The verification hierarchy is:

```text
NestJS Controllers
        │
        ▼
DTOs and Validation
        │
        ▼
Guards and Authorization
        │
        ▼
Services
        │
        ▼
Automated Tests
        │
        ▼
Generated Swagger / OpenAPI
        │
        ▼
api.md
```

`api.md` documents the API but does not override the backend implementation.

If an endpoint, request field, response field, status code, or authorization rule differs between this document and the backend, the backend implementation is authoritative.

Discrepancies should be corrected in the documentation after verification.

---

# 41. Related Architecture

The API is part of the following platform architecture:

```text
matchit-frontend/
       │
       ▼
REST API
       │
       ▼
matchit-backend/
       │
       ▼
Prisma
       │
       ▼
PostgreSQL
```

Related documentation:

```text
matchit-docs/
├── product/
│   ├── vision.md
│   ├── requirements.md
│   └── roadmap.md
│
└── architecture/
    ├── architecture.md
    ├── database.md
    ├── api.md
    └── security.md
```

---

# 42. Document Status

**Document:** `api.md`  
**Version:** `0.5.0`  
**Status:** Current API Specification  
**Last updated:** 2026-12-07

This document describes the documented REST API of the MatchIT platform.

The NestJS backend implementation, DTOs, guards, services, automated tests, and generated Swagger/OpenAPI documentation remain the source of truth for API behavior.

The endpoint inventory must be reviewed whenever backend controllers or API routes change.