# JobBoard — Architecture

This document describes the structure and implementation visible in the current repository. It is intended as a technical companion to the project overview in [README.md](README.md).

## 1. System Overview

JobBoard is implemented as a Next.js application. The same application contains the user-facing pages, reusable UI components, server-side API route handlers, and integrations with persistence and external services.

The application supports two main user roles:

- **Job seekers** — create a profile, maintain skills and experience information, upload a resume, search for jobs, and submit applications.
- **Employers** — create a company profile, publish job listings, review applications, and receive application notifications.

## 2. High-Level Architecture

```mermaid
flowchart TB
    Browser[Browser / React UI]
    Pages[Next.js App Pages]
    Components[Reusable Components]
    API[Next.js API Routes]
    Actions[Server Actions / Helpers]
    Prisma[Prisma Client]
    Mongo[(MongoDB)]
    Auth[NextAuth]
    Cloudinary[Cloudinary]
    PayPal[PayPal Sandbox]
    Email[Email Service]

    Browser --> Pages
    Pages --> Components
    Pages --> API
    Pages --> Auth
    API --> Prisma
    API --> Actions
    Actions --> PayPal
    API --> Cloudinary
    API --> Email
    Prisma --> Mongo
    Auth --> Prisma
```

The diagram represents the main code-level responsibilities and integrations; it is not a deployment topology.

## 3. Repository Structure

The application source code is under `jobboard/`.

| Path | Responsibility |
|---|---|
| `jobboard/app/(page)/` | Route pages for login, registration, job search, posting jobs, profiles, and related screens |
| `jobboard/app/api/` | HTTP API route handlers |
| `jobboard/app/providers/` | Application-level React providers |
| `jobboard/components/` | Reusable UI and feature components, including forms, job cards, navigation, and deal-related components |
| `jobboard/actions/` | Server-side helper actions, including PayPal token generation |
| `jobboard/functions/` | Shared form input utilities |
| `jobboard/lib/` | External-service helpers for Cloudinary and email |
| `jobboard/prisma/` | Prisma client initialization and MongoDB data model |
| `jobboard/types/` | Shared TypeScript types |

## 4. Main Domain Model

The Prisma schema defines the following MongoDB models and relationships:

- **Users** — shared identity and account information, including email, phone, account type, and authentication-related fields.
- **JobSearchers** — job-seeker-specific information such as skills, expertise, resume references, and experience. Each job-seeker profile is related to a user.
- **Employers** — employer-specific information related to a user and a company.
- **Companies** — company profile information, including name, contact details, description, logo, size, expertise, and external links.
- **Jobs** — job listings associated with an employer.
- **Candidacies** — applications connecting a job seeker to a job, with optional cover-letter and resume references.
- **Recommendations** — contact details associated with a job-seeker profile.
- **Links** — external links associated with a company.
- **Contacts** — messages submitted through the contact form.

### Main relationships

```mermaid
erDiagram
    Users ||--o| JobSearchers : has
    Users ||--o| Employers : has
    Companies ||--o{ Employers : employs
    Employers ||--o{ Jobs : publishes
    Users ||--o{ Candidacies : submits
    Jobs ||--o{ Candidacies : receives
    JobSearchers ||--o{ Recommendations : stores
    Companies ||--o{ Links : contains
```

## 5. API Responsibilities

The API is implemented with Next.js App Router route handlers under `jobboard/app/api/`.

| Route area | Responsibility |
|---|---|
| `/api/auth/[...nextauth]` | Authentication configuration and NextAuth handlers |
| `/api/register` | User registration and password hashing |
| `/api/users` | User-related operations |
| `/api/employers` | Employer and company profile operations |
| `/api/jobsearcher` | Job-seeker profile operations |
| `/api/jobs` | Creating and searching job listings |
| `/api/candidacies` | Submitting and retrieving applications |
| `/api/cloudinary` | Uploading files to Cloudinary |
| `/api/contact` | Processing contact requests |
| `/api/payment/createOrder` | Creating a PayPal Sandbox order |
| `/api/payment/capturePayment` | Capturing a PayPal Sandbox order |

## 6. Key Application Flows

### Job discovery and application

1. A job seeker opens the job-search page.
2. The client requests job listings from `/api/jobs`.
3. Search criteria can be sent as query parameters, including keyword, location, category, experience level, job type, and salary.
4. The job seeker submits an application through the candidacies API.
5. The application is stored in MongoDB through Prisma.
6. The employer is notified by email.

### Employer job publishing

1. An employer signs in and completes an employer/company profile.
2. The employer submits a job listing through `/api/jobs`.
3. The API resolves the employer account and creates the job record.
4. The employer can view the jobs associated with their account.

### Authentication

The project configures NextAuth with:

- Credentials authentication, with passwords checked using bcrypt.
- Google OAuth sign-in.
- JWT-based sessions.

The configured account type distinguishes employer and job-seeker experiences.

## 7. External Integrations

| Service | Purpose | Implementation location |
|---|---|---|
| MongoDB | Application persistence | Prisma schema and client |
| Cloudinary | Uploading profile images, company logos, and resumes | `lib/cloudinary.ts`, `app/api/cloudinary/` |
| PayPal Sandbox | Creating and capturing checkout orders | `actions/createTokenPaypal.ts`, `app/api/payment/` |
| Email via Nodemailer | Contact messages, password recovery, and application notifications | `lib/sendEmail.ts` |
| Google OAuth | Third-party sign-in | NextAuth configuration |

## 8. Configuration

The application reads configuration from environment variables. Create a local `.env` file inside `jobboard/` and provide the values required by the services you configure.

Typical variables include:

```env
DATABASE_URL=
NEXTAUTH_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
PAYPAL_CLIENT_ID=
PAYPAL_SECRET=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
EMAIL_MANAGER=
EMAIL_PASS=
EMAIL_APP=
```

Never commit real credentials, tokens, or environment files. Use a separate example file with empty placeholders when documenting required configuration.

## 9. Technology Stack

- **Application:** Next.js 14, React 18, TypeScript
- **Server:** Next.js App Router route handlers, Node.js
- **Persistence:** MongoDB, Prisma
- **Authentication:** NextAuth.js, bcrypt
- **UI:** Tailwind CSS, NextUI, Radix UI, PrimeReact
- **Integrations:** Cloudinary, PayPal Sandbox
- **Email:** Nodemailer

## 10. Implementation Notes

This document reflects the current source structure and implementation. It does not imply that every flow has production-level hardening or that all external integrations are configured in every environment.

Before deploying or presenting a live instance, review authentication and authorization checks on every write/read endpoint, validate request payloads, handle provider errors, and verify that secrets are stored outside the repository. Also review client-side API URLs and replace any development-only localhost references with environment-aware relative URLs.
