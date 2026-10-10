<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>NHSCardiff — Health Protection Incident Tracker</span></h1><p><strong><span>Project:</span></strong><span> NHSCardiff</span><br><strong><span>Repository:</span></strong><span> </span><a href="https://github.com/mittalraghav45/NHSCardiff"><span>https://github.com/mittalraghav45/NHSCardiff</span></a><br><strong><span>Technology:</span></strong><span> C# / .NET 10 / Blazor / SQL Server / Docker / CI/CD</span><br><strong><span>Development environment:</span></strong><span> Windows 10/11, Visual Studio Code, PowerShell</span><br><strong><span>Last documented:</span></strong><span> October 2026</span></p><div><hr></div><h2><span>1. Project Overview</span></h2><p><span>NHSCardiff is a healthcare incident-tracking prototype demonstrating full-stack .NET development, relational database persistence, containerisation, automated testing and CI pipelines.</span></p><p><span>The application allows users to create and retrieve health-protection incidents, including their title, location, severity and reporting timestamp.</span></p><h3><span>Implemented features</span></h3><ul><li><p><span>ASP.NET Core MVC and REST API backend.</span></p></li><li><p><span>Blazor Interactive Server frontend in a separate project.</span></p></li><li><p><span>SQL Server persistence using Entity Framework Core.</span></p></li><li><p><span>Incident creation and retrieval.</span></p></li><li><p><span>Severity validation: Low, Medium, High.</span></p></li><li><p><span>Three-container Docker Compose environment.</span></p></li><li><p><span>Persistent SQL Server Docker volume.</span></p></li><li><p><span>13 automated xUnit test cases.</span></p></li><li><p><span>GitHub Actions CI pipeline.</span></p></li><li><p><span>Azure DevOps CI pipeline configured with a Windows self-hosted agent.</span></p></li></ul><p><strong><span>Important:</span></strong><span> The repository primarily contains the backend. The Blazor frontend source is maintained separately. The Docker Compose configuration expects both frontend and backend Docker images to exist.</span></p><div><hr></div><h2><span>2. System Architecture</span></h2><pre><code><span>                      USER
                       |
                  Web Browser
                       |
                       v
              BLAZOR FRONTEND
               Port 8080
                       |
                  HTTP / JSON
                       |
                       v
               ASP.NET CORE API
                 .NET 10
                 Port 8080
                       |
                Entity Framework
                       |
                       v
                  SQL SERVER
                    2022
                       |
                       v
                 DOCKER VOLUME
                health-sql-data</span></code></pre><h3><span>Architecture explanation</span></h3><p><strong><span>Presentation layer:</span></strong><span> Blazor Interactive Server provides the incident management interface and communicates with the backend using </span><code><span>HttpClient</span></code><span>.</span></p><p><strong><span>Application layer:</span></strong><span> ASP.NET Core processes HTTP requests, validates incident information and interacts with the database.</span></p><p><strong><span>Data access layer:</span></strong><span> Entity Framework Core maps C# models to relational tables.</span></p><p><strong><span>Persistence layer:</span></strong><span> SQL Server stores application records permanently. Docker's named volume preserves database files across ordinary container restarts and recreation.</span></p><h3><span>REST endpoints</span></h3>
Method | Endpoint | Description
-- | -- | --
GET | /api/incidents | Retrieve incidents
POST | /api/incidents | Create an incident

<h3><span>Useful diagnostic commands</span></h3><pre><code><span>dotnet --info

git status

docker info

docker compose ps

docker compose logs api --tail 100

docker compose logs sql --tail 100

