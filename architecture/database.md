# MatchIT — Database Architecture

**Document:** `database.md`  
**Version:** `0.4.0`  
**Status:** Current Database Architecture  
**Last updated:** 2026-12-07

---

## 1. Purpose

This document describes the database architecture of MatchIT.

The database provides the relational foundation for user accounts, candidate and recruiter profiles, companies, jobs, skills, matching data, job applications, system settings, and localized content.

The database architecture uses:

- PostgreSQL as the relational database;
- Prisma ORM for database access;
- UUIDs as primary identifiers;
- foreign-key relationships for relational integrity;
- indexes and unique constraints for data integrity and query performance;
- timestamps on persisted entities where applicable;
- JSON fields for structured data where appropriate.

The Prisma schema is the authoritative source for the implemented database model.

**Primary schema location:**

```text
matchit-backend/prisma/schema.prisma
```

This document describes the database model. It does not imply that every database entity has a corresponding public API endpoint or frontend feature.

---

## 2. Database Technology

| Area | Technology |
|---|---|
| Database | PostgreSQL |
| ORM | Prisma 7 |
| Identifier type | UUID |
| Database access | Backend application through Prisma |
| Schema definition | `prisma/schema.prisma` |
| Migration system | Prisma Migrate |

The backend is responsible for database access. The frontend communicates with the backend API and does not connect directly to PostgreSQL.

### 2.1 Prisma Enum Types

The current Prisma schema defines the following enum types:

| Prisma enum | Purpose |
|---|---|
| `UserRole` | Defines the platform role assigned to a user |
| `UserStatus` | Defines the status of a user account |
| `EmploymentType` | Defines the employment type of a job |
| `WorkMode` | Defines the work arrangement of a job |
| `JobStatus` | Defines the lifecycle status of a job |
| `SkillCategory` | Defines the category of a skill |
| `CandidateSkillSource` | Defines the source of candidate skill information |
| `ApplicationStatus` | Defines the status of a job application |
| `ContentStatus` | Defines the publication status of localized content |

These identifiers are the exact Prisma enum type names. The enum values are documented in the corresponding entity sections below.

The Prisma schema remains authoritative for the exact values, defaults, and field assignments.

---

## 3. Current Entity Model

The current Prisma schema contains the following models:

- `User`
- `Candidate`
- `Recruiter`
- `Company`
- `Job`
- `Skill`
- `CandidateSkill`
- `JobRequirement`
- `Match`
- `Application`
- `SystemSetting`
- `ContentPage`
- `ContentTranslation`

The main domain relationships are:

```text
User
├── Candidate
│   ├── CandidateSkill ── Skill
│   ├── Match ─────────── Job
│   └── Application ───── Job
│
├── Recruiter
│   ├── Company
│   └── Jobs
│
└── ContentTranslation (updatedBy)

Company
└── Job
    ├── JobRequirement ── Skill
    ├── Match ─────────── Candidate
    └── Application ───── Candidate

ContentPage
└── ContentTranslation

SystemSetting
```

The actual relationship cardinalities, optionality, foreign-key constraints, and deletion behavior are defined in `schema.prisma`.

---

## 4. UUID Strategy

Primary identifiers use UUIDs.

Example:

```text
550e8400-e29b-41d4-a716-446655440000
```

The Prisma schema uses UUID identifiers in the following form:

```prisma
id String @id @default(uuid()) @db.Uuid
```

UUIDs provide globally unique identifiers and are used consistently across the main domain entities.

The exact identifier definition for each model is determined by the Prisma schema.

---

## 5. Timestamp Strategy

Persisted entities use timestamps where applicable:

```text
createdAt
updatedAt
```

The common Prisma definitions are:

```prisma
createdAt DateTime @default(now())
updatedAt DateTime @updatedAt
```

Some domain entities also contain additional date fields, such as:

```text
availabilityDate
publishedAt
expiresAt
calculatedAt
cvExpiresAt
cvConsentAt
```

Not every model contains every timestamp or date field. The Prisma schema defines the exact fields and defaults.

---

## 6. User

**Status:** Implemented in the current Prisma schema

The `User` entity represents authentication identity and platform role information.

Table:

```text
users

id
email
passwordHash
firstName
lastName
role
status
isDemo
createdAt
updatedAt
```

Properties:

