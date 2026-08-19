## From LLM to Coding Agent

A simple progression is:

```
LLM
  ↓
Prompt
  ↓
Vibe Coding
  ↓
Context-aware Coding
  ↓
Agent
  ↓
Coding Expert / Engineering System
```

## LLM

The model itself.
It receives input and generates output.

```
Input
 ↓
LLM
 ↓
Output
```

## Vibe Coding

Vibe coding generally means giving the AI a high-level request and allowing it to generate or modify code with relatively little manual implementation.

**Example:**

```
"Build a dashboard for managing schools."
```

The AI generates code.

This is fast, but can become unreliable when the project becomes large or complex.

## Coding Expert

A stronger setup gives the AI:

- Project context
- Architecture rules
- Coding standards
- Existing patterns
- Tests
- Validation
- Tools
- Memory

Then the AI can work more like an engineering assistant.

```
LLM
  +
Project Context
  +
Rules
  +
Tools
  +
Validation
  =
Reliable Coding Agent
```