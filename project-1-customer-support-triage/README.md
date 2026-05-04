# Project 1: Customer Support Triage System

## What You'll Learn

| Concept | Description |
|---------|-------------|
| **Agent** | Creating agents with name, instructions, and tools |
| **Runner.run_sync()** | Running agents synchronously (great for notebooks) |
| **@function_tool** | Turning Python functions into agent tools |
| **Handoffs** | Routing conversation to specialist agents |
| **handoff_description** | Helping the triage agent know when to route |

## The Problem

You're building a customer support system. Customers contact you about billing, technical issues, or general questions. Instead of one agent handling everything, you want specialized agents for each department.

## How It Works

```
Customer Message → Triage Agent → Billing Agent
                                → Tech Support Agent
                                → General FAQ Agent
```

1. **Triage Agent** reads the customer's message and decides which department to route to
2. **Billing Agent** handles payment, invoicing, and subscription questions (has access to billing tools)
3. **Tech Support Agent** helps with bugs, errors, and technical problems (has access to system tools)
4. **General FAQ Agent** answers common questions about the product

## Key Takeaway

Handoffs are like a call center transfer — the triage agent figures out who should handle the call, then passes full context to the specialist. Each specialist has their own tools and expertise.

## Run

Open `customer_support_triage.ipynb` and run all cells. Try different customer messages to see routing in action.
