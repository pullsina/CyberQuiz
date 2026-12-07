# CyberQuiz

![.NET](https://img.shields.io/badge/.NET-10-512BD4)
![C#](https://img.shields.io/badge/C%23-Language-68217A)
![Blazor](https://img.shields.io/badge/Blazor-Server-512BD4)
![EF Core](https://img.shields.io/badge/EF_Core-10-6942BA)
![SQL Server](https://img.shields.io/badge/SQL_Server-Database-CC2927)
![Ollama](https://img.shields.io/badge/Ollama-Phi--3-black)
![xUnit](https://img.shields.io/badge/xUnit-Testing-green)

An AI-assisted cybersecurity learning application built with C#, .NET 10, Blazor and ASP.NET Core Web API.

CyberQuiz combines interactive quizzes, progress tracking and contextual AI explanations to help users develop their cybersecurity knowledge.

## Project overview

CyberQuiz was developed collaboratively by three .NET development students at Newton, Sweden, as a final assignment for the OPF course in spring 2026.

The application covers four areas:

- Basic Cybersecurity
- Network & Web Security
- Identity & Access Management
- System & Device Security

Each area contains subcategories with multiple-choice questions, allowing users to practise specific topics and review their results.

## Features

- **Interactive quizzes** organised into categories and subcategories.
- **Answer review** with explanations to support learning.
- **Progress tracking** with results and completion status.
- **User accounts** with registration and cookie-based authentication.
- **AI chat** for cybersecurity questions.
- **Contextual quiz assistance** based on question and answer details.
- **AI coach** providing feedback and study recommendations based on quiz performance.

AI features use a locally running Ollama instance with the `phi3` model.

## Screenshots

### Categories

![Cybersecurity categories](docs/screenshots/Category.png)

### Interactive quiz

![Interactive quiz](docs/screenshots/Quiz.png)

### Contextual AI assistance

![AI quiz assistance](docs/screenshots/Ai_Quiz_Help.png)

### Statistics and results

![Statistics and results](docs/screenshots/Statistics1.png)

### AI Chat

![Cybersecurity conversation in AI Chat](docs/screenshots/Ai_Chat.png)

### AI Review

![Performance summary and coach feedback](docs/screenshots/Ai_Review.png)

## Tech stack

| Area | Technologies |
|---|---|
| Frontend | Blazor with Interactive Server rendering |
| Backend | C#, .NET 10, ASP.NET Core Web API |
| Database | SQL Server, Entity Framework Core |
| Authentication | ASP.NET Core Identity, authentication cookies |
| AI | Ollama, Phi-3 |
| API documentation | Swagger / Swashbuckle |
| Testing | xUnit, Moq |
| Version control | Git, GitHub |

## Architecture

The solution is organised into projects with separate responsibilities:

| Project | Responsibility |
|---|---|
| `CyberQuiz.UI` | Blazor interface, UI state and API communication |
| `CyberQuiz.API` | HTTP endpoints, authentication setup and exception middleware |
| `CyberQuiz.Application` | Quiz logic, progress calculations, user profile services and AI integration |
| `CyberQuiz.Infrastructure` | EF Core database context, entities, repositories, migrations and seed data |
| `CyberQuiz.Shared` | DTOs and shared contracts |
| `CyberQuiz.Tests` | Unit tests for application logic |

```mermaid
flowchart TD
    UI["CyberQuiz.UI — Blazor"] -->|HTTP / REST| API["CyberQuiz.API"]
    API -->|Application services| APP["CyberQuiz.Application"]
    APP -->|Repositories| INFRA["CyberQuiz.Infrastructure"]
    INFRA -->|EF Core| DB[("SQL Server")]
    APP -->|AI integration| AI["Ollama / Phi-3"]
    UI -.->|Shared contracts| SHARED["CyberQuiz.Shared"]
    API -.-> SHARED
    APP -.-> SHARED
    TEST["CyberQuiz.Tests"] -.->|Unit tests| APP
```

The diagram shows component interactions and shared contracts. The UI communicates with the API through an HTTP client. Application services coordinate quiz behaviour and access stored data through repositories. Repository interfaces currently reside in the Infrastructure project.

The API and UI share Data Protection keys so they can use the same authentication cookie.

## Database design

The diagram shows the core quiz entities and their relationships, based on the EF Core model in `ApplicationDbContext`. `ApplicationUser` is stored in Identity's `AspNetUsers` table; other Identity tables and nonessential fields are omitted for readability. Each child belongs to exactly one parent, while a parent can have zero or more children.

```mermaid
erDiagram
    Category ||--o{ SubCategory : contains
    SubCategory ||--o{ Question : contains
    Question ||--o{ AnswerOption : offers
    ApplicationUser ||--o{ UserResult : records
    Question ||--o{ UserResult : answered_in
    SubCategory ||--o{ UserResult : groups
    AnswerOption ||--o{ UserResult : selected_in

    Category {
        int Id PK
        string Name
    }
    SubCategory {
        int Id PK
        int CategoryId FK
        string Name
        int OrderIndex "nullable"
    }
    Question {
        int Id PK
        int SubCategoryId FK
        string Text
        string Explanation "nullable"
        int OrderIndex
    }
    AnswerOption {
        int Id PK
        int QuestionId FK
        string Text
        bool IsCorrect
    }
    ApplicationUser {
        string Id PK
        string UserName
        datetime CreatedAt
    }
    UserResult {
        int Id PK
        string UserId FK
        int QuestionId FK
        int SubCategoryId FK
        int SelectedAnswerOptionId FK
        bool IsCorrect
        int AttemptNumber "nullable"
        datetime AnsweredAtUtc
    }
```

Key database decisions I worked with:

- **Ordering and uniqueness:** composite unique indexes on `(CategoryId, OrderIndex)` for subcategories and `(SubCategoryId, OrderIndex)` for questions prevent duplicate order positions within their respective groups. Subcategory order is nullable.
- **Result tracking:** each `UserResult` stores the selected answer, correctness and timestamp. Its direct `SubCategoryId` relationship and indexes on `UserId` and `(UserId, SubCategoryId)` support progress queries.
- **Delete behaviour:** quiz content uses `Cascade` along the category-to-answer hierarchy. Result references to questions, subcategories and selected answers use `Restrict`, blocking deletion of referenced content. Deleting a user cascades to that user's results.
- **Seed data:** quiz content is seeded through `HasData` and migrations. Development accounts are created separately through `UserManager` so Identity handles password hashing and account initialisation.

## My contributions

**Anastasiya Litvinkova — Backend development**

My main responsibilities were database implementation, infrastructure, API development and AI chat integration.

### Database and infrastructure

- Implemented database entities and relationships.
- Configured `ApplicationDbContext` using the EF Core Fluent API.
- Added composite unique indexes and configured delete behaviour.
- Implemented repositories and database migrations.
- Seeded quiz content using `HasData`.
- Implemented development-user seeding through ASP.NET Core Identity's `UserManager`.

### API development

- Worked on `QuizController`, `CategoryController`, `ProgressController` and `AiChatController`.
- Implemented request and response handling using DTOs.
- Tested API endpoints through Swagger.
- Kept business logic in application services.

### AI chat and quiz assistance

- Implemented `IAiChatService`, `AiChatService` and the related DTOs and controller.
- Integrated local AI responses through Ollama.
- Developed prompts for general cybersecurity chat and contextual quiz explanations.

### Exception handling

- Implemented global exception-handling middleware.
- Added custom exception classes and consistent HTTP error responses.

## What I learned

This project gave me practical experience in dividing responsibilities between controllers, services and persistence components.

Working with relational quiz data strengthened my understanding of database relationships, indexes, delete behaviour and migrations. Identity user seeding also required a different approach from static content seeding, using `UserManager` to initialise accounts correctly.

The AI integration involved iterative prompt development to make explanations relevant to the user's question and quiz context.

## Getting started

### Prerequisites

- .NET 10 SDK
- SQL Server or SQL Server LocalDB
- EF Core CLI tools compatible with EF Core 10
- Ollama with the `phi3` model for AI features

The default database configuration uses Windows SQL Server LocalDB.

### 1. Clone and restore

```powershell
git clone https://github.com/pullsina/CyberQuiz.git
cd CyberQuiz
dotnet restore
```

### 2. Configure the database

The API reads `ConnectionStrings:DefaultConnection` from `CyberQuiz.API/appsettings.json`. The default configuration targets a local database named `CyberQuiz`. Update the connection string if you use another SQL Server instance. Keep credentials out of version control; use local environment variables or another private configuration source for sensitive values.

### 3. Apply migrations

If the EF Core CLI tools are not installed:

```powershell
dotnet tool install --global dotnet-ef --version "10.*"
```

From the solution directory:

```powershell
dotnet ef database update --project CyberQuiz.Infrastructure --startup-project CyberQuiz.API
```

Migrations include the initial quiz content.

### 4. Prepare the local AI model

With Ollama installed and running:

```powershell
ollama pull phi3
```

The API currently connects to Ollama at `http://localhost:11434`. The local integration does not require an external AI API key.

### 5. Start the API and UI

Trust the HTTPS development certificate if needed:

```powershell
dotnet dev-certs https --trust
```

Start the API:

```powershell
dotnet run --project CyberQuiz.API --launch-profile https
```

In a second terminal, start the UI:

```powershell
dotnet run --project CyberQuiz.UI --launch-profile https
```

Open:

- **Application:** [https://localhost:7073](https://localhost:7073)
- **Swagger:** [https://localhost:7052/swagger](https://localhost:7052/swagger)

The UI's `Api:BaseUrl` setting points to `https://localhost:7052/`.

Both projects must run for the application to work. A shared `shared-keys` directory is created automatically for authentication.

In Development, the API also seeds a test account defined in `IdentitySeeder`. This account is intended for local development only.

## Tests

Run the test project:

```powershell
dotnet test CyberQuiz.Tests
```

The existing progress-calculation tests cover cases including no attempts, accuracy calculations and subcategory completion requirements.

## Team

CyberQuiz was developed by Group 3, class SYSM9, for the OPF course at Newton. The project was submitted on 13 March 2026.

| Team member | Role | Main contributions |
|---|---|---|
| [Daniel Persson — WaveZodium](https://github.com/WaveZodium) | Frontend | Blazor components and the UI, design and quiz flow, frontend–API integration, `AuthController`, solution/GitHub/Jira setup and pull request coordination. |
| [Nando Salvatierra — Nando040](https://github.com/Nando040) | Backend | Application services for quizzes, progress, profiles and AI coaching; `AICoachController` and `ProfileController`; AI coach, catalog, profile, progress and quiz DTOs; unit tests. |
| [Anastasiya Litvinkova — pullsina](https://github.com/pullsina) | Backend | Database and Infrastructure layer, repositories, `QuizController`, `CategoryController`, `ProgressController` and `AiChatController`; AI chat service and DTOs; global exception middleware and shared exception classes. |

The responsibilities above summarise the team's contribution statement. See **My contributions** for more detail about my individual work.

## About this repository

This repository is my personal portfolio copy of a collaborative educational project developed at Newton, Sweden. The original Git history and contributor attribution are retained.

The **My contributions** section describes my individual work within the team project.