dotnet test .\WebApplication2.Tests\WebApplication2.Tests.csproj</span></code></pre><div><hr></div><h1><span>14. Security and Data Protection</span></h1><p><span>This is a development prototype, not an approved production healthcare system.</span></p><p><span>Follow these rules:</span></p><ul><li><p><span>Never commit credentials or personal access tokens.</span></p></li><li><p><span>Keep SQL Server passwords in environment variables or a dedicated secrets mechanism.</span></p></li><li><p><span>Avoid using real patient or sensitive health records during development.</span></p></li><li><p><span>Do not expose SQL Server directly to the public internet.</span></p></li><li><p><span>Use HTTPS for deployed applications.</span></p></li><li><p><span>Apply access control and authentication before real-world use.</span></p></li><li><p><span>Separate development, test and production databases.</span></p></li><li><p><span>Back up persistent SQL Server data.</span></p></li><li><p><span>Review migrations before applying them.</span></p></li><li><p><span>Use SQL Server editions and licences appropriate for the deployment environment.</span></p></li><li><p><span>Never delete database volumes as part of routine CI builds.</span></p></li></ul><p><span>SQL Server Developer edition is intended for development and testing, not production workloads.</span></p><div><hr></div><h1><span>15. Project Status and Roadmap</span></h1><h2><span>Completed</span></h2><ul><li><span><input></span><div><p><span>ASP.NET Core backend.</span></p></div></li><li><span><input></span><div><p><span>Blazor frontend prototype.</span></p></div></li><li><span><input></span><div><p><span>Incident REST endpoints.</span></p></div></li><li><span><input></span><div><p><span>EF Core database integration.</span></p></div></li><li><span><input></span><div><p><span>SQL Server Docker container.</span></p></div></li><li><span><input></span><div><p><span>Docker Compose application.</span></p></div></li><li><span><input></span><div><p><span>Persistent SQL Server volume.</span></p></div></li><li><span><input></span><div><p><span>13 local automated test cases.</span></p></div></li><li><span><input></span><div><p><span>GitHub Actions build-and-test workflow.</span></p></div></li><li><span><input></span><div><p><span>Azure DevOps pipeline configuration.</span></p></div></li><li><span><input></span><div><p><span>Windows self-hosted Azure agent registration.</span></p></div></li><li><span><input></span><div><p><span>Project README documentation.</span></p></div></li></ul><h2><span>Remaining or requiring verification</span></h2><ul><li><span><input></span><div><p><span>Verify current Azure pipeline result after any new code changes.</span></p></div></li><li><span><input></span><div><p><span>Ensure Blazor frontend source is stored in a durable Git repository.</span></p></div></li><li><span><input></span><div><p><span>Automate Docker image builds in CI.</span></p></div></li><li><span><input></span><div><p><span>Publish versioned Docker images to a container registry.</span></p></div></li><li><span><input></span><div><p><span>Add SQL Server-backed integration testing.</span></p></div></li><li><span><input></span><div><p><span>Introduce application health checks.</span></p></div></li><li><span><input></span><div><p><span>Configure automated deployment to a persistent host.</span></p></div></li><li><span><input></span><div><p><span>Add application authentication and authorisation.</span></p></div></li><li><span><input></span><div><p><span>Implement reliable database backup and restore.</span></p></div></li><li><span><input></span><div><p><span>Configure monitoring, logs and alerts.</span></p></div></li><li><span><input></span><div><p><span>Implement deployment rollback.</span></p></div></li></ul><div><hr></div><h1><span>16. Three-Month Recovery Checklist</span></h1><p><strong><span>Use this section when returning to the project after an extended break.</span></strong></p><h3><span>Step 1 — Restore your development environment</span></h3><ul><li><p><span>Install Git.</span></p></li><li><p><span>Install Visual Studio Code.</span></p></li><li><p><span>Install .NET 10 SDK.</span></p></li><li><p><span>Install Docker Desktop.</span></p></li><li><p><span>Install EF Core CLI if needed.</span></p></li><li><p><span>Verify access to GitHub and Azure DevOps.</span></p></li></ul><h3><span>Step 2 — Restore source code</span></h3><pre><code><span>git clone https://github.com/mittalraghav45/NHSCardiff.git
cd NHSCardiff
git status</span></code></pre><p><span>Also retrieve the separately maintained Blazor frontend source.</span></p><h3><span>Step 3 — Check the project compiles</span></h3><pre><code><span>dotnet restore .\WebApplication2.Tests\WebApplication2.Tests.csproj

dotnet build .\WebApplication2.Tests\WebApplication2.Tests.csproj

dotnet test .\WebApplication2.Tests\WebApplication2.Tests.csproj</span></code></pre><h3><span>Step 4 — Restore Docker prerequisites</span></h3><ul><li><p><span>Start Docker Desktop.</span></p></li><li><p><span>Restore or create </span><code><span>health-sql-data</span></code><span>.</span></p></li><li><p><span>Restore database backup if needed.</span></p></li><li><p><span>Set the correct </span><code><span>SQL_PASSWORD</span></code><span>.</span></p></li><li><p><span>Build the API image.</span></p></li><li><p><span>Build the separate Blazor image.</span></p></li><li><p><span>Check the Compose configuration.</span></p></li></ul><h3><span>Step 5 — Start the application</span></h3><pre><code><span>docker compose up -d

docker compose ps

