# MatchPoint — Smart Recruitment Matching Platform

MatchPoint is a complete ASP.NET Core Web API application that connects **Job Seekers**, **Employers**, and **Administrators** with deterministic, rule-based job matching.

Product name: **MatchPoint**  
Project name: `Smart_team_project` (preserved Visual Studio solution/project)  
Target framework: **.NET 8.0**

---

## Features

- Registration and JWT login with role-based authorization
- Job Seeker profile, skills, and CV upload
- Employer company profile and vacancy management
- Rule-based match scoring (skills, experience, education, location)
- Matched / missing skill display
- Job search, filtering, and pagination
- Job applications with duplicate prevention (unique index + 409 Conflict)
- Applicant ranking by match score
- Application status workflow with in-app notifications
- Employer contact requests (accept / decline)
- Administrator dashboard, user enable/disable, and basic settings
- Employer company verification with secure document upload
- Conditional vacancy publication (verified publish directly; unverified needs admin approval)
- Administrator vacancy-approval workflow
- Interview scheduling with manually entered Google Meet links
- Job Seeker suspicious-job reporting and administrator moderation
- Employer suspend / disable with vacancy suspension (history preserved)
- Job Trust Card on job details
- Moderation audit history
- `IMemoryCache` with invalidation for vacancies, matches, and dashboards
- Clean HTML / CSS / Vanilla JavaScript frontend served from `wwwroot`

---

## Technology Stack

| Layer | Technology |
|-------|------------|
| Backend | ASP.NET Core Web API (.NET 8) |
| ORM | Entity Framework Core 8 |
| Database | Microsoft SQL Server / SQL Server Express |
| Auth | JWT Bearer + `PasswordHasher<User>` |
| Cache | `IMemoryCache` |
| Frontend | HTML, CSS, Vanilla JavaScript (Fetch API) |
| Docs | Swagger / OpenAPI (Development) |

---

## Folder Structure

```
Smart_team_project/
├── Controllers/
├── Data/                 # AppDbContext, configurations, migrations, DbInitializer
├── Models/Entities/
├── Models/Enums/
├── DTOs/
├── Interfaces/Services/
├── Interfaces/Repositories/
├── Services/
├── Repositories/
├── Caching/
├── Options/
├── Middleware/
├── Helpers/
├── Storage/CVs/                              # Physical CV files (outside wwwroot)
├── Storage/EmployerVerificationDocuments/    # Verification docs (outside wwwroot)
├── wwwroot/              # Frontend
├── Program.cs
├── appsettings.json
└── Smart_team_project.csproj
```

Internal flow:

```
HTML / CSS / JavaScript
        ↓
ASP.NET Core Controller
        ↓
Service Interface → Service Implementation
        ↓
Repository Interface → Repository Implementation
        ↓
EF Core DbContext → SQL Server
```

---

## Prerequisites

1. **Visual Studio Community 2022** (or later) with the ASP.NET and web development workload
2. **.NET 8 SDK**
3. **SQL Server Express** (or SQL Server / LocalDB)
4. **SQL Server Management Studio (SSMS)** — optional, for inspecting data
5. Trusted HTTPS development certificate (`dotnet dev-certs https --trust`)

No Node.js is required to run the frontend.

---

## Visual Studio Setup

1. Open `Smart_team_project.sln` (or the `.csproj` / `.slnx`) in Visual Studio Community.
2. Confirm the project targets **.NET 8.0**.
3. Restore NuGet packages (Visual Studio does this automatically).
4. Set the launch profile to **https**.
5. Press **F5** (or Ctrl+F5) to run.

On first Development startup the app will:

- Apply pending EF Core migrations
- Seed demo accounts, skills, and vacancies (only when the database has no users)

---

## SQL Server Connection Setup

Default connection string in `appsettings.json` / `appsettings.Development.json`:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=.\\SQLEXPRESS;Database=SmartRecruitmentDb;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true"
}
```

### Development default (LocalDB)

`appsettings.Development.json` is preconfigured for LocalDB so the project runs without SQL Express:

```json
"DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=SmartRecruitmentDb;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true"
```

When SQL Server Express is installed, switch Development to the `.\SQLEXPRESS` connection string from `appsettings.json`.

### If your SQL Express instance name differs

Update `Server=.\\SQLEXPRESS` to your instance name (for example `Server=localhost\\SQLEXPRESS` or `Server=.`).

Do **not** create tables manually in SSMS. Use EF Core migrations.

---

## EF Core Migration Commands

From the project folder in a Developer PowerShell / Terminal:

```powershell
dotnet tool install --global dotnet-ef --version 8.0.11
dotnet ef database update
```

Existing migrations under `Data/Migrations/`:

1. `InitialCreate`
2. `AddEmployerVerificationInterviewsAndJobReporting`

To add further schema changes after code updates:

```powershell
dotnet ef migrations add YourMigrationName
dotnet ef database update
```

Or simply run the app in Development — migrations are applied automatically.

---

## How to Run

### Visual Studio

1. Open the solution
2. Select the **https** profile
3. Press **F5**

### Command line

```powershell
cd <your-project-folder>
dotnet restore
dotnet build
dotnet run --launch-profile https
```

---

## URLs

| Resource | URL |
|----------|-----|
| Frontend (home) | `https://localhost:7030/` |
| Login | `https://localhost:7030/login.html` |
| Swagger | `https://localhost:7030/swagger` |
| HTTP fallback | `http://localhost:5204/` |

