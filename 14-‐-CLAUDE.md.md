# CLAUDE.md & /init

## What is CLAUDE.md?

`CLAUDE.md` is a special Markdown file used by Claude Code to understand your project. It stores project-specific information and instructions that Claude should know when working on the codebase.

Instead of explaining the same things in every conversation, you write them once in `CLAUDE.md`. Think of it as a **project instruction file for Claude**.

### Simple Example

Without `CLAUDE.md`, you may need to say this repeatedly:

```text
Use React with JavaScript.
Use Material UI.
Do not use TypeScript.
Do not use Tailwind CSS.
Keep business logic in Services.
```

With CLAUDE.md, these rules can be written once:

```markdown
# Project Context

## Stack
- React
- Vite
- JavaScript
- Material UI
- ASP.NET Core
- Entity Framework Core
- SQL Server

## Coding Standards
- Use JavaScript, not TypeScript.
- Use Material UI for UI components.
- Do not use Tailwind CSS.

## Important Rules
- Keep Controllers thin.
- Put business logic in the Service layer.
```

Claude Code can then use this information when working on the project.

## Where should CLAUDE.md be?

For a normal project, the recommended place is usually the project root.

**Example:**

```
my-store/
├── README.md
├── .gitignore
├── CLAUDE.md
├── docs/
├── frontend/
└── backend/
```

Having CLAUDE.md in the root makes it easy for Claude Code to use it as project-level context.

## What should CLAUDE.md contain?

There is no single required format. A useful starting structure is:

```markdown
# Project Context

## About
...

## Stack
...

## Project Structure
...

## Coding Standards
...

## Common Commands
...

## Important Rules
...
```

This is a good basic structure because it gives Claude the most important information without making the file unnecessarily large. The sections can be expanded later when the project grows.

## About

The About section briefly explains what the project is and what it is supposed to do. The goal is to give Claude a quick understanding of the project.

**Example:**

```markdown
## About
This project is a school management system. It allows administrators
and staff to manage:
- Schools
- Students
- Teachers
- Subjects
- Attendance
- Grades
```

Another example:

```markdown
## About
This project is a SaaS e-commerce application for managing products,
customers, orders, and subscriptions.
```

Keep this section short. Claude does not need a full business document here.

## Stack

The Stack section explains which technologies the project uses. This is important because Claude may otherwise make assumptions or introduce technologies you do not want.

**Example:**

```markdown
## Stack

### Frontend
- React
- Vite
- JavaScript
- Material UI
- Axios

### Backend
- ASP.NET Core
- C#
- Entity Framework Core

### Database
- SQL Server
```

You can also include important library or framework decisions:

```markdown
## Stack
- React
- Vite
- JavaScript
- Material UI
- Axios
- ASP.NET Core
- Entity Framework Core
- SQL Server
```

The stack section can grow as your project adds technologies.

## Project Structure

This section gives Claude a map of the codebase. Claude can use this map to understand where different types of files belong.

**Example:**

```markdown
## Project Structure
- `frontend/` - React application
- `backend/` - ASP.NET Core API
- `docs/` - Project documentation
```

You can provide more detail when needed:

```markdown
## Project Structure

### Frontend
- `frontend/src/components/` - Reusable UI components
- `frontend/src/pages/` - Application pages
- `frontend/src/services/` - API services
- `frontend/src/hooks/` - Custom React hooks

### Backend
- `backend/Controllers/` - API controllers
- `backend/Services/` - Business logic
- `backend/DTOs/` - Data transfer objects
- `backend/Data/` - Database and EF Core configuration
```

You do not need to document every file. The goal is to give Claude a high-level map, especially for important directories.

## Coding Standards

This section explains how code should be written. These rules help Claude follow the coding style of your project instead of choosing its own style.

**Example:**

```markdown
## Coding Standards

### Frontend
- Use JavaScript, not TypeScript.
- Use camelCase for variables and functions.
- Use PascalCase for React components.
- Prefer reusable components.
- Use Material UI for UI components.

### Backend
- Use PascalCase for classes and methods.
- Keep Controllers thin.
- Put business logic in Services.
- Use DTOs for API contracts.
```

Another example:

```markdown
## Coding Standards
- Avoid duplicated logic.
- Prefer small reusable functions.
- Keep files focused on a single responsibility.
- Do not introduce new libraries without a reason.
```

The important idea is to document the conventions that your project actually follows.

## Common Commands

This section documents the commands that are frequently used in the project. This helps Claude know how to install, run, test, or build the application.

**Example:**

```markdown
## Common Commands

### Frontend
​```bash
cd frontend
npm install
npm run dev
npm run build
​```

### Backend
​```bash
cd backend
dotnet restore
dotnet run
dotnet test
​```
```

