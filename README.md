# MagicApi | .NET 8/10 Sprint

A RESTful Web API built to manage magical entities, focusing on CRUD operations, relationship mapping, and Test-Driven Development (TDD).

## 🚀 Sprint Objectives

The goal of this sprint is to build a robust API for managing Spells and Teachers with the following features:

### Teachers
* **GET** `/teachers` - Retrieve all teachers.
* **GET** `/teachers/{id}` - Retrieve a specific teacher.
* **POST** `/teachers` - Register a new teacher.
* **PATCH** `/teachers/{id}` - Partially update teacher details.
* **DELETE** `/teachers/{id}` - Remove a teacher from the system.

### Spells
* **GET** `/spells` - Retrieve all spells (Safe implementation).
* **GET** `/teachers/{id}/spells` - Retrieve all spells associated with a specific teacher.

### Health & Monitoring
* **GET** `/health` - Basic API health check.

## 🛠 Tech Stack
* **Runtime:** .NET 10
* **Framework:** ASP.NET Core Web API
* **IDE:** Visual Studio 26
* **Testing:** xUnit / FluentAssertions (TDD Approach)
* **Environment:** Windows 11 Pro / PowerShell 7.6

## 🧪 Engineering Principles
* **TDD:** Red-Green-Refactor workflow for all endpoints.
* **Clean Code:** Adherence to SOLID principles and DRY.
* **Commits:** Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`).
* **Status Codes:** Strict adherence to REST standards (201 for Created, 204 for No Content, etc.).

## 🏁 Getting Started
1. Clone the repository.
2. Navigate to the solution folder.
3. Run `dotnet restore` and `dotnet run --project MagicApi.Api`.