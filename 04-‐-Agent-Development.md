# 04 - Agent

## What is an Agent?

An AI Agent is more than an LLM.

A simplified model:

```
Agent
│
├── LLM
├── Context
├── Tools
├── Rules
├── Memory
└── Workflow
```

**The Agent can:**

1. Understand a task
2. Inspect the project
3. Use tools
4. Modify files
5. Run commands
6. Check results
7. Correct problems
8. Report the result

## Agent vs Chatbot

**Chatbot**

```
User
 ↓
Question
 ↓
LLM
 ↓
Answer
```

**Agent**

```
Task
 ↓
Agent
 ↓
Inspect
 ↓
Plan
 ↓
Use Tools
 ↓
Modify
 ↓
Test
 ↓
Validate
 ↓
Result
```