docker compose logs --tail 50</span></code></pre><p><span>Check:</span></p><pre><code><span>http://localhost:8080/incidents</span></code></pre><h3><span>Step 6 — Check CI</span></h3><p><span>GitHub Actions:</span></p><p><a href="https://github.com/mittalraghav45/NHSCardiff/actions"><span>https://github.com/mittalraghav45/NHSCardiff/actions</span></a></p><p><span>Azure DevOps:</span></p><p><a href="https://dev.azure.com/nhscardiff-devops/NHSCardiff/_build"><span>https://dev.azure.com/nhscardiff-devops/NHSCardiff/_build</span></a></p><p><span>If necessary, bring the Windows self-hosted agent online.</span></p><h3><span>Step 7 — Resume development</span></h3><ol start="1"><li><p><span>Pull the latest GitHub changes.</span></p></li><li><p><span>Create a feature branch.</span></p></li><li><p><span>Implement one change.</span></p></li><li><p><span>Run tests.</span></p></li><li><p><span>Review the diff.</span></p></li><li><p><span>Push and create a pull request.</span></p></li><li><p><span>Review both CI pipelines.</span></p></li></ol><div><hr></div><h1><span>17. Important Project Notes</span></h1><ol start="1"><li><p><strong><span>Docker is not the CI pipeline.</span></strong><span> Docker packages and runs the application; CI builds and tests code.</span></p></li><li><p><strong><span>Azure Pipelines is not a Docker hosting service.</span></strong><span> A separate computer or cloud service runs deployed containers.</span></p></li><li><p><strong><span>EF Core InMemory is not a persistent database.</span></strong><span> It is used for isolated tests.</span></p></li><li><p><strong><span>SQL Server Docker data is persistent only if the volume is preserved.</span></strong><span> A database backup is still necessary.</span></p></li><li><p><strong><span>This GitHub repository does not include the complete Blazor frontend source.</span></strong><span> Recover that separate project before rebuilding the full application from scratch.</span></p></li><li><p><strong><span>The current pipelines perform CI, not automatic Docker deployment.</span></strong></p></li><li><p><strong><span>The Windows Azure agent must be running for its pipeline jobs to execute.</span></strong></p></li><li><p><strong><span>Do not store genuine healthcare data in this prototype without appropriate security, privacy, governance and compliance work.</span></strong></p></li></ol><div><hr></div><h1><span>18. Reference Links</span></h1><p><strong><span>Project repository:</span></strong><br><a href="https://github.com/mittalraghav45/NHSCardiff"><span>https://github.com/mittalraghav45/NHSCardiff</span></a></p><p><strong><span>GitHub Actions:</span></strong><br><a href="https://github.com/mittalraghav45/NHSCardiff/actions"><span>https://github.com/mittalraghav45/NHSCardiff/actions</span></a></p><p><strong><span>Azure DevOps:</span></strong><br><a href="https://dev.azure.com/nhscardiff-devops"><span>https://dev.azure.com/nhscardiff-devops</span></a></p><p><strong><span>.NET documentation:</span></strong><br><a href="https://learn.microsoft.com/en-us/dotnet/"><span>https://learn.microsoft.com/en-us/dotnet/</span></a></p><p><strong><span>ASP.NET Core documentation:</span></strong><br><a href="https://learn.microsoft.com/en-us/aspnet/core/"><span>https://learn.microsoft.com/en-us/aspnet/core/</span></a></p><p><strong><span>Entity Framework Core:</span></strong><br><a href="https://learn.microsoft.com/en-us/ef/core/"><span>https://learn.microsoft.com/en-us/ef/core/</span></a></p><p><strong><span>Blazor:</span></strong><br><a href="https://learn.microsoft.com/en-us/aspnet/core/blazor/"><span>https://learn.microsoft.com/en-us/aspnet/core/blazor/</span></a></p><p><strong><span>Docker documentation:</span></strong><br><a href="https://docs.docker.com/"><span>https://docs.docker.com/</span></a></p><p><strong><span>Azure Pipelines documentation:</span></strong><br><a href="https://learn.microsoft.com/en-us/azure/devops/pipelines/"><span>https://learn.microsoft.com/en-us/azure/devops/pipelines/</span></a></p><p><strong><span>GitHub Actions documentation:</span></strong><br><a href="https://docs.github.com/en/actions"><span>https://docs.github.com/en/actions</span></a></p><div><hr></div><p><em><span>This Wiki is the project recovery and technical reference. Before future deployments, compare these instructions with the latest source code, runtime versions and pipeline results.</span></em></p></body></html><!--EndFragment-->
</body>
</html># NHSCardiff — Health Protection Incident Tracker

**Project:** NHSCardiff  
**Repository:** https://github.com/mittalraghav45/NHSCardiff  
**Technology:** C# / .NET 10 / Blazor / SQL Server / Docker / CI/CD  
**Development environment:** Windows 10/11, Visual Studio Code, PowerShell  
**Last documented:** October 2026

---

## 1. Project Overview

NHSCardiff is a healthcare incident-tracking prototype demonstrating full-stack .NET development, relational database persistence, containerisation, automated testing and CI pipelines.

The application allows users to create and retrieve health-protection incidents, including their title, location, severity and reporting timestamp.

### Implemented features

- ASP.NET Core MVC and REST API backend.
- Blazor Interactive Server frontend in a separate project.
- SQL Server persistence using Entity Framework Core.
- Incident creation and retrieval.
- Severity validation: Low, Medium, High.
- Three-container Docker Compose environment.
- Persistent SQL Server Docker volume.
- 13 automated xUnit test cases.
- GitHub Actions CI pipeline.
- Azure DevOps CI pipeline configured with a Windows self-hosted agent.

**Important:** The repository primarily contains the backend. The Blazor frontend source is maintained separately. The Docker Compose configuration expects both frontend and backend Docker images to exist.

---

## 2. System Architecture

