# EnterpriseDemoApp

Unified Solution Structure for .NET 8 API & Angular UI

## Project Structure

```
EnterpriseDemoApp/
│
├── src/
│   ├── api/        # ASP.NET Core Web API (.NET 8)
│   └── ui/
│       └── enterprise-demo-app-ui/   # Angular frontend
│
└── EnterpriseDemoApp.sln  # Solution file (includes API project)
```

## How to Build & Run

### Backend (API)
1. Open terminal in `src/api`.
2. Run:
   ```powershell
   dotnet build
   dotnet run
   ```
3. API will be available at `https://localhost:5001` (default).

### Frontend (Angular)
1. Open terminal in `src/ui/enterprise-demo-app-ui`.
2. Run:
   ```powershell
   npm install
   ng serve
   ```
3. UI will be available at `http://localhost:4200` (default).

## Unified Development
- Both projects are managed under one root folder.
- Use the solution file for .NET projects.
- Use this README for onboarding and workflow.

## Next Steps
- Set up SQL Server database and migrations.
- Prepare Docker and Azure configs in `infra/`.
- Develop modules: authentication, catalog, orders, etc.

---
For any questions, see the documentation in each project folder or ask your Tech Lead.