- `id` — UUID primary key;
- `email` — unique email address;
- `passwordHash` — stored password hash;
- `firstName` — first name;
- `lastName` — last name;
- `role` — platform role;
- `status` — account status;
- `isDemo` — indicates whether the account is a demo account;
- `createdAt` — creation timestamp;
- `updatedAt` — last update timestamp.

The `role` field uses the Prisma enum type `UserRole`.

Roles:

```text
CANDIDATE
RECRUITER
ADMIN
```

The `status` field uses the Prisma enum type `UserStatus`.

Account statuses:

```text
ACTIVE
PENDING
SUSPENDED
DELETED
```

The default account status is `PENDING`.

A user account can be associated with candidate-specific or recruiter-specific profile information through the corresponding profile relations.

A user can also be associated with content translations through the `updatedBy` relation.

The exact optionality and constraints are defined in the Prisma schema.

---

## 7. Candidate

**Status:** Implemented in the current Prisma schema

The `Candidate` entity connects a user account with professional profile information.

Table:

```text
candidates

id
userId
headline
summary
location
salaryMin
salaryMax
currency
availabilityDate
remotePreference
cvPath
cvOriginalName
cvMimeType
cvSize
cvExpiresAt
cvRetentionConsent
cvConsentAt
createdAt
updatedAt
```

The documented relationship between `User` and `Candidate` is one-to-one:

```text
User
 |
 └── Candidate
```

The `userId` field is unique, ensuring that a user can have at most one associated Candidate record.

Profile fields include:

- `headline` — professional headline;
- `summary` — candidate summary;
- `location` — candidate location;
- `salaryMin` and `salaryMax` — salary expectations;
- `currency` — salary currency;
- `availabilityDate` — availability date;
- `remotePreference` — remote-work preference.

A candidate is also related to:

- `CandidateSkill`;
- `Match`;
- `Application`.

Candidate ownership and access permissions are enforced by the backend application.

---

## 8. Candidate CV Data

CV metadata is stored on the `Candidate` model.

The relevant fields are:

| Field | Description |
|---|---|
| `cvPath` | Stored file path or storage reference |
| `cvOriginalName` | Original uploaded filename |
| `cvMimeType` | File MIME type |
| `cvSize` | File size |
| `cvExpiresAt` | CV expiration date |
| `cvRetentionConsent` | Indicates retention consent |
| `cvConsentAt` | Timestamp associated with consent |

The database stores CV metadata and the storage reference. It does not store the uploaded file contents directly in these fields.

CV upload, retrieval, deletion, retention, and access control are responsibilities of the backend application.

The exact storage implementation and file-handling behavior are maintained in the backend configuration and application code.

---

## 9. Recruiter

**Status:** Implemented in the current Prisma schema

The `Recruiter` entity connects a user account with recruiter-specific information.

Table:

```text
recruiters

id
userId
companyId
jobTitle
createdAt
updatedAt
```

Relationships:

```text
User
 |
 └── Recruiter
      |
      ├── Company
      |
      └── Jobs
```

The `userId` field is unique.

A recruiter can be associated with a company through the optional `companyId` field. This field is indexed for company-based queries.

The exact optionality of the company relationship is defined in the Prisma schema.

---

## 10. Company

**Status:** Implemented in the current Prisma schema

The `Company` entity represents an organization using the platform.

Table:

```text
companies

id
name
slug
website
description
location
createdAt
updatedAt
```

Relationships:

```text
Company
├── Recruiters
└── Jobs
```

The company `slug` is unique.

A company can be associated with multiple recruiters and multiple jobs, according to the current domain model.

---

## 11. Job

**Status:** Implemented in the current Prisma schema

The `Job` entity represents a vacancy managed through the platform.

Table:

```text
jobs

id
companyId
createdByRecruiterId
title
description
location
employmentType
workMode
salaryMin
salaryMax
currency
status
publishedAt
expiresAt
createdAt
updatedAt
```

Relationships:

```text
Company
 |
 └── Job
      ├── JobRequirement
      ├── Match
      └── Application

Recruiter
 |
 └── Job
```

A job belongs to a company and records the recruiter who created it.

The `employmentType` field uses the Prisma enum type `EmploymentType`.

Employment types:

```text
FULL_TIME
PART_TIME
CONTRACT
FREELANCE
INTERNSHIP
```

The `workMode` field uses the Prisma enum type `WorkMode`.

Work modes:

