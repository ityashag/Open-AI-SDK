# Project 6: Code Review Assistant

## What You'll Learn

| Concept | Description |
|---------|-------------|
| **CodeInterpreterTool** | Let agents write and execute Python code in a sandbox |
| **Dynamic Instructions** | Generate agent instructions at runtime based on context |
| **Lifecycle Hooks (RunHooks)** | Observe and log agent events (start, tool calls, end) |
| **Context with tools** | Passing project metadata via context to tools |

## The Problem

You're building an automated code review system. Given a piece of code, the system should:
- Analyze code quality and identify issues
- Actually run the code to check for runtime errors
- Suggest improvements with explanations
- Log every step for audit purposes

## How It Works

```
Code Input → [RunHooks: logging] → Review Manager
                                      ├── calls → Code Analyzer (analysis)
                                      ├── calls → Code Runner (CodeInterpreterTool)
                                      └── calls → Improvement Suggester
                                   → Combined review report
```

1. **RunHooks** log every agent start, tool call, and completion for audit
2. **Review Manager** coordinates the review using dynamic instructions based on the code language
3. **Code Analyzer** reviews the code for style, bugs, and best practices
4. **Code Runner** executes the code in a sandbox to check for runtime errors
5. **Improvement Suggester** provides actionable suggestions

## Key Takeaway

`CodeInterpreterTool` lets agents actually execute code — not just talk about it. Combined with dynamic instructions (personalized per code language) and hooks (logging everything), you can build production-grade automation pipelines.

## Run

Open `code_review_assistant.ipynb` and run all cells. Paste any Python code to get a full review.
