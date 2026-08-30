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