# Project 4: Guardrailed Support Bot

## What You'll Learn

| Concept | Description |
|---------|-------------|
| **Input Guardrails** | Validate/block user input before the agent processes it |
| **Output Guardrails** | Validate agent output before returning to the user |
| **@input_guardrail** | Decorator for creating input guardrail functions |
| **Tripwires** | Mechanism to halt execution when a guardrail check fails |
| **Guardrail Agents** | Using a separate agent to power the guardrail check |

## The Problem

You're building a customer support bot, but you need safety measures:
- Block harmful, abusive, or off-topic input before the agent even sees it
- Ensure the agent's response doesn't contain sensitive information (like internal data or competitor mentions)

## How It Works

```
User Input → [Input Guardrail] → Support Agent → [Output Guardrail] → Response
                  ↓ (if blocked)                        ↓ (if blocked)
              "Sorry, I can't                       "Response filtered"
               help with that"
```

1. **Input Guardrail Agent** checks if the input is harmful or off-topic
2. **Support Agent** processes the (validated) input
3. **Output Guardrail Agent** checks if the response leaks internal data

## Key Takeaway

Guardrails run in parallel with agent execution — they don't slow things down. Input guardrails protect the first agent, output guardrails protect the last agent's response. Use `tripwire_triggered=True` to halt execution when a check fails.

## Run

Open `guardrailed_bot.ipynb` and run all cells. Try both safe and unsafe inputs to see guardrails in action.
