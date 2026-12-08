# JobBoard

A job-search platform built to connect job seekers and employers through job listings, professional profiles, and an application workflow.

Developed as the capstone project of an intensive Full Stack development bootcamp by a team of 8 developers. **My role: Backend Team Lead**, coordinating backend development as part of the project team.

## Features

- Separate experiences for job seekers and employers
- Job-seeker profiles with skills, expertise, experience, and resume upload
- Employer and company profiles
- Job publishing and job search with filters
- Application submission with resume and cover letter
- Email notifications to employers when applications are submitted
- Credentials-based and Google authentication
- File uploads through Cloudinary
- PayPal Sandbox checkout integration

## My Contribution — Backend Team Lead

- Coordinated backend development within the 8-person project team.
- Implemented API route handlers for users, employers, job seekers, jobs, applications, contact requests, and payments.
- Worked on data modeling and persistence using Prisma ORM and MongoDB.
- Implemented authentication flows using NextAuth, Google sign-in, and bcrypt password hashing.
- Integrated application notifications, Cloudinary uploads, and PayPal Sandbox checkout.

## Technology Stack

| Area | Technologies |
|---|---|
| Application | Next.js 14, React 18, TypeScript |
| Backend | Next.js App Router API routes, Node.js |
| Database | MongoDB, Prisma |
| Authentication | NextAuth.js, bcrypt |
| UI | Tailwind CSS, NextUI, Radix UI, PrimeReact |
| Integrations | Cloudinary, PayPal Sandbox |
| Email | Nodemailer |

## Project Structure

The application source code is located in `jobboard/`.

- `app/` — application pages, layouts, providers, and API routes
- `components/` — reusable UI and feature components
- `actions/` — server-side helper actions
- `lib/` — Cloudinary and email integrations
- `prisma/` — Prisma client and database schema
- `types/` — shared TypeScript types

For a deeper technical explanation, see **[ARCHITECTURE.md](ARCHITECTURE.md)**.

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB database
- Credentials for the external services you want to enable (Google OAuth, Cloudinary, PayPal Sandbox, and email)

### Installation

1. Clone the repository and enter the application directory:

   ```bash
   git clone https://github.com/leasalikov/JobBoard.git
   cd JobBoard/jobboard
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a local `.env` file and configure the required environment variables. See [ARCHITECTURE.md](ARCHITECTURE.md#8-configuration) for the variable list.

4. Generate the Prisma client:

   ```bash
   npx prisma generate
   ```

5. Run the development server:

   ```bash
   npm run dev
   ```

6. Open [http://localhost:3000](http://localhost:3000).

## Project Notes

- The PayPal integration is configured for the PayPal Sandbox environment.
- External services require valid credentials and provider-side configuration.
- This is a collaborative bootcamp capstone project; the contribution above describes my backend team leadership role.
