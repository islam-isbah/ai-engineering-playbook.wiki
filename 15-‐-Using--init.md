What is /init?

/init helps create a starter CLAUDE.md.

You do not have to write everything manually.

Example

Open your project:

cd my-store
claude

Then inside Claude Code:

/init

Claude examines the project and can inspect:

Package files
Documentation
Configuration
Folder structure
Source code
Existing conventions

Then Claude creates or improves a CLAUDE.md.

What can /init discover?

It may find things like:

React
Vite
ASP.NET Core
SQL Server
npm commands
dotnet commands
frontend/
backend/
tests/

and use that information to create a starting file.

Is the generated CLAUDE.md final?

No.

Think of /init as a starting point.

Example:

/init
   ↓
Generated CLAUDE.md
   ↓
Review it
   ↓
Fix incorrect information
   ↓
Add your own rules

Claude may know that your project uses React, but it may not know your personal workflow.

For example:

- Never commit directly to `main`.
- Do not use Tailwind.
- Use MUI only.
- Ask before making architectural changes.

These are project decisions that you may need to add yourself.

Using /init on an existing CLAUDE.md

You can also use /init when a CLAUDE.md already exists.

Claude can review the existing file and compare it with the real project.

This can help find:

Missing information
Incorrect commands
Outdated structure
Missing project rules