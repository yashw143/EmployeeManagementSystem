EmployeeManagementSystem
│
├── EmployeeManagementSystem.API
│   ├── EmployeeManagementSystem.API.sln
│   └── ASP.NET Core Web API (JWT + EF + SQL Server)
│
├── EmployeeManagementSystem.MVC
│   ├── EmployeeManagementSystem.MVC.sln
│   └── ASP.NET MVC (UI consuming API)
│
 
# Employee Management System

A real-world **Employee Management System** built using **ASP.NET Core Web API** and **ASP.NET MVC** as two separate solutions, following enterprise-level architecture.

---

## 📁 Project Structure

This repository contains **two independent solutions**:

### 1️⃣ EmployeeManagementSystem.API
- ASP.NET Core Web API
- JWT Authentication
- Entity Framework Core
- SQL Server
- Repository Pattern
- Swagger API Documentation

### 2️⃣ EmployeeManagementSystem.MVC
- ASP.NET MVC application
- Consumes secured Web API
- JavaScript Fetch API
- Token-based authentication
- Employee CRUD UI

---

## 🚀 Tech Stack

- ASP.NET Core Web API
- ASP.NET MVC
- Entity Framework Core
- SQL Server
- JWT Authentication
- JavaScript (Fetch API)
- Swagger (OpenAPI)
- Git & GitHub

---

## ✨ Features

### 🔐 Authentication
- Login API with JWT token generation
- Token-based authorization
- Secure API endpoints

### 👨‍💼 Employee Management
- Create Employee
- View Employees
- Update Employee
- Delete Employee

### 🧩 Architecture
- API and UI separated into different solutions
- Repository Pattern
- DTO usage for clean data transfer
- MVC consuming secured API

---

## 🔐 Authentication Flow

1. User logs in from MVC application
2. API returns JWT token
3. Token stored in browser localStorage
4. Token sent in Authorization header
5. API validates token before processing request

---

## ⚙️ How to Run the Project

### Step 1: Run API Project
1. Open `EmployeeManagementSystem.API.sln`
2. Update connection string in `appsettings.json`
3. Run the API
4. Access Swagger:

