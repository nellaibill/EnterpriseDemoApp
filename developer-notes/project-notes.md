# Developer Notes: EnterpriseDemoApp

## What Has Been Done So Far

1. **Project Structure Created**
   - Root folder: `EnterpriseDemoApp`
   - Subfolders:
     - `src/api` for ASP.NET Core Web API (.NET 8)
     - `src/ui/enterprise-demo-app-ui` for Angular frontend
     - `EnterpriseDemoApp.sln` solution file (includes API project)

2. **Scaffolded Projects**
   - ASP.NET Core Web API project created in `src/api/EnterpriseDemoApp.Api`
   - Angular project created in `src/ui/enterprise-demo-app-ui`
   - Solution file created and API project added
   - Unified README added at root with build/run instructions

3. **Entity Framework Core Setup**
   - Installed NuGet packages:
     - Microsoft.EntityFrameworkCore.SqlServer
     - Microsoft.EntityFrameworkCore.Tools

4. **Database Setup & Migration (For Students)**
   - Created data models: User, Product, Order, OrderItem (in `Models` folder)
   - Created `AppDbContext` class for Entity Framework Core
   - Configured SQL Server connection string in `appsettings.json` (with TrustServerCertificate for local dev)
   - Ran initial migration and updated the database using:
     - `dotnet ef migrations add InitialCreate`
     - `dotnet ef database update`
   - Tables are now created in SQL Server Express (`EnterpriseDemoDb`)
   - Common issues: SSL certificate trust (fixed by adding `TrustServerCertificate=True`)
   - Students should understand:
     - How models map to tables
     - How migrations work
     - How to troubleshoot connection issues

5. **API Controllers (CRUD Endpoints for Students)**
   - Created UserController, ProductController, and OrderController in `Controllers` folder
   - Each controller provides CRUD endpoints:
     - GET (all, by id)
     - POST (create)
     - PUT (update)
     - DELETE (remove)
   - OrderController includes related OrderItems
   - Students should learn:
     - How controllers map HTTP requests to database actions
     - How to use Entity Framework Core for data access
     - How to test endpoints with Swagger or Postman

## Next Steps Planned

1. **Database & Migrations**
   - Scaffold basic data models (User, Product, Order)
   - Create DbContext class
   - Configure SQL Server connection string
   - Add and run initial migration to create database schema

2. **Backend Development**
   - Implement authentication (JWT, OAuth, Azure AD ready)
   - Develop modules: User Management, Product Catalog, Order Processing, Reporting, Notifications
   - Apply design patterns: repository, unit of work, dependency injection

3. **Frontend Development**
   - Set up Angular routing, modules, and core components
   - Integrate with backend APIs
   - Implement authentication UI, catalog, orders, reporting, notifications

4. **Cloud & DevOps**
   - Prepare Docker and Azure configs in `infra/`
   - Integrate Azure services (Storage, Key Vault, Application Insights, Service Bus, Functions)
   - Set up CI/CD pipeline (Azure DevOps)

5. **Security & Real-Time Features**
   - Implement secure coding practices
   - Add SignalR for real-time features
   - Set up automated testing

---

**Tip:** Update this file as you progress through the project for easy tracking and onboarding.
