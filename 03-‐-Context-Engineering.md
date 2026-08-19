## What is Context?

Context is the information available to the AI when it performs a task.

**Examples:**

- Project structure
- Architecture
- Business rules
- API contracts
- Coding conventions
- Existing code
- Documentation
- Recent decisions
- Task requirements

## Is Context the same as a Prompt?

No.

A prompt is usually the instruction you give the AI for a task.
Context is broader.

```
Prompt = What I want you to do.
Context = What you need to know to do it correctly.
```

**Example:**

```
Prompt:
"Add a Student endpoint."
```

**Context:**

- Backend uses ASP.NET Core.
- Business logic uses Service Layer.
- Controllers do not access DbContext directly.
- DTOs are required.
- Existing Student endpoints follow a specific pattern.

## Context is Everything

A useful mental model:

```
Bad Context
    ↓
AI guesses
    ↓
Plausible but wrong code
```

**Better Context:**

```
Exact Context
    ↓
Less guessing
    ↓
Better implementation
```