# Standard Workflows, /clear, Subagents & Custom Commands

## Why define standard workflows?

Claude can sometimes start making code changes too quickly.

For a small task, that may be fine. For a large feature, it can create problems:

- Missing requirements
- Wrong architecture
- Unnecessary changes
- Broken functionality
- Missing tests
- Rework

A standard workflow tells Claude how to work **before** it starts changing code.

A common pattern is:

```
Understand
   ↓
Investigate
   ↓
Plan
   ↓
Implement
   ↓
Test
   ↓
Review
```

## Four questions before making changes

A useful workflow can ask Claude to consider four things.

### 1. Does this require investigation?

**Example:**

> Why is the dashboard not loading school data?

Claude should first investigate:

```
Frontend
   ↓
API request
   ↓
Controller
   ↓
Service
   ↓
Database
```

Instead of immediately changing code.

### 2. Does this need a detailed plan?

Not every task requires a large plan.

**Small task:**

> Change the button label from "Save" to "Create".

**Large task:**

> Add JWT authentication with roles and refresh tokens.

The second task affects multiple parts of the application and should normally be planned first.

### 3. Is information missing?

**Example:**

> Add delete functionality for users.

Claude may need to know:

- Who can delete users?
- Admin only?
- Hard delete or soft delete?
- What happens to related records?
- Should the action be logged?

Important requirements should not be guessed.

### 4. How will the change be tested?

Before implementing a feature, Claude should know how success will be verified.

**Example:**

```
Feature: Create School

Tests:
- Valid data → school is created.
- Duplicate email → request is rejected.
- Missing name → validation error.
- Invalid image → request is rejected.
```

This makes testing part of the workflow rather than an afterthought.

## Feature Workflow

A useful general workflow for new features is:

```
Explore
   ↓
Plan
   ↓
Implement
   ↓
Test
   ↓
Review
   ↓
Commit
```

### Example

User asks:

> Add Student Management.

Claude should ideally:

1. Inspect existing student-related code.
2. Identify affected files.
3. Understand how the current architecture works.
4. Create an implementation plan.
5. Implement the required changes.
6. Run the relevant tests.
7. Review the changes.
8. Prepare the changes for commit.

This reduces the chance of changing the wrong files or missing part of the feature.

## Bug-Fix Workflow

Bug fixes can follow a slightly different workflow:

```
Investigate
   ↓
Find Root Cause
   ↓
Plan Fix
   ↓
Implement
   ↓
Test
   ↓
Check for Regressions
```

### Example

**Bug:**

> Students page returns 500.

Instead of immediately changing the frontend, Claude should investigate:

```
Frontend request
   ↓
API endpoint
   ↓
Controller
   ↓
Service
   ↓
EF Core
   ↓
SQL Server
```

Then identify the root cause and fix the smallest required part.

## UI Workflow

UI work can also use its own workflow. For example:

```
Understand design
   ↓
Inspect existing components
   ↓
Implement
   ↓
Run application
   ↓
Inspect result
   ↓
Adjust
```

This is useful when working on layouts, dashboards, tables, dialogs, and responsive interfaces.

**Example:**

> Create a responsive Students page.

Claude should consider:

- Layout
- Spacing
- Typography
- Components
- Responsive behavior
- Existing theme
- Existing reusable components

## Git Workflow

Your workflow can also include Git rules.

**Example:**

```markdown
## Git Workflow
- Never commit directly to `main`.
- Create a dedicated branch for changes.
- Review changed files before committing.
- Run relevant tests before committing.
- Use clear commit messages.
```

You can also define branch naming:

```markdown
## Branch Naming
Use:
`feature/<name>`
`fix/<name>`
`refactor/<name>`

Examples:
`feature/student-management`
`fix/login-validation`
`refactor/school-service`
```

These rules should match your actual Git process.

---

## Keep Context Fresh with /clear

### What is /clear?

Long Claude Code conversations can accumulate a lot of old information.

**For example:**

```
Authentication debugging
        ↓
JWT problems
        ↓
CORS problems
        ↓
Database debugging
        ↓
Many command outputs
        ↓
New task: Build Students page
```

The previous authentication conversation may no longer be useful.

You can use:

```
/clear
```

to start the next task with a fresh conversation context.

### What does /clear do?

Conceptually:

```
Old conversation context
        ↓
      /clear
        ↓
Fresh conversation context
```

This helps Claude focus on the new task.

### Does /clear delete the project?

No.

- It does **not** delete your files.
- It also does **not** remove CLAUDE.md.

Think of it like:

| /clear | Result |
|---|---|
| Old conversation | ❌ cleared |
| Project files | ✅ remain |
| CLAUDE.md | ✅ remains |

So you can start a new task while still keeping the project's permanent instructions.

### Example

You finish debugging authentication:

```
Authentication debugging
        ↓
       Done
```

Then you want to start a completely different feature:

```
/clear

Now start:
Implement Products API.
```

This keeps unrelated old context out of the new task.

---

## Subagents

### What is a subagent?

A subagent is a separate agent that can be used for a specific task or phase of work.

This can be useful when the next task needs a different perspective. For example:

```
Main Agent
    ↓
Implement Feature
    ↓
Subagent
    ↓
Security Review
```

### Why use a subagent?

Different tasks require different types of analysis.

**Implementation may focus on:**
- Requirements
- Architecture
- Code
- Integration

