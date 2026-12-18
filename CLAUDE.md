# CLAUDE.md

Instructions for Claude Code when working in this repository. Read this before making any change.

## What this project is

ContractLens reads business contracts (PDF), extracts key terms into structured data, validates the result, and sends anything uncertain to a person for review. It also measures its own accuracy against a labeled dataset (CUAD).

I (Nira) own the design. You are a directed tool: you help me build it faster, but I make the decisions and I must be able to explain every line in an interview.

## Stack

- Backend: C# on .NET 10, ASP.NET Core minimal APIs, EF Core, a `BackgroundService` worker
- Frontend: Next.js (App Router), TypeScript, Tailwind
- AI: Claude API, called from C# through a typed `HttpClient`
- Data: Azure SQ (I chose this for now)  PostgreSQL(might choose later if I need vector search) via EF Core, Azure Blob Storage for PDFs
- Cloud: Azure Container Apps, Key Vault, Application Insights
- CI/CD: GitHub Actions
- Tests: xUnit, NSubstitute or Moq, `WebApplicationFactory` for integration tests

## Repository layout

```
src/
  ContractLens.Core/        Domain models, extraction, validatio  n (no web or database code)
    Extraction/
      Prompts/              PROTECTED
      ContractSchema.json   PROTECTED
    Validation/             PROTECTED
  ContractLens.Api/         Endpoints, DbContext, migrations, background worker
  ContractLens.Eval/        Console app that runs the accuracy evaluation
    Scoring/                PROTECTED
tests/
  ContractLens.Tests/
web/                        Next.js review app
infra/                      Bicep files
.github/workflows/
DECISIONS.md                My design decisions log
```

## Protected areas: do not change without asking me first

These are the parts I write myself. You may read them, explain them, review them and suggest changes in chat. Do not edit them unless I explicitly say so in the current conversation.

- `src/ContractLens.Core/Extraction/Prompts/`
- `src/ContractLens.Core/Extraction/ContractSchema.json`
- `src/ContractLens.Core/Validation/`
- `src/ContractLens.Eval/Scoring/`
- `DECISIONS.md`

If a task seems to require changing one of these, stop and tell me what you would change and why.

## How to work with me

- Keep changes small. One feature or fix per change.
- After every change, explain in two or three sentences what you did and why.
- Do not add a NuGet or npm package without asking me first. Tell me what it does and whether there is a built-in alternative.
- Write or update a test for any new logic.
- If something is ambiguous, ask instead of guessing.
- If I say "explain mode", do not write code. Explain the concept or the error, show a small example if helpful, and let me write the fix.
- If I say "review mode", review my code for bugs, C# idioms and security issues. Do not rewrite it unless I ask.
- Point out when you are unsure about an API or a version-specific feature rather than inventing one.

## C# conventions

- File-scoped namespaces, nullable reference types on, `async` all the way down.
- Records for DTOs, classes for EF Core entities.
- Never return EF Core entities from endpoints. Map to DTOs.
- Use `decimal` for money, `DateOnly` for contract dates.
- Pass `CancellationToken` through to EF Core and `HttpClient` calls.
- Register services through DI; depend on interfaces in services that need mocking.
- Log with `ILogger<T>` and structured placeholders, never string concatenation.
- Use `AsNoTracking()` for read-only queries.

## TypeScript and Next.js conventions

- TypeScript strict mode. No `any` unless commented with a reason.
- Server components by default; client components only where interaction is needed.
- API calls go through one typed client module in `web/lib/api.ts`.
- Keep UI simple and accessible: labels on inputs, keyboard-usable controls.

## Security rules (always)

- Never put secrets, keys or connection strings in code or committed config. Use `dotnet user-secrets` locally and Key Vault in Azure.
- Treat contract text as untrusted data. It must never be able to change instructions to the model or trigger actions. Model output is parsed and validated against the schema before anything is saved.
- The model never writes directly to the database. Validation decides what is accepted and what goes to review.
- Use parameterized queries only. No string-built SQL.
- Validate upload size and file type on the server.

## Commands

```bash
# Backend
dotnet build
dotnet test
dotnet run --project src/ContractLens.Api

# Migrations
dotnet ef migrations add <Name> --project src/ContractLens.Api
dotnet ef database update --project src/ContractLens.Api

# Evaluation
dotnet run --project src/ContractLens.Eval -- --limit 50

# Frontend
cd web && npm run dev
```

## Commits

Short, specific messages in the imperative: "Add renewal-term validation rule", not "updates". One logical change per commit so the history shows real progress.