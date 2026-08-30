# 14 - CLAUDE.md

## What is CLAUDE.md?

`CLAUDE.md` is a project instruction file for Claude Code.

It gives Claude persistent context about your project, such as:

- Project structure
- Technologies
- Coding standards
- Architecture
- Common commands
- Git workflow
- Project-specific rules

Instead of explaining the same things in every conversation, you write them once in `CLAUDE.md`.

### Simple idea

Without `CLAUDE.md`:

```text
You:
My project uses React and ASP.NET Core.
Use MUI.
Do not use TypeScript.
Keep business logic in Services.

Later...
```
```text
You:
Remember, do not use TypeScript...
With CLAUDE.md:

CLAUDE.md
    ↓
Claude automatically reads it
    ↓
Claude already knows the project rules
```
```text

Where should CLAUDE.md be?

For a normal project, put it in the project root:

my-store/
├── README.md
├── .gitignore
├── CLAUDE.md
├── docs/
├── frontend/
└── backend/
```
What can CLAUDE.md contain?
Project information
## About This Project

This is a full-stack e-commerce application.

Frontend:
- React
- Vite
- JavaScript
- Material UI

Backend:
- ASP.NET Core
- Entity Framework Core
- SQL Server
Project structure
## Project Structure

- `frontend/` - React application
- `backend/` - ASP.NET Core API
- `docs/` - project documentation
Coding rules
## Coding Standards

- Use JavaScript, not TypeScript.
- Use Material UI for UI components.
- Use camelCase for frontend variables and functions.
- Use PascalCase for React components.
- Keep controllers thin.
- Put business logic in the Service layer.
Common commands
## Common Commands

### Frontend

```bash
cd frontend
npm install
npm run dev
Backend
cd backend
dotnet run

---

## Important idea

`CLAUDE.md` should contain information Claude needs to know **repeatedly**.

Good examples:

```text
Use MUI.
Do not use Tailwind.
Use JavaScript.
Controllers must stay thin.
Use EF Core migrations.

Avoid filling it with unnecessary information.