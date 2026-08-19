# 07 - Documentation vs Enforcement

## Documentation vs Enforcement

Writing a rule does not guarantee that the rule will be followed.

```
Documentation ≠ Enforcement
```

**Example:**

```
Rule:
"Do not commit secrets."
```

**Better:**

```
Rule
  +
Hook
  +
Validation
```

## Hooks

A Hook can run automatically when a tool or operation is used.

**Basic lifecycle:**

```
Tool Call
 ↓
Read JSON
 ↓
Is this the event I care about?
 ├── No → exit 0
 │
 └── Yes
       ↓
    Check Rule
       ├── Pass → exit 0
       │
       └── Fail
             ↓
       Print what to do
             ↓
          exit 1
             ↓
           BLOCK
```

**Exit codes:**

```
exit 0 = Allow / Success
exit 1 = Failure / Block
```

## Example Hook

**Rule:**

```
Do not write secrets into the repository.
```

**Flow:**

```
Agent writes file
 ↓
Hook checks content
 ↓
Secret detected
 ↓
Print actionable error
 ↓
exit 1
 ↓
BLOCK
```

## Important Rule

A Hook that has never been observed firing has not really been validated.

Test it by deliberately breaking the rule.

```
Break Rule
 ↓
Trigger Hook
 ↓
Observe Hook
 ↓
Confirm Block
```