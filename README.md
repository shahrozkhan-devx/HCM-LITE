# HCM Lite --- AI-Assisted Human Capital Management

> Built for **Saylani Hackathon 2026** · **9 modules** · **25
> functionalities** · AI built in.

HCM Lite is a web-based Human Capital Management (HCM) platform for
**Admin**, **HR**, and **Employees**. It is designed around real
application data: the system starts empty, the Admin configures the
company, HR registers employees, and dashboards and AI insights reflect
actions and records created inside the application.

------------------------------------------------------------------------

## Demo Accounts

Use these accounts to preview the application by role (if these accounts
have been provisioned in the connected Supabase project):

  Role       Email                                   Password
  ---------- --------------------------------------- ------------
  Admin      `hackathonfinalhackathon@gmail.com`     `12345678`
  HR         `shahrozkhanshahrozkhan389@gmail.com`   `12345678`
  Employee   `sarmed@gmail.com`                      `12345678`

**Demo-only credentials:** These credentials are intended for a public
demonstration. Do not use these accounts or passwords for real employee
records, confidential information, or production use. Change or disable
demo credentials before using the system with real data.

### Role preview

-   **Admin:** Company configuration, organization setup, user
    administration, payroll finalization, dashboards, announcements,
    audit log, and full-scope AI.
-   **HR:** Employee registration and management, attendance,
    corrections, leave decisions, payroll drafts, HR analytics, and
    announcements.
-   **Employee:** Personal dashboard, attendance, correction requests,
    leave applications and balances, profile, payslips, and policy Q&A.

------------------------------------------------------------------------

## Modules & Features

### 1. Company Setup & Administration

-   First-run company setup and Admin onboarding
-   Company attendance rules and office location configuration
-   Departments, designations, and holidays
-   Create, reset, and deactivate HR accounts
-   Role-based access and protected routes

### 2. Employee Management

-   HR employee registration and account creation
-   Temporary credentials and first-login password change
-   Employee directory and profile management
-   CSV import/export with dry-run error reporting
-   Employee account deactivation

### 3. Attendance

-   Web check-in and check-out
-   Server-stamped attendance timestamps
-   Daily attendance board and personal calendar
-   Late detection using configured grace period
-   Half-day and missing-checkout handling
-   Absence records materialized for past working days
-   Attendance correction requests and HR approvals
-   Optional camera check-in with face detection and GPS geofence

### 4. Leave Management

-   Leave applications and cancellations
-   Leave balances and quota checks
-   Smart leave form prefill using natural-language AI
-   HR approval/rejection with comments
-   Working-day calculation that skips weekends and configured holidays
-   Overlap and balance validation

### 5. Payroll

-   Payroll draft generation and review
-   Salary structures
-   Attendance-based deductions and late penalties
-   Joiner/leaver prorating
-   Tax calculation
-   Admin-only payroll finalization and monthly locking
-   PDF payslips for employees

### 6. Dashboards & Analytics

-   Admin company dashboard
-   HR dashboard with department filters
-   Server-calculated KPIs and trends
-   Attrition-risk heuristic indicators
-   Absence-anomaly flags

### 7. AI Assistant

-   Role-scoped AI chat assistant
-   Tool-based answers derived from application data
-   Dashboard KPI summaries
-   Smart leave request parsing
-   Policy Q&A
-   Roman Urdu support
-   Guardrails for sensitive information and employee salary access

### 8. Announcements & Notifications

-   Company announcements
-   Announcement broadcasts
-   In-app notifications
-   Designed email templates and outbox

### 9. Audit & Security

-   Audit log for tracked actions
-   Before/after data snapshots for tracked changes
-   Server-side role and scope checks
-   Supabase Row Level Security (RLS)

------------------------------------------------------------------------