```text
                      USER
                       |
                  Web Browser
                       |
                       v
              BLAZOR FRONTEND
               Port 8080
                       |
                  HTTP / JSON
                       |
                       v
               ASP.NET CORE API
                 .NET 10
                 Port 8080
                       |
                Entity Framework
                       |
                       v
                  SQL SERVER
                    2022
                       |
                       v
                 DOCKER VOLUME
                health-sql-data
```

### Architecture explanation

**Presentation layer:** Blazor Interactive Server provides the incident management interface and communicates with the backend using `HttpClient`.

**Application layer:** ASP.NET Core processes HTTP requests, validates incident information and interacts with the database.

**Data access layer:** Entity Framework Core maps C# models to relational tables.

**Persistence layer:** SQL Server stores application records permanently. Docker's named volume preserves database files across ordinary container restarts and recreation.

### REST endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/incidents` | Retrieve incidents |
| POST | `/api/incidents` | Create an incident |

A valid incident returns HTTP `201 Created`. An invalid severity returns HTTP `400 Bad Request`.

---

## 3. Complete Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Programming language | C# | Backend and Blazor development |
| Runtime | .NET 10 | Application runtime |
| Backend | ASP.NET Core MVC / Web API | Controllers and REST endpoints |
| Frontend | Blazor Interactive Server | Interactive web interface |
| API communication | HTTP, JSON, HttpClient | Frontend/backend integration |
| ORM | Entity Framework Core 10 | Database access and migrations |
| Database | Microsoft SQL Server 2022 | Persistent relational storage |
| Local development database | SQL Server LocalDB | Windows development |
| Containerisation | Docker | Container images and runtime |
| Multi-container configuration | Docker Compose | Container networking and startup |
| Unit testing | xUnit | C# unit tests |
| API integration testing | WebApplicationFactory | In-process HTTP testing |
| Test database | EF Core InMemory | Isolated test data |
| Source control | Git | Version management |
| Code hosting | GitHub | Source repository |
| CI platform 1 | GitHub Actions | Automated build and tests |
| CI platform 2 | Azure Pipelines | Automated build and tests |
| Azure execution environment | Windows self-hosted agent | Executes pipeline jobs |
| Development editor | Visual Studio Code | Editing and debugging |
| Command line | PowerShell / .NET CLI | Builds, tests and administration |

**Not currently implemented:** Kubernetes, OpenShift, container registry publishing, automatic cloud deployment or production-grade container orchestration.

---

## 4. Repository Structure

```text
NHSCardiff/
│
├── Controllers/
│   ├── IncidentsApiController.cs
│   └── Other MVC controllers
│
├── Models/
│   ├── Incident.cs
│   └── IncidentValidator.cs
│
├── Data/
│   └── ApplicationDbContext.cs
│
├── Migrations/
├── Views/
├── wwwroot/
│
├── WebApplication2.Tests/
│   ├── IncidentsApiTests.cs
│   ├── UnitTest1.cs
│   └── WebApplication2.Tests.csproj
│
├── .github/
│   └── workflows/
│       └── dotnet-ci.yml
│
├── Program.cs
├── WebApplication2.csproj
├── appsettings.json
├── Dockerfile
├── compose.yaml
├── azure-pipelines.yml
├── .gitignore
└── README.md
```

### Other local projects

During initial development, these directories were used:

```text
C:\Users\mitta\source\repos\
│
├── NHSCardiff-CI/
│   └── GitHub-connected backend workspace
│
├── HealthProtectionBlazor/
│   └── Blazor frontend source
│
├── HealthProtectionDocker/
│   └── Original Docker Compose workspace
│
└── WebApplication2/
    └── Original backend development workspace
```

These paths describe the original development machine. On a new computer, the directories may be different.

**Recovery warning:** Cloning `NHSCardiff` alone does not necessarily restore the separate Blazor source project. Back up or separately version-control that project.

---

# 5. Fresh Machine Setup — Install Everything

Use this section when returning to the project after several months or configuring a new Windows machine.

## 5.1 Install Git

Download:

https://git-scm.com/downloads

Install Git for Windows.

Verify:

```powershell
git --version
```

