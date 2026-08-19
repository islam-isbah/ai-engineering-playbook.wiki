# 08 - Freshness

## Freshness

AI should not work from stale project knowledge.

At session start, a system can check whether the local repository is behind the remote.

**Example:**

```
git fetch origin main
```

Then compare:

```
git rev-list --left-right --count HEAD...origin/main
```

## Safe Auto-Pull

Auto-pull should only happen when all conditions are safe:

```
Behind origin/main
  AND
Working tree is clean
  AND
Current branch is main
```

Otherwise:

```
Fetch
  +
Notify
```

Do not automatically modify a developer's working tree when it may contain uncommitted work.

## Why?

Losing someone's uncommitted work destroys trust in automation.

Therefore:

```
Conservative automation = Notify when uncertain
```

rather than:

```
Aggressive automation = Change developer files automatically
```