```text
REMOTE
HYBRID
ONSITE
FLEXIBLE
```

The `status` field uses the Prisma enum type `JobStatus`.

Job statuses:

```text
DRAFT
PUBLISHED
PAUSED
CLOSED
ARCHIVED
```

The current schema defines indexes for:

- `companyId`;
- `status`;
- `status` combined with `publishedAt`;
- `status` combined with `expiresAt`;
- `createdAt`.

---

## 12. Skill

**Status:** Implemented in the current Prisma schema

The `Skill` entity provides a normalized skill catalog used by candidate profiles and job requirements.

Table:

```text
skills

id
name
slug
category
description
createdAt
updatedAt
```

The `slug` is unique.

The `category` field uses the Prisma enum type `SkillCategory`.

Skills are connected to:

- `CandidateSkill`;
- `JobRequirement`.

The current skill categories are:

```text
FRONTEND
BACKEND
FULLSTACK
MOBILE
DEVOPS
CLOUD
DATA
AI_ML
SECURITY
DATABASE
TESTING
PROJECT_MANAGEMENT
DESIGN
OTHER
```

The Prisma schema defines the authoritative category values.

---

## 13. CandidateSkill

**Status:** Implemented in the current Prisma schema

`CandidateSkill` represents the relationship between a candidate and a skill.

Table:

```text
candidate_skills

id
candidateId
skillId
proficiencyLevel
yearsOfExperience
source
confidence
verified
createdAt
updatedAt
```

Relationship:

```text
Candidate
    |
    └── CandidateSkill ── Skill
```

The combination of:

```text
candidateId + skillId
```

is unique.

This prevents duplicate candidate-skill relationships.

Indexes are defined for candidate and skill references.

The existence of this database entity does not, by itself, establish that every candidate-skill operation is available through a public API endpoint.

---

## 14. Candidate Skill Source

The `source` field on `CandidateSkill` uses the Prisma enum type `CandidateSkillSource`.

The current enum values are:

```text
SELF_REPORTED
CV
AI_EXTRACTED
ASSESSMENT
VERIFIED
RECRUITER_CONFIRMED
```

This allows the platform to distinguish between self-reported, extracted, assessed, and otherwise confirmed skill information.

Additional fields include:

- `confidence` — an optional confidence value;
- `verified` — indicates whether the skill has been verified.

The default value for `verified` is `false`.

The Prisma schema defines the exact field types, defaults, and allowed values.

---

## 15. Candidate Skill Proficiency

`CandidateSkill` contains:

```text
proficiencyLevel
```

The current Prisma model stores this value as an integer.

The schema does not define a separate proficiency enum.

Consequently, this architecture describes proficiency as an integer rather than introducing additional database-level proficiency categories.

Any range validation or interpretation of the integer belongs to the application layer unless explicitly enforced elsewhere.

---

## 16. JobRequirement

**Status:** Implemented in the current Prisma schema

`JobRequirement` connects a job with a required or preferred skill.

Table:

```text
job_requirements

id
jobId
skillId
minimumLevel
required
weight
createdAt
updatedAt
```

Relationship:

```text
Job
 |
 └── JobRequirement ── Skill
```

The combination of:

```text
jobId + skillId
```

is unique.

This prevents the same skill from being added multiple times to one job.

Indexes are defined for job and skill references.

---

## 17. Required and Preferred Skills

A job requirement contains:

```text
required
```

This Boolean field distinguishes required skills from skills that are not marked as required.

For example:

```text
required = true
```

means the skill is marked as required.

```text
required = false
```

means the skill is not marked as required.

Additional fields include:

- `minimumLevel` — the minimum proficiency level specified for the requirement;
- `weight` — an optional value that can contribute to matching calculations.

The default value for `required` is `false`.

The database stores these values. Their interpretation and use in matching belong to backend application logic.

---

## 18. Match

**Status:** Implemented in the current Prisma schema

The `Match` entity stores calculated compatibility information between a candidate and a job.

Table:

```text
matches

id
candidateId
jobId
overallScore
skillScore
experienceScore
locationScore
salaryScore
availabilityScore
preferenceScore
explanation
calculatedAt
createdAt
updatedAt
```

Relationship:

```text
Candidate
    |
    └── Match ── Job
```

The combination of:

```text
candidateId + jobId
```

is unique.

This ensures one stored Match record per candidate-job pair.