Configure Git identity if required:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
```

Authenticate with GitHub using Git Credential Manager, GitHub CLI or another supported authentication method.

## 5.2 Install Visual Studio Code

Download:

https://code.visualstudio.com/

Recommended extensions:

- C# Dev Kit
- C#
- Docker
- GitHub Actions
- YAML

The .NET SDK must still be installed separately.

## 5.3 Install .NET 10 SDK

Download:

https://dotnet.microsoft.com/download/dotnet/10.0

Install the **SDK**, not just the runtime.

Verify:

```powershell
dotnet --version
dotnet --list-sdks
```

Ensure the installed SDK supports `net10.0`.

The SDK provides the commands needed to restore packages, build projects, run applications and execute tests.

## 5.4 Install Docker Desktop

Download:

https://www.docker.com/products/docker-desktop/

Requirements:

- Supported Windows installation.
- WSL 2 or another supported Docker Desktop backend.
- Docker Desktop running with **Linux containers** enabled.

Check installation:

```powershell
docker --version
docker compose version
docker info
```

Docker Desktop must be running before executing container commands.

Verify that the Linux container engine is available.

## 5.5 SQL Server and LocalDB

There are two database configurations:

**Option A — Docker SQL Server (recommended for the complete application)**

The Compose configuration uses:

```text
mcr.microsoft.com/mssql/server:2022-latest
```

SQL Server runs inside Docker. A separate SQL Server installation on Windows is unnecessary for this setup.

**Option B — Windows SQL Server LocalDB**

The repository's `appsettings.json` uses:

```text
(localdb)\MSSQLLocalDB
```

LocalDB is optional and useful for developing the backend outside Docker.

Install SQL Server Express LocalDB if you intend to use this connection string. LocalDB is not available on Linux.

To manage SQL Server visually, optionally install SQL Server Management Studio or another compatible SQL client.

## 5.6 Install Entity Framework CLI

From PowerShell:

```powershell
dotnet tool install --global dotnet-ef --version 10.*
```

If already installed:

```powershell
dotnet tool update --global dotnet-ef --version 10.*
```

Verify:

```powershell
dotnet ef --version
```

EF Core packages used by the project are restored from the `.csproj` files; they do not need to be installed individually into Windows.

## 5.7 Azure DevOps prerequisites

Azure DevOps is optional for running the application locally.

To reproduce the Azure CI setup:

- Create or access an Azure DevOps organisation.
- Create a project.
- Connect the GitHub repository.
- Install a compatible Windows Azure Pipelines agent.
- Ensure the agent is registered and online.

Existing setup:

```text
Organisation: nhscardiff-devops
Project: NHSCardiff
Agent pool: NHSCardiff-Windows
Agent name: NHSCardiff-Windows
Original agent directory: C:\azagent
```

Agent software is downloaded through Azure DevOps → Organisation settings → Agent pools → New agent.

Do not reuse expired registration tokens or store tokens in GitHub.

---

# 6. Clone and Restore the Project

## 6.1 Clone GitHub repository

Open PowerShell:

```powershell
cd $HOME

git clone https://github.com/mittalraghav45/NHSCardiff.git

cd NHSCardiff
```

Check the branch and working directory:

```powershell
git status
git branch
git remote -v
```

Expected branch:

```text
main
```

## 6.2 Restore NuGet dependencies

Run:

```powershell
dotnet restore .\WebApplication2.csproj
dotnet restore .\WebApplication2.Tests\WebApplication2.Tests.csproj
```

## 6.3 Build the backend

```powershell
dotnet build .\WebApplication2.csproj
```

## 6.4 Run automated tests

```powershell
dotnet test .\WebApplication2.Tests\WebApplication2.Tests.csproj
```

Expected baseline:

```text
Total tests: 13
Failed: 0
Passed: 13
```

The repository contains 10 unit test cases and three API integration tests.

If test counts change in future commits, refer to the latest repository and CI results rather than assuming that 13 is still current.

---

# 7. Database Configuration

## 7.1 LocalDB development

`appsettings.json` contains the local development connection:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=HealthProtectionDB;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True"
  }
}
```

For development outside Docker, ensure LocalDB exists and is running.

Inspect migration files:

```powershell
Get-ChildItem .\Migrations
```

Apply existing migrations to the configured database if required:

```powershell
dotnet ef database update
```

Do not create new migrations unless the database model has actually changed.

## 7.2 Docker SQL Server configuration

The Docker database uses:

```text
Host: sql
Port: 1433
Database: HealthProtectionDB
User: sa
```

The password comes from the `SQL_PASSWORD` environment variable.

The API connects using the Docker internal service name `sql`.

On Windows, the SQL Server port is published to localhost only.

For a new deployment, verify that the database schema exists and apply the repository's existing EF Core migrations against the intended Docker SQL Server instance before depending on the application.

**Never run migrations blindly against a production database.**

---

# 8. Docker — Building and Running the Application

## 8.1 Docker services

The Compose file defines three services:

| Service | Image | Purpose |
|---|---|---|
| blazor | `health-protection-blazor` | Frontend |
| api | `health-protection-api` | ASP.NET Core REST API |
| sql | `mcr.microsoft.com/mssql/server:2022-latest` | SQL database |

### Networking

The services communicate over:

```text
health-network
```

The frontend calls the backend through:

```text
http://api:8080/
```

This address works inside the Docker Compose network.

## 8.2 Create a SQL password

For a new local environment, generate a strong SQL Server SA password meeting SQL Server complexity requirements.

In PowerShell:

```powershell
$env:SQL_PASSWORD = Read-Host "Enter SQL Server SA password"
```

Enter the password locally.

Do not paste the real password into code, documentation, terminal screenshots or GitHub.

The environment variable applies to the current PowerShell session.