## Tech Stack

  -----------------------------------------------------------------------
  Layer                               Technology
  ----------------------------------- -----------------------------------
  Framework                           Next.js 14 App Router ---
                                      JavaScript

  State & fetching                    Redux Toolkit + RTK Query

  UI                                  Tailwind CSS, Radix-style
                                      components

  Charts                              Recharts

  Notifications                       Sonner + SweetAlert2

  Backend & database                  Supabase Auth + PostgreSQL + RLS

  PDF                                 pdf-lib (server-side payslips)

  AI                                  OpenAI-compatible LLM API with tool
                                      calling

  Bonus attendance                    `@vladmandic/face-api` face
                                      detection + GPS geofence

  PWA                                 Manifest + service worker
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Quick Start

### Prerequisites

-   Node.js and npm
-   A Supabase account and project
-   An API key for an OpenAI-compatible AI provider (optional for AI
    features)

### 1. Clone the repository

``` bash
git clone YOUR_REPOSITORY_URL
cd YOUR_REPOSITORY_FOLDER
```

### 2. Create a Supabase project

Create a free project at [Supabase](https://supabase.com).

Open the project's **SQL Editor** and run the migration files in order:

1.  `supabase/migrations/0001_init.sql` --- tables, RLS policies, helper
    functions, and initial schema
2.  `supabase/migrations/0002_bonus.sql` --- late-penalty payslip
    columns
3.  `supabase/migrations/0003_email.sql` --- designed-email outbox

> Run the migration files that actually exist in your repository.
> Confirm the schema and policies in your own project before using real
> data.

### 3. Install dependencies

``` bash
npm install
```

### 4. Configure environment variables

Copy the example file:

``` bash
cp .env.example .env.local
```

Populate `.env.local` with the values from your Supabase project and AI
provider:

``` env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY=YOUR_SUPABASE_SERVICE_ROLE_KEY

AI_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/
AI_API_KEY=YOUR_AI_PROVIDER_KEY
AI_MODEL=YOUR_SUPPORTED_MODEL
AI_TIMEOUT_MS=30000

# Optional email delivery
RESEND_API_KEY=
EMAIL_FROM=
```

**Environment variable notes:** - `NEXT_PUBLIC_SUPABASE_URL` ---
Supabase project URL. - `NEXT_PUBLIC_SUPABASE_ANON_KEY` --- public
client key. - `SUPABASE_SERVICE_ROLE_KEY` --- server-side secret; never
expose in browser code or commit it. - `AI_BASE_URL`, `AI_API_KEY`,
`AI_MODEL` --- provider configuration for AI features. - `AI_TIMEOUT_MS`
--- optional timeout in milliseconds. - `RESEND_API_KEY` and
`EMAIL_FROM` --- optional real email delivery configuration.

Obtain a Gemini API key from [Google AI
Studio](https://aistudio.google.com/apikey). Provider availability,
supported models, pricing, and rate limits may vary by region and
account.

### 5. Start the development server

``` bash
npm run dev
```

Open <http://localhost:3000>.

### 6. First-run onboarding

On a fresh installation: 1. Open the landing page and select **Get
started**. 2. Sign up to create the company and initial Admin account,
if the first-run setup is enabled. 3. Sign in as Admin. 4. Create
departments and an HR account. 5. HR registers employees. 6. Employees
sign in with temporary credentials and change their password.

------------------------------------------------------------------------

## Demo Walkthrough

A suggested 5-minute demo:

1.  Start with a fresh installation and complete Admin company setup.
2.  Configure office hours, grace period, and office coordinates if
    testing camera attendance.
3.  Create a department and HR login.
4.  HR registers two or three employees.
5.  Sign in as an employee, change the temporary password, and check in.
6.  Submit a leave request using the AI smart-leave feature; confirm the
    prefilled details before submission.
7.  HR reviews and approves/rejects the leave with a comment.
8.  HR reviews dashboard summaries and asks the AI assistant a
    data-based question.
9.  HR prepares a payroll draft; Admin finalizes the payroll run.
10. Employee downloads a payslip PDF.
11. Review the audit log to inspect tracked actions.

------------------------------------------------------------------------

## Roles & Permissions

### Admin

-   Company setup and rules
-   Departments, designations, and holidays
-   Create, reset, and deactivate HR accounts
-   Organization-wide visibility and dashboard
-   Payroll finalization and month locking
-   Audit log and announcements
-   Full-scope AI access subject to server permissions

### HR

-   Register and manage employees
-   CSV import/export and dry-run error report
-   Salary structure management
-   Daily attendance board
-   Approve attendance corrections
-   Approve/reject leave with comments
-   Build and review payroll drafts
-   HR dashboard and AI summaries
-   Announcements

### Employee

-   Web check-in/out and optional camera check-in
-   Personal attendance calendar
-   Attendance correction requests
-   Leave applications, cancellations, and balances
-   Personal profile (phone/address fields)
-   Personal dashboard
-   Own payslips and PDF downloads
-   AI assistant for own data and policy Q&A

Access is intended to be enforced server-side---not only by hiding UI
controls. Middleware protects role-specific routes, API handlers
re-check the authenticated user and role, and database policies restrict
access.

------------------------------------------------------------------------

## Business Rules

### Attendance

-   Attendance timestamps are stamped server-side.
-   One record per employee per day; duplicate check-in is rejected.
-   Late status is calculated using office start time plus configured
    grace period (default example: 09:00 start with 15-minute grace).
-   Half-day status applies below the configured hours threshold
    (example: under 5 hours).
-   Past open check-ins can be marked as missing checkout.
-   Absent records are materialized for past working days without
    attendance or approved leave.
-   Camera attendance requires exactly one detected face, acceptable GPS
    accuracy (example: ≤100 m), and distance within the configured
    office geofence, validated server-side.

### Leave

-   Working-day counts exclude weekends and configured holidays.
-   Example quotas: annual 14 days, sick 8 days, casual 10 days, unpaid
    leave without a fixed quota.
-   Overlapping requests and insufficient balances are rejected.
-   HR decides requests and can include a comment.

### Payroll

-   Example gross formula: 1.5 × basic salary, with HRA (40%) and
    medical (10%) components as described in the implementation.
-   Per-day rate is calculated from gross and working days.
-   Deduction days include absences, unpaid leave, half-day weighting,
    and late penalties.
-   Late penalty example: every three late occurrences deduct 0.5 day.
-   Joiners and leavers can be prorated.
-   Tax slabs are calculated according to the implementation's
    configured formula.
-   Finalized payroll runs are locked to prevent modification.

> Payroll and tax formulas are implementation-specific examples, not tax
> or legal advice. Verify them against applicable regulations and
> company policies before production use.

### Dashboards

-   KPI values and trends are calculated server-side.
-   Dashboard data can be filtered by department where supported.
-   Data reflects records in the application rather than prefilled
    demonstration metrics.

------------------------------------------------------------------------

## AI Assistant

The AI assistant is accessible through a chat drawer and uses backend
tools to retrieve permitted information.

### Available tools (as described by the project)

-   `get_headcount`
-   `get_attendance_summary`
-   `get_late_comers`
-   `get_leave_summary`
-   `get_my_leave_balance`
-   `get_payroll_summary`
-   `search_employees`

### AI capabilities

-   Data-grounded answers using tool results
-   Dashboard summaries from current KPI data
-   Natural-language leave request parsing and form prefill
-   Policy Q&A based on configured policy rules
-   Roman Urdu understanding

### AI safeguards

-   AI API keys stay server-side.
-   The model does not directly access the database; backend tools
    handle data retrieval and permissions.
-   Tool calls use the caller's permission scope.
-   AI output is labelled as generated.
-   Sensitive questions outside the user's permissions are refused.
-   AI usage is rate-limited and logged where configured.

AI responses can be wrong. Users should verify important decisions
against the system's records and policies.

------------------------------------------------------------------------

## Designed Emails

The application includes branded HTML email templates and an Admin
outbox/preview workflow, as described in the implementation.

Template types include: - Welcome/login-created email with temporary
credentials - Password-reset email - Leave decision email with dates and
HR comment - Payslip-ready email - Announcement broadcast

With `RESEND_API_KEY` and `EMAIL_FROM` configured, the application can
deliver email through [Resend](https://resend.com). Without delivery
credentials, emails may be queued in the outbox depending on
implementation.

------------------------------------------------------------------------

## UI & Experience

-   Inter typography
-   Indigo-to-fuchsia brand gradients
-   Glass-style navigation and auth cards
-   Animated hero banners and stat cards
-   Charts for dashboard trends
-   Staggered animations and hover effects
-   Typing indicator for AI chat
-   Notification badges
-   Dark mode
-   Responsive design
-   SweetAlert2 confirmations for important actions
-   Sonner error notifications

------------------------------------------------------------------------

## Bonus Features

-   **Camera check-in:** face detection and GPS geofence checks
-   **Late penalty:** example payroll rule of 0.5 day per three late
    occurrences
-   **Attrition risk indicators:** heuristic score based on attendance
    patterns, activity gaps, and tenure
-   **Absence anomaly flags:** configurable patterns such as repeated
    absences or late occurrences
-   **Dark mode:** system-aware theme
-   **PWA:** installable web app; network-only service worker strategy
    as described
-   **Roman Urdu AI:** supports Roman Urdu prompts
-   **Responsive layout:** mobile browser support
-   **Sample payslip:** `public/sample-payslip.pdf` (if included in the
    repository)

The bonus features are subject to the actual configuration,
browser/device support, and repository implementation.

------------------------------------------------------------------------

## Deployment on Vercel

1.  Push the repository to GitHub.
2.  Import the repository in [Vercel](https://vercel.com).
3.  Open **Project Settings → Environment Variables**.
4.  Add the environment variables listed above, including server-side
    secrets.
5.  Deploy the project.
6.  If environment variables are changed, redeploy so build-time public
    variables are updated.
7.  Confirm the Supabase migrations are applied to the intended project.
8.  Test login and each role's permissions on the deployed site.

### Deployment troubleshooting

-   **Deployment not configured:** verify required environment variables
    and redeploy.
-   **Authentication issues:** check Supabase URL, public key, auth
    settings, and callback URLs.
-   **Database errors:** confirm all migrations ran successfully and RLS
    policies are present.
-   **AI errors/timeouts:** verify the API key, base URL, model name,
    provider limits, and timeout configuration.
-   **Camera check-in:** test camera permissions, HTTPS, GPS accuracy,
    and configured office coordinates.

------------------------------------------------------------------------

## Security Notes

-   Passwords and authentication are handled by Supabase Auth.
-   Keep service-role keys and AI provider keys server-only.
-   Never commit `.env.local` or real credentials to GitHub.
-   Ensure server routes validate JWTs, roles, and data scope.
-   Review RLS policies on every table.
-   Restrict demo accounts to synthetic data and disable/change them
    before production.
-   Audit sensitive actions.
-   Test security and authorization before deployment with real data.

------------------------------------------------------------------------

## Project Structure

``` text
src/
  app/
    api/              # API route handlers
    (app)/            # Authenticated app shell
      admin/
      hr/
      employee/
    setup/
    login/
    change-password/
  components/          # UI kit and feature components
  lib/                # Business rules, services, AI, PDF, audit
  store/              # Redux Toolkit / RTK Query
middleware.js          # Session and role-based route guard

supabase/
  migrations/
    0001_init.sql
    0002_bonus.sql
    0003_email.sql
```

*The structure above is a high-level overview and may differ from the
exact repository tree.*

------------------------------------------------------------------------

## Project Status

According to the project brief: - **Implemented:** the 25 planned
checklist functionalities and listed bonus features. - **Optional/not
included:** native mobile application; face-descriptor matching and
liveness detection. - **Deployment:** deployment requires configuring
Supabase migrations and environment variables in the hosting platform.

------------------------------------------------------------------------

## Acknowledgements

Created for **Saylani Hackathon 2026**.

------------------------------------------------------------------------

## License

Add a license file to the repository if you intend to distribute or
reuse the project. Until a license is provided, all rights are reserved
by default.
