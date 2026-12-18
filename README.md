# InvoiceFlow — Backend API

**InvoiceFlow** is a multi-tenant invoicing, payment proof verification, PDF generation, Excel reporting, and automated email reminder backend built with **ASP.NET Core (.NET 10)**, **Entity Framework Core (SQL Server)**, **Hangfire**, **MailKit/MimeKit**, **QuestPDF**, and **ClosedXML**.

It allows accountants and business owners to manage clients, issue invoices with embedded PDFs and secure payment links, collect and review customer payment receipts, export monthly Excel reports, and automate payment reminders and monthly recurring invoices.

---

## Table of Contents

1. [Tech Stack & NuGet Packages](#1-tech-stack--nuget-packages)
2. [Project Structure](#2-project-structure)
3. [Why Hangfire & How Background Jobs Work](#3-why-hangfire--how-background-jobs-work)
4. [Automated Email Generation & Dispatch](#4-automated-email-generation--dispatch)
5. [Core Business Logic & Restrictions](#5-core-business-logic--restrictions)
6. [Database Schema & Entities](#6-database-schema--entities)
7. [API Endpoints Reference](#7-api-endpoints-reference)
8. [Instructions to Run the Backend](#8-instructions-to-run-the-backend)

---

## 1. Tech Stack & NuGet Packages

| Component | Package / Technology | Purpose |
| :--- | :--- | :--- |
| **Framework** | .NET 10 (`net10.0`) | ASP.NET Core Web API |
| **ORM & Database** | `Microsoft.EntityFrameworkCore.SqlServer` (9.x) | SQL Server data access & migrations |
| **Background Jobs** | `Hangfire.AspNetCore`, `Hangfire.SqlServer` (1.8.15) | Persistent scheduled jobs & dashboard |
| **Email (SMTP)** | `MailKit` (4.9.0) / MimeKit | HTML email & PDF attachment dispatch |
| **PDF Generation** | `QuestPDF` (2024.10.0, Community License) | Programmatic A4 invoice PDF generation |
| **Excel Export** | `ClosedXML` (0.102.3) | Monthly accounting `.xlsx` reports |
| **Excel Import** | `ExcelDataReader` & `ExcelDataReader.DataSet` (3.7.0) | Bulk client import from `.xlsx` / `.xls` |
| **Authentication** | `Microsoft.AspNetCore.Authentication.JwtBearer` (9.x) | JWT Bearer authentication (HMAC-SHA256) |
| **Password Hashing** | `BCrypt.Net-Next` (4.2.0) | Salted BCrypt password hashing |

---

## 2. Project Structure

```text
InvoiceFlow/
├── Controllers/
│   ├── AuthorizedControllerBase.cs  # Extracts current user ID from JWT claims
│   ├── UserController.cs            # Registration, login, profile (/api/users)
│   ├── ClientController.cs          # Client CRUD & CSV/Excel import (/api/clients)
│   ├── InvoiceController.cs         # Invoice CRUD, PDF, Excel report (/api/invoices)
│   ├── PaymentProofController.cs    # Proof listing, file download & review (/api/payment-proofs)
│   └── PublicInvoiceController.cs   # Token-authenticated client portal (/api/public/invoices)
├── Services/
│   ├── Interfaces/                  # IUserService, IJwtService, IClientService, IInvoiceService, IEmailService, IPaymentProofService
│   ├── UserService.cs               # User creation, BCrypt verification, profile updates
│   ├── JwtService.cs                # HMAC-SHA256 JWT token generation
│   ├── ClientService.cs             # Client CRUD, duplicate checks, CSV/Excel parsing
│   ├── InvoiceService.cs            # Invoice creation, SHA-256 token hashing, QuestPDF, ClosedXML report
│   ├── EmailService.cs              # MailKit SMTP dispatch, HTML templates, EmailLogs audit
│   ├── PaymentProofService.cs       # File validation, disk storage, proof review transitions
│   └── ReminderJob.cs               # Hangfire recurring job for reminders & recurring invoices
├── Models/
│   ├── Entities/                    # User, Client, Invoice, PaymentProof, EmailLog
│   ├── DTOs/                        # UserDtos, ClientDtos, InvoiceDtos, PaymentProofDtos
│   └── Enums/                       # Bank, InvoiceStatus, ReviewStatus, PaymentFileType, EmailStatus, EmailTypes
├── Data/
│   ├── ApplicationDbContext.cs      # EF Core DbContext
│   └── Configurations/              # Fluent API configurations & initial seed user
├── Migrations/                      # EF Core migration history
├── uploads/proofs/                  # Local disk storage for uploaded payment receipts
├── appsettings.json                 # DB connection, JWT, SMTP, App BaseUrl, Storage path
└── Program.cs                       # DI registration, CORS, JWT auth, Hangfire server & dashboard
```

---

## 3. Why Hangfire & How Background Jobs Work

### Why We Use Hangfire
1. **Persistence Across Restarts**: Unlike in-memory timers or `IHostedService` loops, Hangfire persists job definitions, schedules, and execution history in **SQL Server** (`Hangfire.SqlServer` reusing `DefaultConnection`). If the server restarts, scheduled jobs are not lost.
2. **Decoupled from HTTP Requests**: Payment reminders and monthly invoice generation must run automatically on a schedule even when no user is logged in or sending API requests.
3. **Built-in Monitoring & Manual Triggers**: `Program.cs` mounts the **Hangfire Dashboard** at `/hangfire` (`app.UseHangfireDashboard("/hangfire")`), allowing developers/admins to inspect job status, view execution logs, check failures, and manually trigger jobs on demand.
4. **SQL Server Storage Tuning** (`Program.cs`):
   - `CompatibilityLevel.Version_180`
   - `CommandBatchMaxTimeout = 5 minutes`
   - `SlidingInvisibilityTimeout = 5 minutes`
   - `QueuePollInterval = TimeSpan.Zero`
   - `UseRecommendedIsolationLevel = true`
   - `DisableGlobalLocks = true`

### The Hangfire Job We Use: `ReminderJob`
In `Program.cs`, a single recurring job is registered:

```csharp
RecurringJob.AddOrUpdate<ReminderJob>(
    "daily-reminders",
    job => job.RunAsync(),
    "0 8 * * *");
```

- **Job ID**: `daily-reminders`
- **Schedule**: Every day at **8:00 AM UTC** (`0 8 * * *`)
- **Execution Method**: `ReminderJob.RunAsync()` (resolved as a scoped service via DI)

`ReminderJob.RunAsync()` performs **two distinct automated tasks** using `today = DateOnly.FromDateTime(DateTime.UtcNow)`:

#### Task A: Daily Payment Reminders
1. Queries all invoices where:
   - `Invoice.Status == InvoiceStatus.Pending`, **and**
   - `Invoice.Client.IsReminderEnabled == true`
2. Calculates `daysUntilDue = DueDate.DayNumber - today.DayNumber` and `daysOverdue = today.DayNumber - DueDate.DayNumber`.
3. Dispatches reminders based on the following rules:
   - **3 days before due date** (`daysUntilDue == 3`): Sends a **gentle first reminder** (`isSecondReminder: false`).
   - **1 to 3 days overdue** (`daysOverdue` between `1` and `3`): Sends a **first overdue reminder** (`isSecondReminder: false`).
   - **4 or more days overdue** (`daysOverdue >= 4`): Sends an **urgent/firm second reminder** (`isSecondReminder: true`).

> **Note**: Invoices with status `ProofSubmitted`, `Paid`, or `Rejected`, or belonging to clients with `IsReminderEnabled == false`, are automatically skipped.

#### Task B: Monthly Recurring Invoice Auto-Generation
1. Runs **only on the 1st day of the month** (`if (today.Day == 1)`).
2. Queries all invoices from the **previous month** (`today.AddMonths(-1)`) where `IsRecurring == true` and `IssueDate.Year == lastMonth.Year && IssueDate.Month == lastMonth.Month`.
3. For each matching template invoice, calls `IInvoiceService.CreateAsync(template.CreatedById, newDto)` with:
   - Same `ClientId`, `Description`, `Amount`, and `CreatedById`
   - `IssueDate = today`
   - `DueDate = today.AddDays(30)`
   - `IsRecurring = true`
4. Because it uses `InvoiceService.CreateAsync`, each newly generated recurring invoice automatically receives a fresh unique `InvoiceNumber`, a new 30-day payment token, and dispatches an initial invoice email with its PDF attached.

---

## 4. Automated Email Generation & Dispatch

All email generation and SMTP delivery is handled by `EmailService` (`Services/EmailService.cs`) using **MailKit** (`MailKit.Net.Smtp.SmtpClient`) and **MimeKit**.

### When Emails Are Triggered
1. **New Invoice Email (`EmailTypes.NewInvoice`)**:
   - Triggered automatically inside `InvoiceService.CreateAsync(...)` immediately after the invoice is saved to the database (including recurring invoices created by Hangfire).
   - Subject: `Invoice {InvoiceNumber} from InvoiceFlow`
2. **Payment Reminder Email (`EmailTypes.Reminder`)**:
   - Triggered by `ReminderJob.RunAsync()`.
   - Double-checks invoice status inside `SendReminderEmailAsync`: if `Status` is `Paid` or `ProofSubmitted`, it aborts without sending.
   - Subject (`isSecondReminder == false`): `Reminder: Invoice {InvoiceNumber} is due soon`
   - Subject (`isSecondReminder == true`): `URGENT: Invoice {InvoiceNumber} is overdue`

### How Each Email Is Generated
1. **HTML Body Construction**:
   - `BuildInvoiceEmailBody(invoice)`: Generates an HTML template addressed to `invoice.Client.Name` containing a summary table (`Invoice #`, `Amount` in `PKR`, `Due Date`), a blue **"View Invoice & Pay"** button linking to `{App:BaseUrl}/pay/{invoice.PaymentTokenHash}`, and the token expiration date (`TokenExpiresAt`).
   - `BuildReminderEmailBody(invoice, isSecondReminder)`: Generates an HTML template with either a friendly reminder or a final urgent warning (`⚠️ Urgent:`), a summary table (`Invoice #`, `Amount Due` in `PKR`, `Due Date`), and a red **"Pay Now"** button linking to `{App:BaseUrl}/pay/{invoice.PaymentTokenHash}`.
2. **Dynamic PDF Attachment (`attachPdf: true`)**:
   - `EmailService` avoids a circular dependency with `InvoiceService` by creating a fresh DI scope via `IServiceScopeFactory` and resolving concrete `InvoiceService` to call `GeneratePdfInternalAsync(invoice.Id)`.
   - **QuestPDF** builds an A4 PDF (`{InvoiceNumber}.pdf`) containing the invoice number, issue/due dates, status, client billing block, line-item table, total in PKR, and the accountant's payment instructions (Bank name, account/IBAN, and/or JazzCash/Easypaisa wallet).
   - The PDF byte array is attached as `application/pdf`.
3. **SMTP Delivery**:
   - Reads `Smtp:Host` (default `smtp.gmail.com`), `Smtp:Port` (default `587`), `Smtp:SenderEmail`, `Smtp:SenderName`, and `Smtp:Password` from configuration.
   - Connects using `SecureSocketOptions.StartTls`, authenticates, sends the `MimeMessage`, and disconnects.
4. **Audit Logging & Fault Tolerance**:
   - Every send attempt writes a record to the `EmailLogs` table (`InvoiceId`, `RecipientEmail`, `EmailType`, `Status`, `Attempts = 1`, `ErrorMessage`, `OccurredAt`).
   - On success: `Status = EmailStatus.Sent`, `ErrorMessage = ""`.
   - On failure: Exceptions are caught so invoice creation does not fail; `Status = EmailStatus.Failed` and `ErrorMessage` (truncated to 500 characters) are logged to `EmailLogs`.

---

## 5. Core Business Logic & Restrictions

### Authentication & Multi-Tenancy
- **JWT Bearer Auth**: Tokens are signed with **HMAC-SHA256** (`JwtService.cs`) containing `sub` (User ID), `email`, `name`, and `jti`.
  - Note: In `Program.cs`, `RequireExpirationTime` and `ValidateLifetime` are currently `false`.
- **BCrypt Passwords**: Passwords are hashed using `BCrypt.Net.BCrypt.HashPassword` and verified via `BCrypt.Net.BCrypt.Verify`.
- **Strict Tenant Isolation**: All authenticated controllers inherit from `AuthorizedControllerBase` and extract `userId` from the JWT `sub`/`NameIdentifier` claim. Every query, update, delete, PDF download, Excel export, and proof review filters by `CreatedById == userId`.
- **Registration Endpoint**: `POST /api/users` is marked `[AllowAnonymous]` for initial setup (should be restricted in production if needed).

### Clients & Bulk Import Restrictions
- **Per-User Email Uniqueness**: `Clients` has a composite unique index on `(Email, CreatedById)`. Two different accountants can each have a client with the same email, but one accountant cannot add duplicate client emails.
- **Delete Protection**: A client **cannot** be deleted if they have any existing invoices (`InvalidOperationException` thrown; invoices must be deleted first).
- **Bulk Import (`POST /api/clients/import`)**:
  - Only `.csv`, `.xlsx`, and `.xls` files are accepted.
  - CSV expects columns in order: `Name, Email, Phone, [Company], [City], [IsReminderEnabled]` (skips header row and rows with `< 3` columns).
  - Excel uses header row mapping (`Name`, `Email`, `Phone` are required; `Company`, `City`, `IsReminderEnabled` are optional).
  - Duplicate emails already owned by the current `userId` are automatically skipped.

### Invoices & Public Payment Links
- **Invoice Number Format**: `INV-YYYYMMDD-XXXX` (using UTC date and a 4-character uppercase hex suffix from `Guid.NewGuid()`).
- **Cryptographic Payment Tokens**:
  - Generated from 32 random bytes (`RandomNumberGenerator.GetBytes(32)`), URL-safe Base64 encoded, and hashed with **SHA-256** (`PaymentTokenHash`, 64-char hex).
  - Tokens expire **30 days** after creation (`DateTime.UtcNow.AddDays(30)`).
  - Public endpoints accept either the raw token or the stored hash and enforce `TokenExpiresAt > DateTime.UtcNow` (returning `404 Not Found` if invalid or expired).
- **Public Data Minimization**: `PublicInvoiceDto` exposes only `InvoiceNumber`, `ClientName`, `Description`, `Amount`, `DueDate`, `Status`, and formatted `PaymentInstructions`—never internal database IDs.

### Payment Proof Upload & Review Restrictions
- **Allowed File Types**: Strictly `image/jpeg` (`.jpg`), `image/png` (`.png`), and `application/pdf` (`.pdf`).
- **Max File Size**: **5 MB** (`5 * 1024 * 1024` bytes).
- **Safe Disk Storage**: Files are saved to `Storage:UploadPath` (default `uploads/proofs`) using a random GUID filename (`{Guid:N}{ext}`) to prevent path traversal or filename collisions.
- **Status Transitions**:
  - Uploading a proof sets `PaymentProof.ReviewStatus = Pending` and `Invoice.Status = InvoiceStatus.ProofSubmitted` (which halts automated reminders).
  - Reviewing a proof (`PATCH /api/payment-proofs/{id}/review`):
    - If `approved == false`, **`rejectReason` is mandatory** (returns `400 Bad Request` if empty).
    - Approving sets `ReviewStatus = Approved` and `Invoice.Status = InvoiceStatus.Paid`.
    - Rejecting sets `ReviewStatus = Rejected` and `Invoice.Status = InvoiceStatus.Rejected`.

### Monthly Excel Report (`GET /api/invoices/report`)
- Validates `year >= 2000` and `month` between `1` and `12`.
- Filters invoices by `CreatedById == userId` and `IssueDate` within the requested calendar month.
- Dynamically labels `Pending` invoices past their `DueDate` as `"Overdue"` and color-codes rows (`Paid` = LightGreen, `Overdue` = LightSalmon, others = LightYellow), with summary totals (`Paid Total`, `Pending Total`, `Overdue Total`) at the bottom.

---

## 6. Database Schema & Entities

| Entity | Table | Key Fields & Constraints | Delete Behavior |
| :--- | :--- | :--- | :--- |
| **`User`** | `Users` | `Id`, `Name` (100), `Email` (150, unique), `PasswordHash`, `Bank` (`HBL`, `ASKARI`, `ALFALAH`, `UBL`, `MCB`), `BankAccountNumber` (50), `DigitalWallet` (20) | Restrict on Clients & Invoices |
| **`Client`** | `Clients` | `Id`, `Name` (100), `Email` (150), `Phone` (20), `Company` (150), `City` (50), `IsReminderEnabled` (default `true`), `CreatedById` | Composite unique `(Email, CreatedById)`; Restrict on Invoices |
| **`Invoice`** | `Invoices` | `Id`, `InvoiceNumber` (30, unique), `CreatedById`, `ClientId`, `Description` (500), `Amount` (18,2), `IssueDate`, `DueDate`, `Status` (`Pending`, `ProofSubmitted`, `Paid`, `Rejected`), `IsRecurring`, `PaymentTokenHash` (64), `TokenExpiresAt` | Cascade to PaymentProofs & EmailLogs |
| **`PaymentProof`** | `PaymentProofs` | `Id`, `InvoiceId`, `StoredFileName` (200), `FileType` (`jpg`, `png`, `pdf`), `FileSize`, `UploadedAt`, `ReviewStatus` (`Pending`, `Approved`, `Rejected`), `RejectReason` (300), `ReviewedAt` | Cascade from Invoice |
| **`EmailLog`** | `EmailLogs` | `Id`, `InvoiceId`, `RecipientEmail` (150), `EmailType` (`NewInvoice`, `Reminder`, `ProofRejected`), `Status` (`Pending`, `Sent`, `Failed`), `Attempts`, `ErrorMessage` (500), `OccurredAt` | Cascade from Invoice |

> **Seeded User**: `UserConfiguration` seeds a default user (`Id = 1`, `Name = "Zain Baig"`, `Email = "zain@123gmail.com"`, `Bank = Bank.HBL`).

---

## 7. API Endpoints Reference

### Users (`/api/users`)
| Method | Route | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/users/login` | Public | Authenticate with email & password, returns JWT |
| `POST` | `/api/users` | Public | Register a new user/accountant |
| `GET` | `/api/users/me` | Bearer | Get current logged-in user profile |
| `PUT` | `/api/users/me` or `/api/users/{id}` | Bearer | Update name, bank, account number, and digital wallet |

### Clients (`/api/clients`) — *Requires Bearer Token*
| Method | Route | Description |
| :--- | :--- | :--- |
| `GET` | `/api/clients` | List all clients owned by the logged-in user |
| `GET` | `/api/clients/{id}` | Get a single client by ID |
| `POST` | `/api/clients` | Create a new client |
| `PUT` | `/api/clients/{id}` | Update client details |
| `DELETE` | `/api/clients/{id}` | Delete client (fails if client has invoices) |
| `POST` | `/api/clients/import` | Bulk import clients from `.csv`, `.xlsx`, or `.xls` (`file` form-data) |

### Invoices (`/api/invoices`) — *Requires Bearer Token*
| Method | Route | Description |
| :--- | :--- | :--- |
| `GET` | `/api/invoices` | List all invoices created by the logged-in user |
| `GET` | `/api/invoices/{id}` | Get invoice details by ID |
| `POST` | `/api/invoices` | Create invoice (generates token, PDF, and sends email) |
| `PATCH` | `/api/invoices/{id}/mark-paid` | Manually mark an invoice as `Paid` |
| `DELETE` | `/api/invoices/{id}` | Delete an invoice (cascades proofs & email logs) |
| `GET` | `/api/invoices/{id}/pdf` | Download invoice PDF |
| `GET` | `/api/invoices/report?year=YYYY&month=M` | Download monthly Excel (`.xlsx`) report |

### Payment Proofs (`/api/payment-proofs`) — *Requires Bearer Token*
| Method | Route | Description |
| :--- | :--- | :--- |
| `GET` | `/api/payment-proofs/invoice/{invoiceId}` | List all proofs for an owned invoice |
| `GET` | `/api/payment-proofs/{id}/file` | Stream/download the uploaded proof file |
| `PATCH` | `/api/payment-proofs/{id}/review` | Approve or reject a proof (`rejectReason` required on rejection) |

### Public Client Portal (`/api/public/invoices`) — *No Auth Required*
| Method | Route | Description |
| :--- | :--- | :--- |
| `GET` | `/api/public/invoices/{token}` | View public invoice details & payment instructions |
| `GET` | `/api/public/invoices/{token}/pdf` | Download the invoice PDF |
| `POST` | `/api/public/invoices/{token}/proof` | Upload payment proof (`file` form-data; JPG/PNG/PDF, max 5 MB) |

---

## 8. Instructions to Run the Backend

### Prerequisites
- **.NET 10 SDK** (`net10.0`)
- **SQL Server** (e.g., SQL Server Express or LocalDB)
- **EF Core CLI** (optional, for running migrations):
  ```bash
  dotnet tool install --global dotnet-ef
  ```

### Step 1: Configure `appsettings.json`
Update `appsettings.json` (or use `dotnet user-secrets` for sensitive values) with your environment settings:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER;Database=InvoiceManagement;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "Jwt": {
    "Secret": "YOUR_LONG_RANDOM_SECRET_KEY_AT_LEAST_32_CHARS",
    "Issuer": "InvoiceManagementAPI",
    "Audience": "InvoiceManagementClient"
  },
  "Smtp": {
    "Host": "smtp.gmail.com",
    "Port": "587",
    "SenderEmail": "your-email@gmail.com",
    "SenderName": "InvoiceFlow",
    "Password": "your-gmail-app-password"
  },
  "App": {
    "BaseUrl": "http://localhost:3000"
  },
  "Storage": {
    "UploadPath": "uploads/proofs"
  }
}
```

> **Tip**: For Gmail SMTP, use a Google **App Password** rather than your regular account password.

### Step 2: Apply Database Migrations
Run the EF Core migrations to create the `InvoiceManagement` database and tables:

```bash
dotnet ef database update
```

*(Hangfire will automatically create its own schema tables in the same SQL Server database on first startup.)*

### Step 3: Restore & Run the Application
```bash
dotnet restore
dotnet run
```

Or run with the HTTPS profile:
```bash
dotnet run --launch-profile https
```

### Step 4: Verify Endpoints & Hangfire Dashboard
- **HTTP API**: `http://localhost:5012`
- **HTTPS API**: `https://localhost:7129`
- **Hangfire Dashboard**: `http://localhost:5012/hangfire` (or `https://localhost:7129/hangfire`) — inspect the `daily-reminders` recurring job or trigger it manually for testing.