Indexes are defined for candidate, job, and overall score.

The existence of the `Match` model does not imply that every matching operation is exposed through a public API endpoint. API availability is documented separately in `architecture/api.md`.

---

## 19. Match Scores and Explanation

The database stores an overall score and optional component scores:

```text
overallScore
skillScore
experienceScore
locationScore
salaryScore
availabilityScore
preferenceScore
```

`overallScore` is required. The component scores are optional.

The matching calculation belongs to backend application logic.

The database stores the resulting match data rather than implementing the matching algorithm inside PostgreSQL.

The `Match` entity also contains:

```prisma
explanation Json?
```

This optional JSON field allows structured match explanation data to be stored alongside the calculated scores.

The exact explanation structure is defined by the backend implementation.

---

## 20. Application

**Status:** Implemented in the current Prisma schema

The `Application` entity represents a candidate's application for a job.

Table:

```text
applications

id
jobId
candidateId
coverLetter
status
cvPath
cvOriginalName
cvMimeType
cvSize
cvExpiresAt
cvRetentionConsent
cvConsentAt
createdAt
updatedAt
```

Relationships:

```text
Candidate
    |
    └── Application ── Job
```

The combination of:

```text
candidateId + jobId
```

is unique.

This prevents a candidate from creating duplicate applications for the same job.

Indexes are defined for:

```text
candidateId
jobId
status
```

The application model retains CV metadata fields for legacy records. Current candidate CV functionality is represented separately on the `Candidate` model.

---

## 21. Application Status

The `status` field on `Application` uses the Prisma enum type `ApplicationStatus`.

The current application statuses are:

```text
PENDING
REVIEWING
ACCEPTED
REJECTED
WITHDRAWN
```

The default status is `PENDING`.

The status represents the current state of a candidate's application.

Allowed status transitions and the authorization to perform them are responsibilities of the backend application.

---

## 22. SystemSetting

**Status:** Implemented in the current Prisma schema

The `SystemSetting` entity stores application-level settings as key-value records.

Table:

```text
system_settings

id
key
value
createdAt
updatedAt
```

Properties:

- `id` — UUID primary key;
- `key` — unique setting identifier;
- `value` — string value;
- `createdAt` — creation timestamp;
- `updatedAt` — last update timestamp.

The `key` field is unique.

Conceptually:

```text
SystemSetting
    │
    ├── key
    └── value
```

The current schema does not define a separate settings category or typed value field. Settings are stored as strings.

The application is responsible for interpreting setting values and validating their meaning.

---

## 23. ContentPage

**Status:** Implemented in the current Prisma schema

The `ContentPage` entity represents a content page that can have multiple localized translations.

Table:

```text
content_pages

id
createdAt
updatedAt
```

A content page is related to one or more `ContentTranslation` records.

Conceptually:

```text
ContentPage
     │
     ├── English Translation
     │
     └── Dutch Translation
```

The page model acts as the shared parent record for its translations.

The localized title, slug, content, and publication status are stored in `ContentTranslation`.

---

## 24. ContentTranslation

**Status:** Implemented in the current Prisma schema

The `ContentTranslation` entity stores language-specific content for a content page.

Table:

```text
content_translations

id
pageId
locale
slug
title
content
status
publishedAt
updatedById
createdAt
updatedAt
```

Properties:

- `id` — UUID primary key;
- `pageId` — related content page;
- `locale` — two-character locale code;
- `slug` — localized page slug;
- `title` — optional localized title;
- `content` — optional JSON content;
- `status` — publication status;
- `publishedAt` — optional publication timestamp;
- `updatedById` — optional reference to the user who last updated the translation;
- `createdAt` — creation timestamp;
- `updatedAt` — last update timestamp.

The `status` field uses the Prisma enum type `ContentStatus`.

The current content statuses are:

```text
DRAFT
PUBLISHED
PRIVATE
ARCHIVED
```

The default status is `DRAFT`.

Unique constraints:

```text
pageId + locale
locale + slug
```

These constraints ensure that a content page has at most one translation per locale and that a slug is unique within a locale.

Indexes are defined for:

```text
locale + status
updatedById
```

The `updatedBy` relation is optional. When the related user is deleted, the schema specifies `onDelete: SetNull`.

The content page relation specifies `onDelete: Cascade`, meaning deletion of a page also deletes its related translations.

