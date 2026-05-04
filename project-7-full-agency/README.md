# Project 7: Full-Stack AI Agency (Capstone)

## What You'll Learn

This capstone project combines **every concept** from the previous 6 projects into a single, production-style multi-agent system.

| Concept | From Project |
|---------|-------------|
| Agents, Runner, function_tool | Project 1 |
| Handoffs (triage pattern) | Project 1 |
| Agents as tools (manager pattern) | Project 2 |
| WebSearchTool | Project 2 |
| output_type (Pydantic structured output) | Project 3 |
| Context injection | Project 3 |
| Input & output guardrails | Project 4 |
| Sessions (SQLiteSession) | Project 5 |
| Dynamic instructions | Project 6 |
| Lifecycle hooks | Project 6 |

## The Problem

You're building a full AI agency that handles client requests. A client can ask for:
- **Market research** on any topic
- **Content creation** (blog posts, social media)
- **Data analysis** with code execution

The system must:
- Triage incoming requests to the right department
- Each department has a manager coordinating specialist agents
- All interactions are guarded for safety
- Conversations persist across turns via sessions
- Everything is logged via hooks

## How It Works

```
Client Input → [Input Guardrail] → Triage Agent
                                      ├── handoff → Research Manager
                                      │               ├── as_tool → Web Researcher
                                      │               └── as_tool → Analyst
                                      ├── handoff → Content Manager
                                      │               ├── as_tool → Writer
                                      │               └── as_tool → Editor
                                      └── handoff → Data Manager
                                                      └── as_tool → Data Analyst
                                   → [Output Guardrail] → Response
                                   → [Session saves turn]
                                   → [Hooks log everything]
```

## Key Takeaway

Real multi-agent systems combine multiple patterns — triage with handoffs for routing, managers with as_tool for orchestration, guardrails for safety, sessions for memory, and hooks for observability. This project shows how they all fit together.

## Run

Open `full_agency.ipynb` and run all cells. Try different types of requests to see the full system in action.
