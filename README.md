# 🧑‍🎓 Students Management System

A **full-stack ASP.NET Core application** for managing students and departments.

- **Backend** – ASP.NET Core **Web API** + **EF Core** + **JWT Authentication**
- **Frontend** – ASP.NET Core **MVC UI** (Razor views) that calls the API using `HttpClient`
- **Database** – SQL Server with **Entity Framework Core** migrations

This project was built for learning real-world .NET concepts: Web API, EF Core, DTOs, AutoMapper, middleware, logging, authentication, and a UI that consumes the API.

---

## 🚀 Features

### Backend (Web API)

- User **registration & login** with JWT tokens (`AuthController`)
- **Students** module
  - Create, read, update, delete students
- **Departments** module
  - Create, read, update, delete departments
- **Global exception handling** using custom middleware
- **Logging** to log files (stored in `Logs/` folder)
- **AutoMapper** for mapping between Domain models and DTOs
- Separate **DbContexts** for Auth and Students data

### Frontend (MVC UI)

- ASP.NET Core MVC application (`StudentsManagementSystemUI`)
- Razor views for:
  - Departments (Create / Edit / Details / List)
  - Students (Create / Edit / Details / List)
- Uses `HttpClient` to call the Web API
- Stores JWT token after login and sends it in the `Authorization: Bearer <token>` header for secured calls

---

## 🛠 Tech Stack

- **Language:** C#
- **Framework:** .NET (ASP.NET Core)
- **Backend:** ASP.NET Core Web API
- **Frontend:** ASP.NET Core MVC (Razor Views)
- **ORM:** Entity Framework Core
- **Database:** SQL Server
- **Authentication:** JWT Bearer Tokens
- **Mapping:** AutoMapper
- **Logging:** Built-in logging + text log files
- **Tools:** Visual Studio, Git, Swagger (for API testing)

---

## 📂 Solution Structure

Solution: `StudentsManagementSystem`

```text
StudentsManagementSystem.sln
│
├── StudentsManagementSystem/           # Backend - Web API
│   ├── Controllers/
│   │   ├── AuthController.cs
│   │   ├── DepartmentController.cs
│   │   └── StudentController.cs
│   │
│   ├── Data/
│   │   ├── AuthDbContext.cs
│   │   └── StudentDbContext.cs
│   │
│   ├── Logs/
│   │   ├── log-YYYYMMDD.txt           # Log files
│   │
│   ├── Mappings/
│   │   └── AutoMapperProfile.cs
│   │
│   ├── Middleware/
│   │   └── ExceptionHandlerMiddleware.cs
│   │
│   ├── Migrations/
│   │   ├── AuthDb/...
│   │   └── StudentDbContextModelSnapshot.cs
│   │
│   ├── Models/
│   │   ├── Domain/
│   │   │   ├── BaseEntity.cs
│   │   │   ├── Department.cs
│   │   │   └── Student.cs
│   │   └── DTO/
│   │       ├── Authorization/
│   │       │   ├── AuthResponseDto.cs
│   │       │   ├── LoginRequestDto.cs
│   │       │   └── RegisterRequestDto.cs
│   │       ├── Department/
│   │       │   ├── DepartmentAddDto.cs
│   │       │   ├── DepartmentResponseDto.cs
│   │       │   └── DepartmentUpdateDto.cs
│   │       └── Students/              # (Student DTOs live here)
│   │           ├── StudentAddDto.cs
│   │           ├── StudentResponseDto.cs
│   │           └── StudentUpdateDto.cs
│   │
│   ├── appsettings.json
│   └── Program.cs
│
└── StudentsManagementSystemUI/         # Frontend - MVC UI
    ├── Controllers/
    │   ├── HomeController.cs
    │   ├── DepartmentsController.cs
    │   └── StudentsController.cs
    │
    ├── Services/
    │   ├── Departments/
    │   │   ├── DepartmentService.cs
    │   │   └── IDepartmentService.cs
    │   └── Students/
    │       ├── StudentService.cs
    │       └── IStudentService.cs
    │
    ├── Views/
    │   ├── Departments/
    │   │   ├── Create.cshtml
    │   │   ├── Edit.cshtml
    │   │   ├── Details.cshtml
    │   │   └── Index.cshtml
    │   ├── Students/
    │   │   ├── Create.cshtml
    │   │   ├── Edit.cshtml
    │   │   ├── Details.cshtml
    │   │   └── Index.cshtml
    │   ├── Home/
    │   │   ├── Index.cshtml
    │   │   └── Privacy.cshtml
    │   └── Shared/
    │       ├── _Layout.cshtml
    │       ├── _ValidationScriptsPartial.cshtml
    │       └── Error.cshtml
    │
    ├── Models/                         # ViewModels / ErrorViewModel
    ├── appsettings.json
    └── Program.cs