The content field uses Prisma `Json?`, allowing structured content to be stored as JSON.

---

## 25. Entity Relationships

The main domain relationships are:

```text
User
 |
 ├── Candidate
 │     ├── CandidateSkill ── Skill
 │     ├── Match ─────────── Job
 │     └── Application ───── Job
 │
 ├── Recruiter
 │     ├── Company
 │     └── Jobs
 │
 └── ContentTranslation (updatedBy)

Company
 |
 └── Job
       ├── JobRequirement ── Skill
       ├── Match ─────────── Candidate
       └── Application ───── Candidate

ContentPage
 |
 └── ContentTranslation

SystemSetting
```

These relationships are represented through Prisma relations and database foreign keys.

The diagram is a conceptual overview. The Prisma schema defines the exact cardinalities, optional relations, and referential actions.

---

## 26. Unique Constraints

The current Prisma schema defines the following unique constraints:

```text
User.email

Candidate.userId

Recruiter.userId

Company.slug

CandidateSkill(candidateId, skillId)

JobRequirement(jobId, skillId)

Match(candidateId, jobId)

Application(candidateId, jobId)

SystemSetting.key

ContentTranslation(pageId, locale)

ContentTranslation(locale, slug)
```

These constraints protect the integrity of identity fields and domain relationships.

The actual constraint definitions and names are determined by the Prisma schema and generated migrations.

---

## 27. Index Strategy

The current Prisma schema defines indexes to support common relationship and filtering operations.

| Model | Index |
|---|---|
| Recruiter | `companyId` |
| Job | `companyId` |
| Job | `status` |
| Job | `status, publishedAt` |
| Job | `status, expiresAt` |
| Job | `createdAt` |
| CandidateSkill | `candidateId` |
| CandidateSkill | `skillId` |
| JobRequirement | `jobId` |
| JobRequirement | `skillId` |
| Match | `candidateId` |
| Match | `jobId` |
| Match | `overallScore` |
| Application | `candidateId` |
| Application | `jobId` |
| Application | `status` |
| ContentTranslation | `locale, status` |
| ContentTranslation | `updatedById` |

Unique constraints also create database-level uniqueness guarantees for the fields and field combinations described earlier.

Indexes should remain aligned with actual application query patterns.

Additional indexes should be introduced when query performance measurements and access patterns justify them.

The Prisma schema and database migrations remain authoritative for the implemented indexes.

---

## 28. Referential Integrity

Relationships use Prisma foreign-key relations.

Examples:

```text
candidates.userId
        ↓
users.id
```

```text
candidate_skills.candidateId
        ↓
candidates.id
```

```text
candidate_skills.skillId
        ↓
skills.id
```

```text
jobs.companyId
        ↓
companies.id
```

```text
jobs.createdByRecruiterId
        ↓
recruiters.id
```

```text
applications.jobId
        ↓
jobs.id
```

```text
applications.candidateId
        ↓
candidates.id
```

```text
content_translations.pageId
        ↓
content_pages.id
```

```text
content_translations.updatedById
        ↓
users.id
```

Foreign-key constraints help prevent invalid references.

The Prisma schema defines relationship behavior, including deletion and update actions. The explicitly configured content relations include:

- Deleting a `ContentPage` cascades to its translations.
- Deleting a user referenced by `ContentTranslation.updatedBy` sets `updatedById` to `NULL`.

Other referential actions should be read from the schema and migrations rather than assumed.

---

## 29. Decimal Data

The current database model uses Prisma `Decimal` fields for financial, experience, weighting, and scoring values where appropriate.

Examples include:

```text
Candidate.salaryMin
Candidate.salaryMax

CandidateSkill.yearsOfExperience
CandidateSkill.confidence

Job.salaryMin
Job.salaryMax

JobRequirement.weight

Match.overallScore
Match.skillScore
Match.experienceScore
Match.locationScore
Match.salaryScore
Match.availabilityScore
Match.preferenceScore
```

Decimal fields avoid relying on binary floating-point representations for values that require decimal precision.

The exact precision, scale, optionality, and database types are defined by the Prisma schema.

---

## 30. JSON Data

The current database model uses JSON fields for:

```text
Match.explanation
ContentTranslation.content
```

These fields store structured data:

- `Match.explanation` stores match explanation information.
- `ContentTranslation.content` stores localized content.