**Important:** If you are restoring an existing SQL Server volume, use the database's existing SA password rather than assuming a newly supplied password will reset it.

## 8.3 Create the persistent volume

The repository declares an external Docker volume.

For a fresh installation:

```powershell
docker volume create health-sql-data
```

Verify:

```powershell
docker volume ls
```

The volume contains SQL Server database files and must be preserved.

Creating an empty volume does not restore previous database records. Existing data requires the original volume or a database backup.

## 8.4 Build the API Docker image

From the NHSCardiff repository root:

```powershell
docker build -t health-protection-api .
```

The backend Dockerfile uses a multistage .NET 10 build:

```text
.NET SDK image
     |
 dotnet publish
     |
ASP.NET Core runtime image
     |
WebApplication2.dll
```

The image is configured to listen on port 8080.

## 8.5 Build the Blazor image

The frontend's source code is held separately under `HealthProtectionBlazor`.

Restore that source project before building the image.

If the frontend project contains its original working Dockerfile:

```powershell
cd "PATH_TO_HEALTHPROTECTIONBLAZOR"

docker build -t health-protection-blazor .
```

Replace the placeholder with the actual frontend folder.

**Important:** The current NHSCardiff repository does not contain the full Blazor frontend source or its Dockerfile. If that Dockerfile was not preserved, it must be recreated and verified before this command can work.

Check images:

```powershell
docker images
```

Expected application image names:

```text
health-protection-api
health-protection-blazor
```

## 8.6 Start Docker Compose

Return to the NHSCardiff folder containing `compose.yaml`.

First, validate the configuration:

```powershell
docker compose config --quiet
```

Start services:

```powershell
docker compose up -d
```

Check:

```powershell
docker compose ps
```

Expected services:

```text
blazor
api
sql
```

The frontend and API depend on the database services, but `depends_on` alone does not guarantee that SQL Server is fully ready or that migrations have completed.

Wait for database readiness and check the logs.

## 8.7 Application URLs

| Component | Address |
|---|---|
| Blazor frontend | http://localhost:8080/ |
| Incident dashboard | http://localhost:8080/incidents |
| API | http://localhost:5104/api/incidents |
| SQL Server | localhost:1433 |

The API and SQL ports are bound to localhost in the current Compose configuration.

## 8.8 Inspect logs

```powershell
docker compose logs api --tail 50
docker compose logs blazor --tail 50
docker compose logs sql --tail 50
```

For live output:

```powershell
docker compose logs -f
```

## 8.9 Stop containers safely

```powershell
docker compose down
```

This removes the Compose containers and network, but the external SQL Server data volume remains.

To restart:

```powershell
docker compose up -d
```

**Do not delete `health-sql-data` unless you intentionally want to delete the stored database files and have a suitable backup.**

---

# 9. Automated Testing

## 9.1 Testing framework

The application uses:

- xUnit
- Microsoft.NET.Test.Sdk
- Microsoft.AspNetCore.Mvc.Testing
- WebApplicationFactory
- EF Core InMemory

Test files:

```text
WebApplication2.Tests/
├── UnitTest1.cs
└── IncidentsApiTests.cs
```

## 9.2 Unit tests

Unit tests cover:

- Incident title storage.
- Severity property storage.
- Valid severity values.
- Invalid severity values.

## 9.3 API integration tests

Integration tests cover:

**Invalid incident creation**

```text
POST /api/incidents
Severity: Critical
Expected: HTTP 400
```

**Valid incident creation**

```text
POST /api/incidents
Severity: High
Expected: HTTP 201
```

**Create and retrieve incident**

```text
POST /api/incidents
       |
InMemory database
       |
GET /api/incidents
       |
Verify retrieved incident
```

## 9.4 Why EF Core InMemory is used

Each integration test creates its own isolated database.

This prevents test data from interfering with other tests.

The data survives between requests within the same test host but is not stored permanently.

These tests do not validate SQL Server constraints, SQL Server migrations or full database durability.

## 9.5 Run tests manually

```powershell
dotnet test .\WebApplication2.Tests\WebApplication2.Tests.csproj
```

Run in Release mode:

```powershell
dotnet test .\WebApplication2.Tests\WebApplication2.Tests.csproj --configuration Release
```

Run one test:

```powershell
dotnet test .\WebApplication2.Tests\WebApplication2.Tests.csproj --filter "FullyQualifiedName~CreateIncident_ThenGetIncidents_ReturnsSavedIncident"
```

---

# 10. GitHub Actions CI Pipeline

Configuration:

```text
.github/workflows/dotnet-ci.yml
```

### Trigger events

- Push to `main`.
- Pull request targeting `main`.
- Manual workflow dispatch.

### Pipeline execution

```text
GitHub push
    |
Ubuntu runner
    |
Install .NET 10
    |
Restore NuGet
    |
Build Release
    |
Run xUnit tests
    |
Pass / Fail
```

### View results

https://github.com/mittalraghav45/NHSCardiff/actions

