# HR Leave Management System

An HR leave management system built with **ASP.NET Core 8** using **Clean Architecture** and **CQRS**, with a **React** frontend.

Employees can request leave and track their requests. Administrators manage leave types, allocations, employees, and approve or reject requests.

---

## Features

- **Authentication**: JWT-based login and registration (ASP.NET Core Identity)
- **Role-based access**: `Administrator` and `Employee` roles
- **Leave types**: create, update, delete, and list leave types with default days
- **Leave allocations**: assign leave days per employee, leave type, and period
- **Leave requests**: submit, update, cancel, and approve/reject requests, with comments
- **Employees**: manage employee records linked to identity users
- **Email notifications** via SendGrid
- **Global exception handling** middleware
- **Swagger UI** with Bearer token support

---

## Tech Stack

| Layer      | Technologies |
|------------|--------------|
| Backend    | .NET 8, ASP.NET Core Web API, MediatR, AutoMapper, FluentValidation |
| Data       | Entity Framework Core 8, PostgreSQL (Npgsql) |
| Security   | ASP.NET Core Identity, JWT Bearer authentication |
| Email      | SendGrid |
| Frontend   | React 19, Vite, React Router, Axios, Tailwind CSS, Lucide icons |
| Testing    | xUnit, Moq, Shouldly, EF Core InMemory |

---

## Architecture

The solution follows Clean Architecture: dependencies point inward, and the core has no knowledge of infrastructure.

![Clean Architecture diagram](docs/architecture.png)

### Project Structure

```
src/
├── API/
│   └── HRLeaveManagment.API              # Controllers, middleware, Program.cs
├── Core/
│   ├── HRLeaveManegent.Domin             # Entities: Employee, LeaveType, LeaveAllocation, LeaveRequest
│   └── HR.LeaveManagement.Application    # Features (Commands/Queries), contracts, mapping, exceptions
├── Infustucure/
│   ├── HRLeaveManagmentPersistence       # EF Core DbContext, repositories, migrations
│   ├── HRLeaveManagment.Identity         # Identity, JWT auth, seeded users/roles
│   └── HRLeaveManegment.nfrastracture    # Email service (SendGrid)
└── UI/
    └── HRLeaveManagment.UIReact          # React + Vite frontend
Test/
├── HRLeaveMamagment.Application.UnitTest
└── HRLeaveManagement.Persistence.IntegrationTests
```

Each feature in the Application layer is organized by CQRS:

```
Features/
├── Employees/        Commands/ · Queries/
├── LeaveAllocations/ Commands/ · Queries/
├── LeaveRequest/     Commands/ · Queries/ · Shared/
└── LeaveType/        Commands/ · Queries/
```

---

## Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [PostgreSQL](https://www.postgresql.org/download/)
- [Node.js](https://nodejs.org/) 18+ and npm
- EF Core CLI: `dotnet tool install --global dotnet-ef`

### 1. Configure the API

Edit `src/API/HRLeaveManagment.API/appsettings.json` (or use [user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets)):

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=HR-Leave-Managment-System;Username=postgres;Password=<your-password>"
  },
  "EmailSettings": {
    "ApiKey": "<your-sendgrid-api-key>",
    "FromAddress": "no-reply@hrsystem",
    "FromName": "HR Management System"
  },
  "JwtSettings": {
    "Key": "<a-long-random-secret-key>",
    "Issuer": "HRLeaveManagement",
    "Audience": "HRLeaveManagementUser",
    "DurationInMinutes": 60
  }
}
```

> Don't commit real passwords, API keys, or JWT keys.

### 2. Create the database

Both the application data and the identity data use the same connection string. Apply both sets of migrations from the `src` folder:

```bash
cd src

dotnet ef database update --context HRDbContext \
  --project Infustucure/HRLeaveManagmentPersistence \
  --startup-project API/HRLeaveManagment.API

dotnet ef database update --context LeaveManagementIdentityDbContext \
  --project Infustucure/HRLeaveManagment.Identity \
  --startup-project API/HRLeaveManagment.API
```

### 3. Run the API

```bash
cd src/API/HRLeaveManagment.API
dotnet run --launch-profile http
```

- API: `http://localhost:5293`
- Swagger: `http://localhost:5293/swagger`

### 4. Run the frontend

```bash
cd src/UI/HRLeaveManagment.UIReact/hrleavemanagment.uireact
npm install
npm run dev
```

The frontend calls the API at `http://localhost:5293/api` (set in `src/services/api.js` and `src/services/authService.js`).

### Default users

The identity migration seeds two accounts:

| Role          | Email                 | Password   |
|---------------|-----------------------|------------|
| Administrator | `admin@localhost.com` | `P@sw0rd1` |
| Employee      | `user@localhost.com`  | `P@sw0rd1` |

Change these before deploying anywhere public.

---

## API Endpoints

All endpoints are under `/api`. Endpoints marked **Admin** require the `Administrator` role; **Auth** requires any logged-in user.

### Auth
| Method | Route                | Access |
|--------|----------------------|--------|
| POST   | `/Auth/login`        | Public |
| POST   | `/Auth/register`     | Public |

### Leave Types
| Method | Route              | Access |
|--------|--------------------|--------|
| GET    | `/LeaveType`       | Public |
| GET    | `/LeaveType/{id}`  | Public |
| POST   | `/LeaveType`       | Public |
| PUT    | `/LeaveType/{id}`  | Public |
| DELETE | `/LeaveType/{id}`  | Public |

### Leave Allocations
| Method | Route                              | Access |
|--------|------------------------------------|--------|
| GET    | `/LeaveTypeAllocation`             | Public |
| GET    | `/LeaveTypeAllocation/{id}`        | Public |
| POST   | `/LeaveTypeAllocation`             | Admin  |
| PUT    | `/LeaveTypeAllocation/{id}`        | Admin  |
| DELETE | `/LeaveTypeAllocation/{id}`        | Admin  |

### Leave Requests
| Method | Route                              | Access |
|--------|------------------------------------|--------|
| GET    | `/LeaveRequests?isLoggedInUser=`   | Auth   |
| GET    | `/LeaveRequests/{id}`              | Auth   |
| POST   | `/LeaveRequests`                   | Auth   |
| PUT    | `/LeaveRequests`                   | Auth   |
| DELETE | `/LeaveRequests/{id}`              | Auth   |
| PUT    | `/LeaveRequests/CancelRequest`     | Auth   |
| PUT    | `/LeaveRequests/UpdateApproval`    | Admin  |

### Employees
| Method | Route               | Access |
|--------|---------------------|--------|
| GET    | `/Employees`        | Auth   |
| POST   | `/Employees`        | Admin  |
| PUT    | `/Employees/{id}`   | Admin  |
| DELETE | `/Employees/{id}`   | Admin  |

To call protected endpoints in Swagger, log in via `/Auth/login`, click **Authorize**, and enter `Bearer <token>`.

---

## Running Tests

```bash
dotnet test Test/HRLeaveMamagment.Application.UnitTest
dotnet test Test/HRLeaveManagement.Persistence.IntegrationTests
```

---

## License

This project is for learning and portfolio purposes.
