# Project 5: Session-Powered Study Buddy

## What You'll Learn

| Concept | Description |
|---------|-------------|
| **SQLiteSession** | Persistent conversation memory using SQLite |
| **Multi-turn conversations** | Agent remembers context across multiple interactions |
| **Session lifecycle** | How sessions load history and store new items automatically |
| **result.to_input_list()** | Manual memory management as an alternative |

## The Problem

You want an AI study buddy that remembers what you've been studying across sessions. It should track your progress, quiz you on previous topics, and build on prior conversations — just like a real tutor who keeps notes.

## How It Works

```
Turn 1: "I'm studying Python decorators"  → Agent responds + session saves
Turn 2: "Quiz me on what we covered"      → Session loads history → Agent remembers
Turn 3: "Now teach me generators"          → Full context available
```

1. **Study Buddy Agent** receives student questions and teaches concepts
2. **SQLiteSession** automatically saves every turn to a local database
3. On each new turn, the session loads all previous history so the agent has full context
4. Agent can reference previous topics, build on them, and track progress

## Key Takeaway

Sessions eliminate manual state management. Just pass a `SQLiteSession` with a conversation ID, and the SDK handles loading history before each run and saving new items after. The agent "remembers" everything automatically.

## Run

Open `study_buddy.ipynb` and run all cells. Have a multi-turn conversation and watch the agent remember context.
