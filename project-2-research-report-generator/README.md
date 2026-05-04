# Project 2: Research & Report Generator

## What You'll Learn

| Concept | Description |
|---------|-------------|
| **Agents as Tools** | Using `agent.as_tool()` to make a manager agent orchestrate specialists |
| **WebSearchTool** | OpenAI's hosted web search tool for real-time information |
| **Manager Pattern** | A central agent coordinates sub-agents and combines results |
| **max_turns** | Limiting the agent loop to prevent infinite execution |

## The Problem

You want a system that can research any topic on the web, analyze the findings, and produce a structured report — all automatically. A single agent can't do this well, so you create a team: a researcher, an analyst, and a writer, all coordinated by a manager.

## How It Works

```
User Input → Manager Agent ──calls──→ Researcher (WebSearchTool)
                            ──calls──→ Analyst
                            ──calls──→ Writer
                            → Returns final report
```

1. **Manager** receives the topic and coordinates the workflow
2. **Researcher** searches the web and gathers raw information
3. **Analyst** processes the research into key insights
4. **Writer** produces the final polished report
5. **Manager** combines everything and returns to the user

## Key Takeaway

The manager pattern (`agent.as_tool()`) keeps a single agent in control — it calls specialists as needed and combines their outputs. This is different from handoffs where control transfers entirely.

## Run

Open `research_report_generator.ipynb` and run all cells. Change the `topic` input to research anything.
