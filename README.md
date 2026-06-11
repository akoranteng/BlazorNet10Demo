
📘 BlazorNet10Demo
A clean .NET 10 Blazor Web App structured with Domain, DataAccess, and UI projects.
This repository demonstrates a modern, maintainable, and scalable multi‑project architecture suitable for real‑world Blazor applications.
🚀 Overview
This solution is designed as a teaching‑quality foundation for building Blazor Web Apps using a layered architecture.
It separates responsibilities clearly:

Domain → Core models and business entities

DataAccess → EF Core DbContext, repositories, and persistence logic

UI → Blazor Web App (server‑side) with pages, components, and dependency injection

This structure keeps your code clean, testable, and ready for future expansion.

🚀 Overview
This solution is designed as a teaching‑quality foundation for building Blazor Web Apps using a layered architecture.
It separates responsibilities clearly:

Domain → Core models and business entities

DataAccess → EF Core DbContext, repositories, and persistence logic

UI → Blazor Web App (server‑side) with pages, components, and dependency injection

This structure keeps your code clean, testable, and ready for future expansion.

BlazorNet10DemoSolution
│
├── BlazorNet10Demo.Domain
│     └── Models, entities, and core logic
│
├── BlazorNet10Demo.DataAccess
│     └── EF Core DbContext, repositories, data services
│
└── BlazorNet10Demo.UI
      └── Blazor Web App (server-side), components, pages, DI setup

🎯 Goals of This Project
Provide a clean starting point for Blazor development

Demonstrate a proper multi‑project architecture

Serve as a template for future .NET 10 Blazor applications

Support teaching, demos, and experimentation

Maintain a professional GitHub presence with clean commits and structure

🛠️ Technologies Used
.NET 10

Blazor Web App

C# 13

Entity Framework Core

Visual Studio 2026

GitHub version control

Layered architecture best practices

📦 Getting Started
Prerequisites
Visual Studio 2026 (or later)

.NET SDK 10

Git installed

Clone the repository
📦 Getting Started
Prerequisites
Visual Studio 2026 (or later)

.NET SDK 10

Git installed

git clone https://github.com/<your-username>/BlazorNet10Demo.git

Open the solution
Open BlazorNet10DemoSolution.sln in Visual Studio.

Build
Perform a Clean → Rebuild to ensure all projects compile.

🧩 Architecture Philosophy
This project follows a clean separation of concerns:

Domain contains pure C# classes with no dependencies

DataAccess depends on Domain

UI depends on both Domain and DataAccess

This ensures:

Maintainability

Testability

Scalability

Clear boundaries

Minimal coupling

📌 Current Status
✔ Solution created

✔ Projects structured

✔ References added

✔ .gitignore configured (VisualStudio)

✔ Initial rebuild successful






     