Open the latest workflow run and select the build-and-test job.

### Important limitation

The current GitHub workflow does not build Docker images, publish images to a registry or deploy containers.

It is a CI workflow, not an end-to-end deployment pipeline.

---

# 11. Azure DevOps Pipeline

## 11.1 Azure configuration

Original organisation:

```text
nhscardiff-devops
```

Project:

```text
NHSCardiff
```

Azure DevOps:

https://dev.azure.com/nhscardiff-devops

Configuration file:

```text
azure-pipelines.yml
```

## 11.2 Self-hosted agent

Pool:

```text
NHSCardiff-Windows
```

Agent:

```text
NHSCardiff-Windows
```

Original local folder:

```text
C:\azagent
```

The agent was registered on Windows and initially run interactively.

The original attempted Windows service installation required administrator permissions and was not completed during that step.

Therefore, do not assume the agent is installed as a Windows service.

## 11.3 Start the agent manually

On the original Windows machine:

```powershell
cd C:\azagent
.\run.cmd
```

Expected message:

```text
Listening for Jobs
```

Keep the terminal open while running interactively.

On a new computer, reinstall and register a compatible agent through Azure DevOps. Do not assume that copying the old `C:\azagent` folder is sufficient.

## 11.4 Azure pipeline stages

```text
GitHub main branch
      |
Azure Pipelines
      |
NHSCardiff-Windows
      |
Install .NET 10
      |
Restore dependencies
      |
Build Release
      |
Run xUnit tests
```

The Windows machine must be online and the agent connected.

Azure Pipelines does not permanently host the application.

## 11.5 View Azure logs

Open:

https://dev.azure.com/nhscardiff-devops/NHSCardiff/_build

Select:

```text
Pipelines
  → Latest run
  → Job
  → Individual step
```

Check the restore, build and test output.

A queued pipeline may indicate that the Windows agent is offline, busy or awaiting permissions.

---

# 12. Git Workflow — Updating the Project

## Pull latest changes

```powershell
git checkout main
git pull origin main
```

## Create a feature branch

```powershell
git checkout -b feature/my-change
```

Edit code and run tests:

```powershell
dotnet test .\WebApplication2.Tests\WebApplication2.Tests.csproj
```

Review changes:

```powershell
git status
git diff
```

Stage intended files:

```powershell
git add .
```

Before committing, check that no credentials, secrets, database backups or build outputs are staged.

Commit:

```powershell
git commit -m "feat: describe the change"
```

Push:

```powershell
git push -u origin feature/my-change
```

Create a pull request on GitHub.

The GitHub Actions pipeline should run against the pull request. An Azure pipeline may also run, depending on the repository integration and configured triggers.

Merge only after reviewing changes and CI results.

### Direct main branch updates

For permitted changes:

```powershell
git checkout main
git pull origin main
git add .
git commit -m "docs: update documentation"
git push origin main
```

Prefer pull requests for application code changes.

---

# 13. Troubleshooting

| Problem | Likely cause | Recommended action |
|---|---|---|
| `dotnet` not recognised | .NET SDK missing or PATH issue | Install SDK, reopen terminal |
| Build cannot find project | Incorrect project reference | Check `.csproj` paths |
| Duplicate assembly attributes | Duplicate source compilation | Inspect `bin`, `obj` and project exclusions |
| SQL connection failure | Database offline or connection misconfigured | Check SQL logs and connection string |
| Blazor cannot reach API | Backend unavailable or incorrect API URL | Verify Docker networking and API logs |
| Docker image missing | Image not built or loaded | Build image with expected tag |
| External volume not found | `health-sql-data` missing | Create or restore the volume |
| HTTP 500 in API test | Conflicting EF database providers | Verify test service registration |
| POST succeeds but GET returns nothing in test | Different test database instances | Reuse one database name per test factory |
| Azure pipeline waiting | Agent offline, busy or permissions issue | Inspect pool, agent and pipeline run |
| Azure agent service installation fails | Administrator permissions required | Use interactive agent or install service correctly |
| GitHub Actions failure | Restore, build or test error | Inspect workflow logs |
| Frontend image cannot be built | Frontend source or Dockerfile unavailable | Restore separate Blazor project |

### Useful diagnostic commands

```powershell
dotnet --info

git status

docker info

docker compose ps

docker compose logs api --tail 100

docker compose logs sql --tail 100

dotnet test .\WebApplication2.Tests\WebApplication2.Tests.csproj
```

---

# 14. Security and Data Protection

This is a development prototype, not an approved production healthcare system.

Follow these rules:

- Never commit credentials or personal access tokens.
- Keep SQL Server passwords in environment variables or a dedicated secrets mechanism.
- Avoid using real patient or sensitive health records during development.
- Do not expose SQL Server directly to the public internet.
- Use HTTPS for deployed applications.
- Apply access control and authentication before real-world use.
- Separate development, test and production databases.
- Back up persistent SQL Server data.
- Review migrations before applying them.
- Use SQL Server editions and licences appropriate for the deployment environment.
- Never delete database volumes as part of routine CI builds.