Ports come from `Properties/launchSettings.json` (preserved from the original project).

---

## Demo Accounts

| Role | Email | Password |
|------|-------|----------|
| Job Seeker | `maya@demo.com` | `Password123!` |
| Employer | `hr@demo.com` | `Password123!` |
| Administrator | `admin@demo.com` | `Password123!` |

Company (employer): **NovaTech Solutions** (seeded as **Verified** / **Active**)

---

## Employer Verification Workflow

1. Employer registers (starts **Unverified** / **Active**).
2. Completes company profile and verification company information.
3. Uploads required documents:
   - Business Registration Certificate
   - Proof of Business Address
   - Authorized Representative Document
4. Optional: Tax Document, Company Letterhead, Additional Supporting Document
5. Submits verification for administrator review.
6. Administrator can accept/reject documents, request more information, verify, or reject.
7. Verified employers can publish vacancies directly as **Open**.

**Document storage:** `Storage/EmployerVerificationDocuments/` (outside `wwwroot`, not static).  
Allowed formats: `.pdf`, `.jpg`, `.jpeg`, `.png` (5 MB).  
Only the owning Employer and Administrators can download verification documents.

---

## Conditional Vacancy Publication

- New vacancies are created as **Draft**.
- Employer calls `POST /api/jobs/{id}/submit`.
- If employer is **Verified** → vacancy becomes **Open**.
- Otherwise → vacancy becomes **PendingApproval** for administrator review.
- Job Seekers see only **Open** vacancies.
- Rejected vacancies can be edited and resubmitted.
- Suspended employers cannot create, edit, submit, or publish vacancies.

---

## Interview Scheduling

- Employer may schedule an interview only when:
  - Application is **UnderReview** or **Shortlisted**
  - Related contact request is **Accepted**
  - Employer account is **Active**
- Google Meet links are **entered manually** by the Employer.
- The system does **not** use Google Calendar API or auto-generate Meet links.
- Meeting URL must be HTTPS and host `meet.google.com`.
- Job Seekers can Accept, Decline, or Request Reschedule.
- Employers can reschedule, cancel, or complete interviews.
- Changes create in-app notifications (no email/SMS).

---

## Job Reporting and Moderation

- Job Seekers can report Open vacancies with a reason and description.
- Duplicate active reports for the same vacancy by the same seeker are blocked.
- Report priority (**Normal** / **High**) is advisory only and never auto-disables an employer.
- Administrator investigates and may:
  - Dismiss
  - Warn employer
  - Close vacancy
  - Suspend employer
  - Disable employer
- Every disciplinary action requires a decision note and writes a moderation audit record.
- Reporter identity is never exposed to employers.

### Account statuses

| Status | Behaviour |
|--------|-----------|
| Active | Normal employer operations (subject to verification rules) |
| Suspended | Can log in and view reason; cannot publish/schedule/contact new applicants; Open vacancies become Suspended |
| Disabled | Cannot log in (`User.IsActive = false`); Open and PendingApproval vacancies become Suspended |

Applications, reports, interviews, and audit history are preserved.

---

## Job Trust Card

Returned on job details as `trust`:

- `employerVerified`
- `officialCompanyEmailAvailable`
- `vacancyAdministratorApproved`
- `employerAccountActive`
- `noConfirmedPolicyViolation`
- `trustLabel` (`Verified`, `Standard Review`, `Under Review`, `Restricted`)

Disclaimer shown in UI:  
“Verification improves trust but does not guarantee every job opportunity.”  
Raw report counts are never shown publicly.

---

## Main API Endpoints

### Auth
- `POST /api/auth/register/job-seeker`
- `POST /api/auth/register/employer`
- `POST /api/auth/login`
- `GET /api/auth/me`

### Job Seeker
- `GET/PUT /api/job-seekers/profile`
- `POST /api/job-seekers/cv`
- `GET /api/job-seekers/applications`
- `GET /api/job-seekers/contact-requests`
- `PUT /api/job-seekers/contact-requests/{id}`
- `GET /api/job-seekers/dashboard`
- `GET /api/job-seekers/interviews`
- `PATCH /api/job-seekers/interviews/{id}/response`
- `GET /api/job-seekers/job-reports`

### Jobs / Vacancies
- `GET /api/jobs` — open vacancy search
- `GET /api/jobs/{id}` — details + match result + trust card
- `POST /api/jobs/{jobId}/applications` — apply
- `POST /api/jobs/{vacancyId}/reports` — report suspicious job
- `GET /api/jobs/mine` — employer vacancies
- `POST /api/jobs` — create draft vacancy
- `POST /api/jobs/{id}/submit` — publish or send for approval
- `PUT /api/jobs/{id}` — update draft/rejected
- `PATCH /api/jobs/{id}/close`
- `GET /api/jobs/{id}/applicants` — ranked applicants