The structure and validation of JSON content are responsibilities of the backend application unless additional database constraints are explicitly defined.

---

## 31. Database and Matching Separation

The database stores the information required by matching:

```text
Candidate
    +
CandidateSkill
    +
Job
    +
JobRequirement
```

The resulting match information is stored in:

```text
Match
```

Conceptually:

```text
PostgreSQL
    |
    ├── Candidate + Skills
    |
    └── Job + Requirements
             |
             ▼
       Matching Logic
             |
             ▼
           Match
```

Matching calculations belong to backend application logic.

PostgreSQL stores the source data and resulting match records; it does not define the matching algorithm.

---

## 32. Data Ownership and Authorization

The database model separates information by domain.

**Candidate**

Associated data includes:

- candidate profile;
- candidate CV metadata;
- candidate skills;
- candidate matches;
- candidate applications.

**Recruiter**

Associated data includes:

- recruiter account information;
- company association;
- recruiter-created jobs.

**Company**

Associated data includes:

- company information;
- associated recruiters;
- company jobs.

**Platform**

Platform-level data includes:

- skill catalog;
- job requirements;
- matching records;
- application state;
- system settings;
- localized content.

These associations describe the domain model, not a complete authorization policy.

The backend application is responsible for enforcing authentication, role permissions, resource ownership, and access restrictions.

---

## 33. Database Transactions

Operations affecting multiple related records should use Prisma transactions when atomicity is required.

For example, creating a job together with multiple job requirements can be handled as one transaction:

```text
Create Job
    ↓
Create JobRequirement records
    ↓
Commit
```

If an operation fails, the transaction can roll back the related database changes.

Transaction boundaries should be defined according to the consistency requirements of each backend operation.

---

## 34. Migration Strategy

Database schema changes should use Prisma Migrate.

Expected workflow:

```text
Update schema.prisma
        ↓
Create Prisma migration
        ↓
Review generated SQL
        ↓
Run tests
        ↓
Commit schema + migration
        ↓
Deploy migration
```

Migration files should remain version-controlled in the backend repository.

Production database changes should be applied through the project's deployment and migration process rather than through undocumented manual schema changes.

---

## 35. Database Development

The backend uses PostgreSQL through Prisma.

The database connection is configured through backend environment configuration.

The Prisma schema defines:

- models;
- relations;
- enums;
- indexes;
- unique constraints;
- default values;
- database field types.

The backend environment example documents the database connection configuration.

Database credentials and connection strings must remain outside frontend configuration.

---

## 36. Database Security

Database credentials must remain backend-only.

Sensitive database configuration must not be committed to the repository.

The frontend communicates with the backend API rather than connecting directly to PostgreSQL.

The backend is responsible for:

- authentication;
- authorization;
- input validation;
- database access;
- protection of user and recruitment data.

Database access should follow the principle of least privilege.

Production credentials should be managed through the deployment environment or an appropriate secrets-management solution.

---

## 37. Personal Data and CV Retention

The database contains personal and professional information, including:

- email addresses;
- candidate profile information;
- salary expectations;
- availability information;
- professional skills;
- CV metadata and storage references;
- recruiter and company information;
- job application data.

CV retention-related fields are present on the `Candidate` model:

```text
cvExpiresAt
cvRetentionConsent
cvConsentAt
```

Legacy CV retention fields are also retained on `Application` to preserve existing records.

Access to personal information and CV files must be controlled by backend authorization.

Data retention, deletion, and export requirements should be implemented and documented in accordance with the platform's applicable privacy and legal requirements.

The presence of consent and expiration fields does not, by itself, establish that every retention or deletion workflow is fully implemented.

---

## 38. Current Database Scope

The current Prisma schema covers the following domain areas:

| Domain | Entity |
|---|---|
| Authentication | User |
| Candidate | Candidate |
| Recruiter | Recruiter |
| Company | Company |
| Jobs | Job |
| Skills | Skill |
| Candidate skills | CandidateSkill |
| Job requirements | JobRequirement |
| Matching | Match |
| Applications | Application |
| System configuration | SystemSetting |
| Content management | ContentPage |
| Localized content | ContentTranslation |

The database therefore represents the core candidate, recruiter, company, job, skill, matching, application, settings, and content domains.

A database entity does not automatically imply a corresponding public API endpoint or user-facing feature.

---

## 39. Current Entity Status

The following models are present in the current Prisma schema:

