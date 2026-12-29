# VarsityTrade — Architecture Overview

## 1. Purpose

This document describes the current application structure and the responsibilities of its main projects.

VarsityTrade is implemented as a multi-project .NET solution with a separate ASP.NET MVC web application and ASP.NET Core Web API.

## 2. Projects

### VarsityTrade.API

Responsible for exposing HTTP endpoints and handling API requests.

Current responsibilities include:

- API controllers.
- Authentication configuration.
- Authorization middleware integration.
- Swagger/OpenAPI configuration.
- Application service registration.
- Database startup and seeding.

### VarsityTrade.Application

Contains application services responsible for marketplace operations and business functionality.

Examples include:

- Authentication services.
- Listing services.
- Seller profile services.
- Messaging services.
- Offer services.
- Transaction services.
- Review services.
- Notification services.
- Administrative services.

### VarsityTrade.Core

Contains core application definitions, including:

- Entities.
- Data transfer objects.
- Interfaces.

### VarsityTrade.Infrastructure

Responsible for database-related infrastructure.

This includes:

- Entity Framework Core DbContext.
- SQL Server integration.
- Database migrations.
- Database seeding.

### VarsityTrade Web Application

The MVC application provides the web interface.

Its responsibilities include:

- MVC controllers.
- Razor views.
- View models.
- API communication through the registered ApiService.
- Session and cookie authentication integration.
- Static frontend resources.

## 3. Request Flow

A typical web request follows this general flow:

1. A user interacts with a Razor view.
2. The MVC controller receives the request.
3. The MVC application uses its API service to communicate with the backend.
4. The API controller receives the HTTP request.
5. The appropriate application service processes the operation.
6. Infrastructure components access SQL Server when required.
7. The API returns a response.
8. The MVC application processes the response and renders the appropriate view.

## 4. Authentication

The API uses ASP.NET Identity for account management and JWT Bearer authentication for protected API endpoints.

The MVC application has a cookie authentication scheme and uses server-side session functionality.

The API and MVC authentication mechanisms must be integrated correctly for protected user workflows.

## 5. Database

Entity Framework Core is used for relational data access.

Database migrations are stored in the Infrastructure project.

The API startup process applies pending migrations and invokes the database seeder.

## 6. Architecture Considerations

The current solution separates API, application, core, infrastructure, and web responsibilities.

The current project references should be reviewed as the architecture evolves. In particular, the Application project currently references Infrastructure. This should be considered before describing the solution as strict Clean Architecture.

## 7. Development Priorities

- Complete middleware implementation.
- Complete frontend implementation.
- Improve frontend/API integration.
- Add automated tests.
- Verify authentication and authorization across complete workflows.
- Improve logging and error handling.
