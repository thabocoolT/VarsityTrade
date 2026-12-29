<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,45:312E81,100:0891B2&height=220&section=header&text=VARSITY%20TRADE&fontSize=42&fontColor=FFFFFF&fontAlignY=38&desc=A%20University-Based%20Student%20Marketplace&descAlignY=60&descSize=17" width="100%" alt="Varsity Trade" />

### Connecting university communities through a dedicated student marketplace.

[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-Backend-239120?logo=csharp&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/csharp/)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-512BD4?logo=dotnet&logoColor=white)](https://learn.microsoft.com/en-us/aspnet/core/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-CC2927?logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/en-us/sql-server)
[![Entity Framework Core](https://img.shields.io/badge/Entity%20Framework-Core-512BD4)](https://learn.microsoft.com/en-us/ef/core/)
[![Status](https://img.shields.io/badge/Project-Active%20Development-orange)](https://github.com/thabocoolT/VarsityTrade)

<br/>

<a href="#overview">Overview</a> ·
<a href="#the-problem">The Problem</a> ·
<a href="#features">Features</a> ·
<a href="#architecture">Architecture</a> ·
<a href="#technology-stack">Technology</a> ·
<a href="#project-status">Progress</a> ·
<a href="#setup">Setup</a>

</div>

---

## Overview

Varsity Trade is a full-stack student marketplace application designed to help students buy, sell, and trade products within their own university communities.

The platform aims to create a more focused marketplace experience by connecting students through their registered universities, allowing them to discover products, communicate with sellers, negotiate offers, and manage transactions within a university-based environment.

This project is being developed using C#, ASP.NET Core, Entity Framework Core, and SQL Server, with a separate MVC web application consuming the backend API.

The goal is to build a practical software product while applying software engineering principles across backend development, database design, authentication, application architecture, and frontend integration.

## The Problem

University students regularly need affordable products such as:

- Textbooks and academic materials.
- Laptops, phones, and electronics.
- Furniture and accommodation essentials.
- Clothing and personal items.
- Other products relevant to student life.

However, finding buyers and sellers within the same university community can be difficult when students rely on general marketplaces and unrelated social media groups.

These platforms are not necessarily designed around university membership or student-specific interactions.

### The Proposed Solution

Varsity Trade provides a dedicated marketplace where students can interact within their university community.

The university-based approach is intended to make marketplace discovery more relevant while supporting structured interactions between buyers and sellers.

## Key Features

The backend implementation includes functionality for the following areas:

### Marketplace

- University-based listing access.
- Product listings and categories.
- Listing conditions and statuses.
- Seller profiles.
- Listing management.

### Buyer and Seller Interactions

- Buyer and seller functionality.
- In-app messaging and conversations.
- Cash offers and trade offers.
- Transaction management.
- Reviews associated with transactions.
- Notifications.

### Authentication and Administration

- ASP.NET Identity integration.
- JWT authentication.
- Refresh-token support.
- Administrative management functionality.
- Listing moderation and reports.
- Hero banner management.
- Platform settings.

> The backend implementation is complete and working. Middleware and frontend integration are currently in progress. The presence of a backend feature does not automatically mean its complete user-facing workflow has been verified.

## Project Screenshots

Application screenshots will be added as the frontend reaches stable, demonstrable stages.

<!--
Save actual screenshots in docs/screenshots/.

Suggested images:

![Marketplace Browse](docs/screenshots/marketplace-browse.png)
![Listing Details](docs/screenshots/listing-details.png)
![Seller Dashboard](docs/screenshots/seller-dashboard.png)
![Admin Dashboard](docs/screenshots/admin-dashboard.png)
-->

_Screenshots and a feature demonstration will be added as the interface is completed._

## Technology Stack

| Technology            | Responsibility                            |
| --------------------- | ----------------------------------------- |
| C#                    | Main programming language                 |
| .NET 10               | Application platform                      |
| ASP.NET Core Web API  | Backend API and HTTP endpoints            |
| ASP.NET MVC / Razor   | Web application and user interface        |
| Entity Framework Core | Object-relational mapping and data access |
| SQL Server            | Relational database                       |
| ASP.NET Identity      | User and account management               |
| JWT                   | API authentication                        |
| Refresh Tokens        | Token renewal functionality               |
| AutoMapper            | Object mapping                            |
| Swagger / OpenAPI     | API documentation                         |
| Postman               | API testing                               |
| Git / GitHub          | Version control                           |

## Architecture

The solution is divided into separate projects to organise application responsibilities.

### Solution Structure

```text
VarsityTrade/
│
├── VarsityTrade.API/
│   ├── Controllers/
│   ├── Middleware/
│   ├── Extensions/
│   └── Program.cs
│
├── VarsityTrade.Application/
│   ├── Services/
│   └── Application logic
│
├── VarsityTrade.Core/
│   ├── DTOs/
│   ├── Entities/
│   └── Interfaces/
│
├── VarsityTrade.Infrastructure/
│   ├── Data/
│   └── Migrations/
│
├── VarsityTrade/
│   ├── Controllers/
│   ├── Models/
│   ├── Services/
│   ├── Views/
│   └── wwwroot/
│
├── VarsityTrade.slnx
└── README.md
```

### Application Communication

```mermaid
flowchart TD
    U[Student / Administrator]

    subgraph Web["MVC Web Application"]
        UI[Razor Views and UI]
        WC[MVC Controllers]
        AS[ApiService / HTTP Client]
    end

    subgraph Backend["ASP.NET Core Web API"]
        AC[API Controllers]
        APP[Application Services]
        CORE[Core Models and Interfaces]
        INF[Infrastructure and Data Access]
    end

    DB[(SQL Server)]

    U --> UI
    UI --> WC
    WC --> AS
    AS -->|HTTP Requests| AC
    AC --> APP
    AC --> INF
    APP --> CORE
    APP --> INF
    INF --> DB
```

The MVC application communicates with the API through HTTP requests. The API handles backend operations and works with the application and infrastructure components to process requests and access the database.

The project uses separate application and infrastructure projects, with the Core project containing domain-level entities, DTOs, and interfaces.

For a more detailed explanation, see [Architecture Documentation](docs/architecture/architecture.md).

## Database Design

SQL Server is used as the main relational database.

Entity Framework Core manages database access and migrations.

The database supports the main marketplace domains, including:

- User and identity management.
- Universities and locations.
- Seller profiles.
- Categories and listing conditions.
- Listings and listing images.
- Saved listings.
- Conversations and messages.
- Offers and offer items.
- Transactions and reviews.
- Notifications.
- Reports and administrative activity.
- Hero banners and system settings.
- Refresh tokens.

For additional details, see [Database Design](docs/database/database-design.md).

## Engineering and Development Focus

Building Varsity Trade involves more than creating endpoints and screens.

The project has required practical work in:

- Designing a multi-project .NET solution.
- Developing REST API endpoints.
- Implementing application services.
- Working with Entity Framework Core and SQL Server.
- Managing user authentication and JWT tokens.
- Handling university-based access rules.
- Structuring data using entities and DTOs.
- Integrating an MVC frontend with a separate API.
- Debugging backend and frontend integration issues.
- Improving application security and error handling.

## Project Status

<details open>
<summary><strong>Current development progress</strong></summary>

| Component                              | Status               |
| -------------------------------------- | -------------------- |
| Backend implementation                 | Complete and working |
| Database and EF Core integration       | Implemented          |
| REST API                               | Implemented          |
| Authentication and token functionality | Implemented          |
| Middleware work                        | In progress          |
| MVC frontend                           | In progress          |
| Frontend-to-backend integration        | In progress          |
| Automated test suite                   | Not yet established  |
| End-to-end verification                | Pending              |

</details>

The project remains under active development. Features will continue to be refined as middleware, frontend integration, testing, and end-to-end validation progress.

## Local Setup

### Prerequisites

- .NET 10 SDK.
- SQL Server or SQL Server Express.
- Visual Studio or Visual Studio Code.
- Git.

### 1. Clone the repository

```bash
git clone https://github.com/thabocoolT/VarsityTrade.git
cd VarsityTrade
```

### 2. Configure API secrets

The API requires a SQL Server connection string and a JWT signing key.

Configure them locally using .NET User Secrets:

```powershell
dotnet user-secrets --project VarsityTrade.API set "ConnectionStrings:DefaultConnection" "<your-connection-string>"

dotnet user-secrets --project VarsityTrade.API set "JwtSettings:SecretKey" "<your-new-random-secret>"
```

Do not commit actual credentials or signing keys.

### 3. Configure the MVC API address

Check:

`VarsityTrade/appsettings.json`

Make sure `ApiSettings:BaseUrl` points to the HTTPS address used by your locally running API.

### 4. Restore dependencies

```bash
dotnet restore VarsityTrade.slnx
```

### 5. Run the API

```bash
dotnet run --project VarsityTrade.API
```

### 6. Run the MVC application

Open another terminal:

```bash
dotnet run --project VarsityTrade/VarsityTrade.Web.csproj
```

The API startup code applies pending EF Core migrations and runs the database seeder. Make sure the configured SQL Server instance is available before starting the API.

## Testing and Reliability

The backend has been developed and tested during implementation. The repository still needs a dedicated automated test project and a repeatable end-to-end test suite.

The testing strategy will cover:

- API endpoint behaviour.
- Authentication and authorization.
- University-based listing access.
- Listing creation and management.
- Buyer and seller interactions.
- Database operations.
- MVC-to-API integration.
- Error handling and invalid requests.

See [Testing Strategy](docs/testing/testing-strategy.md).

## Future Development

The next development priorities include:

- Completing middleware work.
- Completing frontend implementation.
- Connecting frontend workflows to backend functionality.
- Improving validation and error handling.
- Adding automated unit and integration tests.
- Performing complete buyer, seller, guest, and admin workflow testing.
- Capturing screenshots and recording a feature demonstration.
- Exploring a future mobile application.

## About the Developer

Varsity Trade is a personal software development project created by **Thabo Prince Motau**.

The project provides practical experience in backend engineering, API development, relational database design, authentication, and full-stack application development.

The intention is to build a working product while strengthening the ability to design, implement, debug, and maintain real software systems.

---

<div align="center">

**Built with C#, ASP.NET Core, and SQL Server.**

[View Repository](https://github.com/thabocoolT/VarsityTrade)

</div>