| Entity | Schema status |
|---|---|
| User | Implemented |
| Candidate | Implemented |
| Recruiter | Implemented |
| Company | Implemented |
| Job | Implemented |
| Skill | Implemented |
| CandidateSkill | Implemented |
| JobRequirement | Implemented |
| Match | Implemented |
| Application | Implemented |
| SystemSetting | Implemented |
| ContentPage | Implemented |
| ContentTranslation | Implemented |

These statuses refer specifically to the Prisma data model.

They do not necessarily indicate that all associated API operations, frontend workflows, or product features are complete.

---

## 40. Current Entity Relationship Diagram

The following diagram provides a conceptual overview of the domain model:

```text
                         ┌──────────────┐
                         │     users    │
                         └──────┬───────┘
                                │
                  ┌─────────────┼─────────────────┐
                  │             │                 │
                  ▼             ▼                 ▼
           ┌────────────┐ ┌────────────┐  ┌────────────────────┐
           │ candidates │ │ recruiters │  │ content_translations│
           └─────┬──────┘ └─────┬──────┘  └─────────┬──────────┘
                 │              │                   │
          ┌──────┼──────┐       ▼                   ▼
          │      │      │  ┌───────────┐      ┌──────────────┐
          ▼      ▼      ▼  │ companies │      │ content_pages│
    ┌────────┐ ┌──────┐ ┌────────────┐ └─────┬─────┘      └──────────────┘
    │candidate│ │matches│ │applications│       │
    │_skills  │ └──┬───┘ └─────┬──────┘       │
    └────┬───┘    │           │              │
         │        │           │              │
         ▼        │           │              │
    ┌────────┐    │           │              │
    │ skills │◄───┼───────────┼──────┐       │
    └────────┘    │           │      │       │
                  │           │      │       │
                  └───────────┴──────┼───────┘
                                     ▼
                               ┌──────────┐
                               │   jobs   │
                               └────┬─────┘
                                    │
                                    ▼
                            ┌────────────────┐
                            │job_requirements│
                            └────────────────┘

                         ┌────────────────┐
                         │ system_settings│
                         └────────────────┘
```

This diagram is conceptual and does not replace the Prisma schema as the authoritative relationship definition.

---

## 41. Prisma as Source of Truth

The implementation hierarchy is:

```text
Prisma schema
      ↓
Prisma migrations
      ↓
Backend implementation
      ↓
Documentation
```

The primary database source of truth is:

```text
matchit-backend/prisma/schema.prisma
```

Migration files provide the version-controlled history of database changes.

Documentation must remain aligned with the implemented schema and migrations.

When the schema changes, the corresponding database documentation should be reviewed and updated.

---

## 42. Relationship to API Architecture

The database and API describe different layers of the platform.

The database defines:

- persisted entities;
- fields and data types;
- relations and foreign keys;
- indexes and unique constraints;
- database-level defaults and enums.

The API defines:

- available HTTP endpoints;
- request and response contracts;
- authentication and authorization requirements;
- validation behavior;
- operations exposed to frontend clients.

For example, the presence of `Match`, `CandidateSkill`, or `SystemSetting` in the Prisma schema does not establish that every possible operation on those entities is available through the API.

The API contract is documented separately in:

```text
architecture/api.md
```

Both documents should be reviewed when a change affects the database and the API.

---

## 43. Current Database Definition

The MatchIT database provides the relational foundation for:

- user accounts and roles;
- candidate profiles and CV metadata;
- recruiter profiles;
- companies;
- job vacancies;
- normalized skills;
- candidate skills;
- job skill requirements;
- candidate-job matching records;
- job applications;
- system settings;
- localized content pages.

The model connects these domains through relational entities, UUID identifiers, foreign keys, unique constraints, indexes, timestamps, enums, Decimal fields, and JSON fields.

The precise implementation is defined by the Prisma schema and its migration history.

---

## 44. Document Status

**Document:** `database.md`  
**Version:** `0.4.0`  
**Status:** Current Database Architecture  
**Last updated:** 2026-12-07

The Prisma schema remains the authoritative implementation source for the database model.

Any future database change should be reflected in:

1. `prisma/schema.prisma`;
2. the corresponding Prisma migration;
3. backend code affected by the schema change;
4. `database.md`, where the documented architecture changes;
5. `api.md`, where the exposed API contract changes.