SQL Server Developer edition is intended for development and testing, not production workloads.

---

# 15. Project Status and Roadmap

## Completed

- [x] ASP.NET Core backend.
- [x] Blazor frontend prototype.
- [x] Incident REST endpoints.
- [x] EF Core database integration.
- [x] SQL Server Docker container.
- [x] Docker Compose application.
- [x] Persistent SQL Server volume.
- [x] 13 local automated test cases.
- [x] GitHub Actions build-and-test workflow.
- [x] Azure DevOps pipeline configuration.
- [x] Windows self-hosted Azure agent registration.
- [x] Project README documentation.

## Remaining or requiring verification

- [ ] Verify current Azure pipeline result after any new code changes.
- [ ] Ensure Blazor frontend source is stored in a durable Git repository.
- [ ] Automate Docker image builds in CI.
- [ ] Publish versioned Docker images to a container registry.
- [ ] Add SQL Server-backed integration testing.
- [ ] Introduce application health checks.
- [ ] Configure automated deployment to a persistent host.
- [ ] Add application authentication and authorisation.
- [ ] Implement reliable database backup and restore.
- [ ] Configure monitoring, logs and alerts.
- [ ] Implement deployment rollback.

---

# 16. Three-Month Recovery Checklist

**Use this section when returning to the project after an extended break.**

### Step 1 — Restore your development environment

- Install Git.
- Install Visual Studio Code.
- Install .NET 10 SDK.
- Install Docker Desktop.
- Install EF Core CLI if needed.
- Verify access to GitHub and Azure DevOps.

### Step 2 — Restore source code

```powershell
git clone https://github.com/mittalraghav45/NHSCardiff.git
cd NHSCardiff
git status
```

Also retrieve the separately maintained Blazor frontend source.

### Step 3 — Check the project compiles

```powershell
dotnet restore .\WebApplication2.Tests\WebApplication2.Tests.csproj

dotnet build .\WebApplication2.Tests\WebApplication2.Tests.csproj

dotnet test .\WebApplication2.Tests\WebApplication2.Tests.csproj
```

### Step 4 — Restore Docker prerequisites

- Start Docker Desktop.
- Restore or create `health-sql-data`.
- Restore database backup if needed.
- Set the correct `SQL_PASSWORD`.
- Build the API image.
- Build the separate Blazor image.
- Check the Compose configuration.

### Step 5 — Start the application

```powershell
docker compose up -d

docker compose ps

docker compose logs --tail 50
```

Check:

```text
http://localhost:8080/incidents
```

### Step 6 — Check CI

GitHub Actions:

https://github.com/mittalraghav45/NHSCardiff/actions

Azure DevOps:

https://dev.azure.com/nhscardiff-devops/NHSCardiff/_build

If necessary, bring the Windows self-hosted agent online.

### Step 7 — Resume development

1. Pull the latest GitHub changes.
2. Create a feature branch.
3. Implement one change.
4. Run tests.
5. Review the diff.
6. Push and create a pull request.
7. Review both CI pipelines.

---

# 17. Important Project Notes

1. **Docker is not the CI pipeline.** Docker packages and runs the application; CI builds and tests code.
2. **Azure Pipelines is not a Docker hosting service.** A separate computer or cloud service runs deployed containers.
3. **EF Core InMemory is not a persistent database.** It is used for isolated tests.
4. **SQL Server Docker data is persistent only if the volume is preserved.** A database backup is still necessary.
5. **This GitHub repository does not include the complete Blazor frontend source.** Recover that separate project before rebuilding the full application from scratch.
6. **The current pipelines perform CI, not automatic Docker deployment.**
7. **The Windows Azure agent must be running for its pipeline jobs to execute.**
8. **Do not store genuine healthcare data in this prototype without appropriate security, privacy, governance and compliance work.**

---

# 18. Reference Links

**Project repository:**  
https://github.com/mittalraghav45/NHSCardiff

**GitHub Actions:**  
https://github.com/mittalraghav45/NHSCardiff/actions

**Azure DevOps:**  
https://dev.azure.com/nhscardiff-devops

**.NET documentation:**  
https://learn.microsoft.com/en-us/dotnet/

**ASP.NET Core documentation:**  
https://learn.microsoft.com/en-us/aspnet/core/

**Entity Framework Core:**  
https://learn.microsoft.com/en-us/ef/core/

**Blazor:**  
https://learn.microsoft.com/en-us/aspnet/core/blazor/

**Docker documentation:**  
https://docs.docker.com/

**Azure Pipelines documentation:**  
https://learn.microsoft.com/en-us/azure/devops/pipelines/

**GitHub Actions documentation:**  
https://docs.github.com/en/actions

---

*This Wiki is the project recovery and technical reference. Before future deployments, compare these instructions with the latest source code, runtime versions and pipeline results.*