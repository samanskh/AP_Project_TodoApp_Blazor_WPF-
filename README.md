# Todo App

A C# coursework project with a Blazor web app and a WPF desktop client. Both clients in Phase 2 use the same ASP.NET Core API to manage todo lists and tasks, including due dates, starred tasks, and completion status. The API stores data in SQL Server through Entity Framework Core.

## Project layout

| Phase | Projects | Data source |
| --- | --- | --- |
| Phase 2 | [Blazor](Phase2/Blazor/TodoApp), [WPF](Phase2/WPF/TodoApp2%20-%20Copy), [ASP.NET Core API](Phase2/Server/Wokshop_Filter/WebApplication1) | SQL Server |
| Phase 1 | [Blazor](Phase1/blazor/TodoApp), [WPF](Phase1/wpf/TodoApp2%20-%20Copy) | Local JSON Server on port 5000 |

Start with Phase 2 for the full application.

## Run Phase 2 on Windows

You need the .NET 8 SDK and either SQL Server Express LocalDB or another SQL Server instance. The Blazor stylesheet is included, so running the web client does not require Node.js.

### 1. Start the API

From the repository root, run these commands in PowerShell:

```powershell
cd Phase2/Server/Wokshop_Filter/WebApplication1
dotnet dev-certs https --trust
dotnet tool install dotnet-ef --version 8.0.6 --tool-path ./.tools
& ./.tools/dotnet-ef.exe database update
dotnet run --launch-profile https
```

The default connection string uses `(localdb)\MSSQLLocalDB` and creates the `TodoAppCoursework` database when the migrations are applied. If you use a different SQL Server instance, set `ConnectionStrings__DefaultSQLConnection` in the API terminal before the migration and run commands.

Open [Swagger UI](https://localhost:7229/swagger) to view the API. The list and task routes are under `/api/TodoTasks`.

### 2. Start either client

Keep the API running. In a second terminal at the repository root, choose a client:

| Client | Command |
| --- | --- |
| Blazor | `dotnet run --project "Phase2/Blazor/TodoApp/TodoApp.csproj" --launch-profile https` |
| WPF | `dotnet run --project "Phase2/WPF/TodoApp2 - Copy/TodoApp2.csproj"` |

Open [the Blazor app](https://localhost:7181/) or use the WPF window. Create a list, add a task to that list, and mark it complete. Reload the web page or reopen the desktop client to see changes saved from the other client.

## How it fits together

The Blazor components use an API service and the WPF views use view models backed by a data provider. Both clients send requests to the same API. The API handles list and task CRUD and includes endpoints for starred tasks, incomplete tasks, and tasks belonging to a specific list.

Phase 1 contains the earlier clients and their sample `db.json` files. Those clients expect JSON Server to serve either sample file at `http://localhost:5000`.