**Security review may focus on:**
- Authentication
- Authorization
- Injection
- Data exposure
- Security vulnerabilities

Using a separate agent for the second task can provide a fresh perspective.

### Example

Suppose Claude has just implemented a payment system. Instead of asking the same context to review its own work, you can ask:

> Use a subagent to perform a security review of the payment implementation.

The subagent can focus only on security concerns.

### Good use cases for subagents

Examples include:

```
Implementation
   ↓
Security Review
```

```
Implementation
   ↓
Performance Review
```

```
Implementation
   ↓
Architecture Review
```

```
Implementation
   ↓
Testing Review
```

Subagents are especially useful when the next phase needs a different perspective.

---

## Custom Slash Commands

### What are custom commands?

Custom commands are reusable prompts stored as Markdown files.

They are useful when you repeatedly ask Claude to perform the same kind of task.

For example, instead of repeatedly typing:

> Review this code for security problems. Check authentication, authorization, injection, CORS, CSRF, and sensitive data exposure.

you can create:

```
/security-review
```

and use it whenever needed.

### Where are custom commands stored?

They are stored in:

```
.claude/commands/
```

**Example:**

```
my-store/
├── CLAUDE.md
├── .claude/
│   └── commands/
│       ├── security-review.md
│       ├── performance-optimization.md
│       └── code-review.md
├── docs/
├── frontend/
└── backend/
```

You do not need to create all of these on day one. Add commands when you discover repetitive tasks.

### Example: Security Review Command

Create:

```
.claude/commands/security-review.md
```

Example content:

```markdown
# Security Review

Review the provided code for:
- Authentication issues
- Authorization issues
- Input validation
- Injection vulnerabilities
- CORS problems
- CSRF risks
- JWT security
- Sensitive data exposure

For each issue provide:
1. Issue
2. Location
3. Severity
4. Explanation
5. Recommendation
```

Then you can run:

```
/security-review
```

The command tells Claude how to perform the review.

### Example: Performance Optimization Command

Create:

```
.claude/commands/performance-optimization.md
```

The command can ask Claude to check:

- Database queries
- Algorithms
- Memory usage
- Async operations
- Network requests
- Caching
- Frontend performance

And return results in a consistent format:

```
Issue:
N+1 database queries

Location:
StudentService.cs

Impact:
High

Recommendation:
Use a more efficient query or eager loading.

Expected Improvement:
Fewer database round trips.
```

Now the same type of performance review can be repeated with:

```
/performance-optimization
```

### Command Arguments

Custom commands can accept arguments:

```
$ARGUMENTS
```

**Example command:**

```markdown
# Performance Optimization

Analyze the provided code for performance issues.

Code to review:
$ARGUMENTS
```

You can then run:

```
/performance-optimization frontend/src/pages/Students.jsx
```

Conceptually:

```
$ARGUMENTS
=
frontend/src/pages/Students.jsx
```

Claude can then focus the command on that file.

### $1 and $2

Commands can also use numbered arguments.

**Example:**

```
Review file `$1` with focus on `$2`.
```

Then run:

```
/review frontend/src/App.jsx performance
```

The arguments become:

```
$1 = frontend/src/App.jsx
$2 = performance
```

This makes reusable commands more flexible.

### You can ask Claude to create custom commands

You do not always have to create these Markdown files manually. You can ask Claude:

> Create a custom slash command called /security-review that reviews code for authentication, authorization, injection, CORS, CSRF, and sensitive data exposure.

Claude can create:

```
.claude/commands/security-review.md
```

The command can then be used in Claude Code.

### When should you create a custom command?

Do not create commands just because they are available. Create one when you notice a repeated workflow.

**For example:**

```
You repeatedly ask:
"Review this code for security."
        ↓
Create:
/security-review
```

Or:

```
You repeatedly ask:
"Check this code for performance."
        ↓
Create:
/performance-optimization
```

The goal is to remove repetitive prompting.

---

## CLAUDE.md vs Custom Commands

These two are related but have different purposes.

### CLAUDE.md

CLAUDE.md contains information Claude should know about the project regularly.

**Examples:**
- Tech stack
- Architecture
- Project structure
- Coding standards
- Git rules
- Important restrictions
- Common commands

**Think:** "What should Claude always know about my project?"

### Custom Commands

Custom commands contain instructions for a specific task that you run when needed.

**Examples:**
- `/security-review`
- `/performance-optimization`
- `/code-review`

**Think:** "What task do I perform repeatedly?"

---

## Simple Mental Model

A useful way to remember everything is:

```
CLAUDE.md
    ↓
Project Context + Rules

/init
    ↓
Create or improve CLAUDE.md

Custom Commands
    ↓
Reusable Tasks / Workflows

/clear
    ↓
Reset the current conversation context

Subagents
    ↓
Separate perspective for specific phases

MCP
    ↓
External tools and capabilities
```

The overall idea is:

```
Start simple
    ↓
Use Claude
    ↓
Notice repeated problems
    ↓
Add useful rules to CLAUDE.md
    ↓
Notice repeated tasks
    ↓
Create Custom Commands
    ↓
Need external capabilities
    ↓
Add MCP
```

The goal is not to build a huge Claude Code configuration from day one. The goal is to gradually make Claude work more naturally with your actual project and your actual development workflow.
