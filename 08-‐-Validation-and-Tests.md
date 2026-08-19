# 06 - Validation

## Why Validation Matters

AI can generate code that looks correct but is actually wrong.

This is one of the biggest AI coding risks:

> **Confidently Wrong Agents**

The code can be:

- Fluent
- Clean-looking
- Plausible
- Compilable

And still be wrong.

## Validation Loop

```
Generate
 ↓
Test
 ↓
Validate
 ↓
Review
 ↓
Fix
 ↓
Test Again
```

## Tests

Tests provide objective feedback.

```
AI writes code
 ↓
Tests
 ↓
PASS / FAIL
```

Instead of relying only on:

> "I think this is correct."

## Mechanical Validation

Rules that a machine can check should preferably be automated.

**Examples:**

- No secrets
- No forbidden dependency
- Correct formatting
- Correct file structure
- Tests pass
- Build succeeds