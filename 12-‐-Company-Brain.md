A Company Brain can contain:

```
context/
designs/
lex/
agents/
```

## lex/

Rules that are strong enough to block a PR.

**Question:**

```
"What will get me rejected?"
```

**Examples:**

- Security rules
- Architecture rules
- Forbidden dependencies
- Secret handling rules

## context/

Domain knowledge and current system truth.

**Question:**

```
"How does this work here?"
```

**Examples:**

- Models
- API contracts
- Vocabulary
- Runbooks
- Business rules

## designs/

Architecture decisions and their reasoning.

**Question:**

```
"Why is it like this?"
```

**Examples:**

- ADRs
- RFCs
- Architecture decisions

## agents/

Role definitions.

**Question:**

```
"Who does what?"
```

**Examples:**

- Software Developer Agent
- Code Reviewer Agent
- DevOps Agent