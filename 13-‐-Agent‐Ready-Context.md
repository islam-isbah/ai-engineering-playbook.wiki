# 11 - Writing Context for Agents

Context should be written for an Agent, not only for a human.

## Rule 01 — Exact Identifiers

**Bad:**

```
"The deal object has a few states."
```

**Better:**

```
Deal.status is one of:
- DRAFT
- SUBMITTED
- UNDER_REVIEW
- APPROVED
- REJECTED
```

**Use:**

- Exact property names
- Exact enum values
- Exact class names
- Exact file paths

## Rule 02 — No Deferrals

**Bad:**

```
Ask Sarah if you are unsure.
```

An Agent cannot ask Sarah.

**Better:**

```
REJECTED is terminal.
Reopening creates a new Deal.
```

The Context should contain the answer.

## Rule 03 — Dated Truth

Context represents the current state of the system.
It should have a verification date.

**Example:**

```
Verified: 2026-08-19
```

A Context file without a verification date can become a rumor.