You can also document database or migration commands:

```markdown
### Database
​```bash
dotnet ef migrations add MigrationName
dotnet ef database update
​```
```

The commands should match your real project. Do not add commands just because they are common in other projects.

## Important Rules

This section is useful for decisions that Claude must not forget. These are usually project-specific rules, restrictions, or architectural decisions.

**Example:**

```markdown
## Important Rules
- Do not use TypeScript.
- Do not use Tailwind CSS.
- Use Material UI for application styling.
- Do not change the database manually.
- Use EF Core migrations for schema changes.
- Keep Controllers thin.
- Put business logic in Services.
```

Another example:

```markdown
## Important Rules
- Do not modify unrelated files.
- Do not introduce a new dependency without a reason.
- Do not change existing API contracts without checking their consumers.
- Preserve existing functionality when adding new features.
```

These rules can expand over time as you discover real problems.

## CLAUDE.md can contain more than these sections

The structure above is only a starting point. Depending on the project, you may also add:

```markdown
## Architecture
...

## API Guidelines
...

## Database Rules
...

## Testing
...

## Git Workflow
...

## Security Rules
...

## Deployment
...

## Documentation
...
```

For example:

```markdown
## Architecture
Frontend: React components → Services → API
Backend: Controller → Service → Data Access → Database
```

Or:

```markdown
## Git Workflow
- Never commit directly to `main`.
- Use a feature branch for changes.
- Review changes before committing.
- Run relevant tests before creating a commit.
```

The important principle is: **Add information because it is useful, not just because you can add it.**

## Should CLAUDE.md be very large?

Usually, no. CLAUDE.md is included in Claude's context, so it is better to keep it focused on information Claude needs frequently.

**Good information:**
- Project structure
- Architecture rules
- Coding conventions
- Common commands
- Important restrictions
- Git workflow

Avoid filling it with large amounts of information that Claude rarely needs. If detailed information is needed, it can be moved into documentation files such as:

```
docs/
├── architecture.md
├── database.md
├── api-guidelines.md
└── git-workflow.md
```

Then CLAUDE.md can point Claude to those documents when necessary.

## CLAUDE.md should evolve with the project

CLAUDE.md is not necessarily a one-time file. You can improve it whenever you discover a repeated problem.

**Example:**

You repeatedly tell Claude:
> Do not use Tailwind.

Add this to CLAUDE.md:

```markdown
- Do not use Tailwind CSS.
- Use Material UI for application styling.
```

You repeatedly tell Claude:
> Keep business logic out of Controllers.

Add:

```markdown
- Controllers must remain thin.
- Business logic belongs in the Service layer.
```

This makes CLAUDE.md a living document that reflects how the project actually works.

---

## Using /init

### What is /init?

`/init` helps Claude create a starter CLAUDE.md. Instead of manually analyzing the whole project yourself, Claude can inspect the codebase and generate a starting version.

**Example:**

Open your project:

```bash
cd my-store
claude
```

Then run:

```
/init
```

Claude can inspect things such as:
- `package.json`
- `README.md`
- configuration files
- project folders
- source code
- existing documentation

It then creates or improves CLAUDE.md based on what it discovers.

### What can /init discover?

Claude may detect information such as:
- React
- Vite
- ASP.NET Core
- SQL Server
- npm commands
- dotnet commands
- `frontend/`
- `backend/`
- test structure

It may then produce something like:

```markdown
# Project Context

## Stack
- React
- Vite
- ASP.NET Core
- SQL Server

## Common Commands
- `npm run dev`
- `dotnet run`
```

### Is the generated CLAUDE.md final?

No. `/init` should be treated as a starting point, not the final version.

Claude can discover obvious information from the codebase, but it may not know your team's internal rules.

For example, Claude may discover that you use React. But it may not know:
- Use JavaScript only. Never use TypeScript.
- Use MUI only.
- Never commit directly to `main`.

These are decisions you should add yourself.

A good process is:

```
/init
   ↓
Claude creates a starting CLAUDE.md
   ↓
Review the file
   ↓
Fix incorrect information
   ↓
Add your project-specific rules
   ↓
Commit the final file
```

### Can /init be used when CLAUDE.md already exists?

Yes. You can use `/init` on an existing project that already has a CLAUDE.md. Claude can review the current file together with the project and help identify missing or outdated information.

For example:

```
Existing CLAUDE.md
        +
Current project structure
        ↓
     Claude
        ↓
Possible improvements
```

### Important reminder

Do not assume `/init` understands everything about your project. Use it to create a useful starting point, then make the file reflect your real development process.