### Employer verification
- `GET /api/employers/verification`
- `PUT /api/employers/verification/company-information`
- `POST /api/employers/verification/documents`
- `GET/DELETE /api/employers/verification/documents/{id}`
- `POST /api/employers/verification/submit`
- `PATCH /api/employers/verification/withdraw`
- `POST /api/employers/verification/resubmit`

### Interviews
- `POST /api/employer/applications/{applicationId}/interviews`
- `GET /api/employer/interviews`
- `PUT /api/employer/interviews/{id}`
- `PATCH /api/employer/interviews/{id}/cancel`
- `PATCH /api/employer/interviews/{id}/complete`

### Employer applications
- `GET /api/applications`
- `GET /api/applications/{id}`
- `PUT /api/applications/{id}/status`
- `GET /api/applications/{id}/cv`
- `POST /api/contact-requests/applications/{applicationId}`

### Notifications
- `GET /api/notifications`
- `PUT /api/notifications/{id}/read`
- `PUT /api/notifications/read-all`

### Admin
- `GET /api/admin/dashboard`
- `GET /api/admin/users`
- `PUT /api/admin/users/{id}/status`
- `GET/PUT /api/admin/settings`
- `GET /api/admin/employer-verifications`
- `POST /api/admin/employer-verifications/{id}/verify|reject|request-information`
- `GET /api/admin/vacancy-approvals`
- `POST /api/admin/vacancy-approvals/{id}/approve|reject`
- `GET /api/admin/job-reports`
- `POST /api/admin/job-reports/{id}/start-review|dismiss|resolve`
- `GET /api/admin/moderation-audit`

---

## Matching Formula

Weights (configured in `appsettings`, must total 100):

| Component | Weight |
|-----------|--------|
| Skills | 60 |
| Experience | 20 |
| Education | 10 |
| Location | 10 |

**Skills score** = matched required skills ÷ total required skills × 100  

**Experience score** = if required is 0 → 100; else `min(candidate / required, 1) × 100`  

**Education score** = 100 when texts contain each other (normalized); else 0 (or 100 if requirement empty)  

**Location score** = 100 for exact normalized match (or empty vacancy location); else 0  

**Total** = round(sum of weighted components) clamped to 0–100  

Matching uses structured profile data only. Uploaded CVs are supporting documents and are **not** parsed.

---

## Security Notes

- Passwords are hashed with `PasswordHasher<User>` (Identity hasher without full Identity UI)
- JWT contains user id, email, full name, and role
- Backend enforces `[Authorize(Roles = ...)]` on every protected endpoint
- Frontend guards are convenience only — never trust them alone
- Development JWT key is not a production secret — replace before deployment
- Password hashes and JWT tokens are never cached
- CVs are not served as static files

---

## CV Storage Notes

- Physical files live in `Storage/CVs/` (outside `wwwroot`)
- SQL Server stores metadata only (`CvDocuments` table)
- Allowed types: `.pdf`, `.doc`, `.docx`
- Max size: **5 MB**
- Employers can download a candidate CV only when that candidate applied to an employer-owned vacancy
- Relative storage paths are never exposed as absolute server paths in API responses

---

## Troubleshooting

### SQL Server connection failure
- Confirm SQL Server Express is installed and running (Services → `SQL Server (SQLEXPRESS)`)
- Verify the connection string instance name
- Enable TCP/IP if connecting remotely
- Try `TrustServerCertificate=True`

### SQLEXPRESS not found
- Use LocalDB connection string (see above)
- Or install SQL Server Express from Microsoft

### Migration failure
```powershell
dotnet ef database drop --force
dotnet ef database update
```
Or delete the database in SSMS and restart the app.

### Port already in use
Change ports in `Properties/launchSettings.json`, or stop the process using ports `7030` / `5204`:
```powershell
netstat -ano | findstr :7030
taskkill /PID <pid> /F
```

### HTTPS certificate issue
```powershell
dotnet dev-certs https --clean
dotnet dev-certs https --trust
```

### Invalid JWT
- Log in again to obtain a fresh token
- Confirm `Jwt:Key`, `Issuer`, and `Audience` match between config and token generation
- Check system clock / token expiry

### CORS issue
The frontend is served from the same ASP.NET Core host (`wwwroot`), so CORS is not required for normal browser use. If you host the UI separately, add an explicit CORS policy.

### CV / verification folder permission
Ensure the app process can write to `Storage/CVs/` and `Storage/EmployerVerificationDocuments/`. Create the folders if missing (`.gitkeep` files are included).

### Database already exists
Full seeding runs only when there are **no users**. Demo employer verification is repaired on startup when `hr@demo.com` exists. To fully reseed, drop the database and restart in Development.

---

## License / Course Use

Built as a complete teaching-friendly recruitment matching platform for Visual Studio Community and .NET 8.
