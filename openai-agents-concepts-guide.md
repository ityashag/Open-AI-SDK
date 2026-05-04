# OpenAI Agents SDK Complete Concepts Guide
## From Zero to Advanced — Everything You Need to Know

---

## Table of Contents
1. [The Big Picture](#the-big-picture)
2. [Agents](#agents)
3. [Runner — Running Agents](#runner)
4. [Function Tools](#function-tools)
5. [Hosted Tools](#hosted-tools)
6. [Handoffs](#handoffs)
7. [Agents as Tools (Manager Pattern)](#agents-as-tools)
8. [Output Types — Structured Output](#output-types)
9. [Context — Dependency Injection](#context)
10. [Guardrails](#guardrails)
11. [Sessions — Memory Across Turns](#sessions)
12. [Streaming](#streaming)
13. [Dynamic Instructions](#dynamic-instructions)
14. [Lifecycle Hooks](#lifecycle-hooks)
15. [Human in the Loop](#human-in-the-loop)
16. [Tracing](#tracing)
17. [Using Different Models](#different-models)
18. [Multi-Agent Patterns — When to Use What](#multi-agent-patterns)
19. [Common Pitfalls and Fixes](#pitfalls)
20. [Quick Reference Cheat Sheet](#cheat-sheet)

---

## 1. The Big Picture {#the-big-picture}

The OpenAI Agents SDK is a **lightweight, Python-first framework** for building multi-agent workflows. Think of it as wiring up a team of AI specialists who can talk to each other, use tools, and hand off work — all with minimal code.

**Real-life analogy:** A hospital reception desk — patients arrive, a triage nurse routes them to the right specialist (cardiologist, dermatologist, surgeon), and each specialist has their own tools and expertise.

**The core primitives:**

| Primitive | What It Is | Real Life |
|-----------|-----------|-----------|
| **Agent** | An LLM with a name, instructions, and tools | A specialist on the team |
| **Runner** | The engine that runs the agent loop | The shift manager |
| **Tool** | A function the agent can call | A stethoscope, X-ray machine |
| **Handoff** | Passing control to another agent | "Let me transfer you to billing" |
| **Guardrail** | Input/output safety check | The security guard at the door |
| **Session** | Memory that persists across turns | The patient's medical file |

**The formula:** Agent(instructions + tools + handoffs) → Runner.run() → Result

---

## 2. Agents {#agents}

An agent is an **LLM configured with a name, instructions, and optional tools/handoffs**.

**Real-life analogy:** Hiring a specialist. You give them a name tag (name), a job description (instructions), and equipment (tools).

### All Agent Parameters

```python
from agents import Agent, ModelSettings

agent = Agent(
    # REQUIRED
    name="Research Assistant",                         # Display name
    instructions="You help users find information...", # System prompt

    # OPTIONAL — Tools & Delegation
    tools=[search_tool, calc_tool],    # Tools the agent can use
    handoffs=[billing_agent, tech_agent],  # Agents it can hand off to
    mcp_servers=[my_mcp_server],       # MCP servers for additional tools

    # OPTIONAL — Model & Output
    model="gpt-4o",                    # Which model to use (default: gpt-4o)
    model_settings=ModelSettings(      # Fine-tune model behavior
        temperature=0.5,
        top_p=1.0,
        tool_choice="auto",           # "auto", "required", "none", or tool name
    ),
    output_type=MyPydanticModel,       # Force structured output

    # OPTIONAL — Safety
    input_guardrails=[my_guardrail],   # Validate input before processing
    output_guardrails=[my_guardrail],  # Validate output after processing

    # OPTIONAL — Advanced
    handoff_description="Handles billing questions",  # Hint for when to hand off
    hooks=MyAgentHooks(),              # Lifecycle event callbacks
)
```

### Tips for Writing Good Agents

**Name:** Keep it descriptive. "Billing Specialist" is better than "Agent2". Other agents see this name during handoffs.

**Instructions:** Write them like a job brief. Be specific about what the agent should and shouldn't do. Include edge cases — "If you don't know, say so" prevents hallucination.

**Handoff Description:** This is what OTHER agents see when deciding whether to hand off to this agent. Write it like a Yellow Pages listing — "Handles all billing, invoicing, and payment questions."

---

## 3. Runner — Running Agents {#runner}

The Runner is the **engine that executes the agent loop**. It calls the LLM, processes tool calls, handles handoffs, and keeps going until a final output is produced.

**Real-life analogy:** A shift manager at a call center — receives a call, routes it to the right person, checks if they're done, and loops back if more work is needed.

### Three Ways to Run

```python
from agents import Agent, Runner

agent = Agent(name="Assistant", instructions="Be helpful.")

# 1. Async (recommended for production)
result = await Runner.run(agent, "What is 2+2?")
print(result.final_output)

# 2. Sync (convenient for scripts & notebooks)
result = Runner.run_sync(agent, "What is 2+2?")
print(result.final_output)

# 3. Streaming (real-time token-by-token output)
result = Runner.run_streamed(agent, "Tell me a story")
async for event in result.stream_events():
    print(event)
```

### The Agent Loop

```
User Input → LLM Call → Output?
                          ├── Final text → DONE (return result)
                          ├── Tool calls → Execute tools → Loop back to LLM
                          └── Handoff → Switch agent → Loop back to LLM
```

The loop continues until:
- The LLM returns a final output (text with no tool calls)
- `max_turns` is exceeded (raises `MaxTurnsExceeded`)

### Key Result Properties

```python
result = await Runner.run(agent, "Hello")

result.final_output       # The agent's final text/structured response
result.last_response_id   # ID for chaining conversations
result.to_input_list()    # Convert to input for next turn (manual memory)
result.new_items          # All items produced during the run
```

---

## 4. Function Tools {#function-tools}

Any Python function can become a tool using the `@function_tool` decorator. The SDK auto-generates the schema from your function signature and docstring.

**Real-life analogy:** Teaching a colleague to use a calculator. You show them the buttons (parameters) and what it returns (output).

### Basic Function Tool

```python
from agents import Agent, function_tool

@function_tool
def get_weather(city: str) -> str:
    """Get the current weather for a city.

    Args:
        city: The name of the city to check weather for.
    """
    # In real life, call a weather API
    return f"The weather in {city} is 25°C and sunny"

agent = Agent(
    name="Weather Bot",
    instructions="Help users check the weather.",
    tools=[get_weather],
)
```

### Key Rules for Function Tools

1. **Name** = function name (or use `@function_tool(name_override="custom_name")`)
2. **Description** = docstring (or use `description_override`)
3. **Schema** = auto-generated from type hints
4. **Async OK** — functions can be `async def`
5. **Context access** — first param can be `RunContextWrapper` to access context

### Function Tool with Context

```python
from agents import function_tool, RunContextWrapper
from typing import Any

@function_tool
def lookup_user(ctx: RunContextWrapper[Any], user_id: str) -> str:
    """Look up a user by their ID."""
    db = ctx.context.database  # Access injected dependencies
    return db.get_user(user_id)
```

### Handling Errors

```python
@function_tool
def divide(a: float, b: float) -> str:
    """Divide two numbers."""
    if b == 0:
        return "Error: Cannot divide by zero"  # Return error as string
    return str(a / b)
```

Return errors as strings, not exceptions. The LLM reads the error and adjusts its approach.

---

## 5. Hosted Tools {#hosted-tools}

OpenAI provides built-in hosted tools that run server-side — no local code needed.

### Available Hosted Tools

```python
from agents import Agent, WebSearchTool, FileSearchTool, CodeInterpreterTool

agent = Agent(
    name="Research Assistant",
    tools=[
        WebSearchTool(),                          # Search the web
        FileSearchTool(                           # Search your Vector Stores
            vector_store_ids=["vs_abc123"],
            max_num_results=5,
        ),
        CodeInterpreterTool(),                    # Run Python in sandbox
    ],
)
```

| Tool | What It Does | When to Use |
|------|-------------|-------------|
| **WebSearchTool** | Searches the web via OpenAI | Real-time info, current events |
| **FileSearchTool** | Searches your Vector Stores (RAG) | Your own documents/knowledge base |
| **CodeInterpreterTool** | Runs Python in a sandbox | Data analysis, calculations |
| **ImageGenerationTool** | Generates images from prompts | Creative/visual tasks |
| **HostedMCPTool** | Connects to remote MCP servers | External service integrations |

---

## 6. Handoffs {#handoffs}

A handoff **transfers conversation control** from one agent to another. The receiving agent gets the full conversation history and takes over.

**Real-life analogy:** A customer calls support → receptionist answers → "Let me transfer you to our billing department" → billing agent takes over the call.

### Basic Handoff

```python
from agents import Agent

billing_agent = Agent(
    name="Billing Agent",
    instructions="You handle all billing and payment questions.",
    handoff_description="Handles billing, invoicing, and payment issues",
)

tech_agent = Agent(
    name="Tech Support",
    instructions="You help with technical issues and troubleshooting.",
    handoff_description="Handles technical problems and bugs",
)

triage_agent = Agent(
    name="Triage Agent",
    instructions=(
        "You are the first point of contact. "
        "Route billing questions to the Billing Agent. "
        "Route technical issues to Tech Support."
    ),
    handoffs=[billing_agent, tech_agent],
)
```

### Customized Handoff

```python
from agents import Agent, handoff, RunContextWrapper

def on_escalation(ctx: RunContextWrapper[None]):
    print("⚠️ Customer was escalated!")

escalation_agent = Agent(name="Escalation Agent", instructions="...")

custom_handoff = handoff(
    agent=escalation_agent,
    tool_name_override="escalate_to_manager",
    tool_description_override="Escalate angry or unresolved customers",
    on_handoff=on_escalation,
)

agent = Agent(
    name="Support Agent",
    handoffs=[custom_handoff],
)
```

### Handoff with Input Data

```python
from pydantic import BaseModel
from agents import Agent, handoff, RunContextWrapper

class EscalationData(BaseModel):
    reason: str
    priority: str

async def on_escalation(ctx: RunContextWrapper[None], input_data: EscalationData):
    print(f"Escalated: {input_data.reason} (Priority: {input_data.priority})")

escalation_handoff = handoff(
    agent=escalation_agent,
    on_handoff=on_escalation,
    input_type=EscalationData,
)
```

### When to Use Handoffs vs Agents-as-Tools

| Feature | Handoffs | Agents as Tools |
|---------|----------|-----------------|
| Control | Transfers to new agent | Manager keeps control |
| History | Full conversation passed | Only the sub-task input |
| Pattern | Decentralized (peer-to-peer) | Centralized (manager) |
| Best for | Routing / triage | Orchestration / multi-step |

---

## 7. Agents as Tools (Manager Pattern) {#agents-as-tools}

Instead of handing off control, a **manager agent invokes specialist agents as tools** and retains control of the conversation.

**Real-life analogy:** A project manager who doesn't hand off the client. Instead, they ask the designer "make a logo", ask the copywriter "write the tagline", collect both results, and present them to the client.

```python
from agents import Agent

researcher = Agent(
    name="Researcher",
    instructions="You research topics thoroughly and return factual summaries.",
)

writer = Agent(
    name="Writer",
    instructions="You write engaging, clear content based on provided research.",
)

manager = Agent(
    name="Content Manager",
    instructions=(
        "You manage content creation. "
        "Use the researcher to gather facts, then the writer to create content."
    ),
    tools=[
        researcher.as_tool(
            tool_name="research",
            tool_description="Research a topic and return key facts",
        ),
        writer.as_tool(
            tool_name="write_content",
            tool_description="Write polished content from research notes",
        ),
    ],
)
```

### Key Difference from Handoffs

With `as_tool()`, the manager **stays in control**. The sub-agent runs, returns its output, and the manager continues. With handoffs, control is **transferred** and the original agent is done.

---

## 8. Output Types — Structured Output {#output-types}

Force agents to return structured data using Pydantic models (or any type supported by Pydantic `TypeAdapter`).

**Real-life analogy:** Instead of asking "tell me about the meeting", you hand them a form to fill in — date, attendees, action items.

```python
from pydantic import BaseModel
from typing import List
from agents import Agent

class ResearchReport(BaseModel):
    title: str
    summary: str
    key_findings: List[str]
    confidence: float  # 0.0 to 1.0

agent = Agent(
    name="Research Agent",
    instructions="Research topics and produce structured reports.",
    output_type=ResearchReport,
)

result = Runner.run_sync(agent, "Research the latest trends in AI agents")
report = result.final_output  # This is a ResearchReport object
print(report.title)
print(report.key_findings)
```

**Why use this?** Without `output_type`, you get raw text. With it, you get a typed Python object you can use programmatically — pass to APIs, save to databases, feed to other agents.

---

## 9. Context — Dependency Injection {#context}

Context is a **grab bag of dependencies and state** you pass into `Runner.run()` that every agent, tool, and handoff can access.

**Real-life analogy:** The shared Google Drive that everyone on the team has access to — databases, configs, user info.

```python
from dataclasses import dataclass
from agents import Agent, Runner, RunContextWrapper, function_tool

@dataclass
class AppContext:
    user_name: str
    user_id: str
    is_premium: bool
    db_connection: object  # Your database

@function_tool
def get_user_orders(ctx: RunContextWrapper[AppContext], limit: int = 5) -> str:
    """Fetch recent orders for the current user."""
    db = ctx.context.db_connection
    user = ctx.context.user_id
    return str(db.get_orders(user, limit))

agent = Agent[AppContext](
    name="Order Assistant",
    instructions="Help users with their orders.",
    tools=[get_user_orders],
)

# Pass context when running
ctx = AppContext(user_name="Rahul", user_id="u_123", is_premium=True, db_connection=db)
result = await Runner.run(agent, "Show my recent orders", context=ctx)
```

**Key point:** Context is type-safe. `Agent[AppContext]` means this agent expects an `AppContext` object.

---

## 10. Guardrails {#guardrails}

Guardrails are **safety checks** that validate input before an agent processes it, or output after it's produced. They run in parallel with agent execution for speed.

**Real-life analogy:** Airport security — checks your bag (input) before you board, and customs checks what you're carrying out (output).

### Input Guardrail

```python
from pydantic import BaseModel
from agents import (
    Agent, Runner, GuardrailFunctionOutput,
    InputGuardrailTripwireTriggered, RunContextWrapper,
    TResponseInputItem, input_guardrail,
)

class SafetyCheck(BaseModel):
    is_harmful: bool
    reasoning: str

guardrail_agent = Agent(
    name="Safety Checker",
    instructions="Check if input contains harmful or inappropriate content.",
    output_type=SafetyCheck,
)

@input_guardrail
async def safety_guardrail(
    ctx: RunContextWrapper[None],
    agent: Agent,
    input: str | list[TResponseInputItem],
) -> GuardrailFunctionOutput:
    result = await Runner.run(guardrail_agent, input, context=ctx.context)
    return GuardrailFunctionOutput(
        output_info=result.final_output,
        tripwire_triggered=result.final_output.is_harmful,
    )

agent = Agent(
    name="Customer Support",
    instructions="Help customers with their questions.",
    input_guardrails=[safety_guardrail],
)

# Usage
try:
    result = await Runner.run(agent, "Some potentially harmful input")
except InputGuardrailTripwireTriggered:
    print("Input was blocked by guardrail!")
```

### Guardrail Boundaries

| Type | When It Runs | Scope |
|------|-------------|-------|
| **Input guardrails** | Before the **first** agent processes | Only on initial input |
| **Output guardrails** | After the **last** agent finishes | Only on final output |
| **Tool guardrails** | Before/after each function tool call | Every tool invocation |

---

## 11. Sessions — Memory Across Turns {#sessions}

Sessions give agents **persistent memory** across multiple conversation turns. No manual state management needed.

**Real-life analogy:** A doctor's patient file — every visit, the doctor reads your history before starting, and writes notes after. Next visit, they remember everything.

### Quick Start with SQLiteSession

```python
from agents import Agent, Runner, SQLiteSession

agent = Agent(
    name="Study Buddy",
    instructions="Help users study. Remember what topics they've covered.",
)

session = SQLiteSession("student_123")

# Turn 1
result = await Runner.run(agent, "I'm studying Python decorators", session=session)
print(result.final_output)

# Turn 2 — agent remembers the previous turn!
result = await Runner.run(agent, "Give me a quiz on what we covered", session=session)
print(result.final_output)
```

### How Sessions Work

1. **Before each run:** Runner retrieves conversation history from the session
2. **After each run:** All new items (user input, assistant responses, tool calls) are stored
3. **Next run:** History is prepended to input — agent has full context

### Built-in Session Implementations

| Session Type | Storage | Best For |
|-------------|---------|----------|
| `SQLiteSession` | Local SQLite file | Development, prototyping |
| `RedisSession` | Redis server | Production, multi-server |
| `SQLAlchemySession` | Any SQL database | Production, existing DB |

### Memory Strategies Comparison

| Strategy | How | When |
|----------|-----|------|
| **Sessions** | Automatic, SDK-managed | Multi-turn conversations |
| `result.to_input_list()` | Manual, append to next run | Simple 2-3 turn scripts |
| `previous_response_id` | OpenAI server-managed | OpenAI Responses API users |

---

## 12. Streaming {#streaming}

Get **real-time, token-by-token** output instead of waiting for the complete response.

```python
from agents import Agent, Runner

agent = Agent(name="Storyteller", instructions="Tell engaging stories.")

result = Runner.run_streamed(agent, "Tell me a story about a brave robot")
async for event in result.stream_events():
    if event.type == "raw_response_event":
        continue  # Skip raw events
    print(event)
```

**When to use:** User-facing apps where you want the text to appear as it's generated (like ChatGPT's typing effect).

---

## 13. Dynamic Instructions {#dynamic-instructions}

Instead of static instructions, generate them at runtime based on context.

**Real-life analogy:** Instead of a fixed script, the agent gets a personalized briefing before each call — "This is Rahul, he's a premium customer, be extra helpful."

```python
from agents import Agent, RunContextWrapper

def dynamic_instructions(
    context: RunContextWrapper[AppContext],
    agent: Agent[AppContext],
) -> str:
    user = context.context
    base = "You are a helpful assistant. "
    if user.is_premium:
        base += "This is a premium customer — go above and beyond. "
    base += f"The user's name is {user.user_name}."
    return base

agent = Agent[AppContext](
    name="Support Agent",
    instructions=dynamic_instructions,
)
```

---

## 14. Lifecycle Hooks {#lifecycle-hooks}

Hooks let you **observe and react** to events during agent execution — logging, metrics, pre-fetching data.

```python
from agents import Agent, RunHooks, Runner

class LoggingHooks(RunHooks):
    async def on_agent_start(self, context, agent):
        print(f"🚀 Starting: {agent.name}")

    async def on_tool_start(self, context, agent, tool):
        print(f"🔧 Tool called: {tool.name}")

    async def on_handoff(self, context, from_agent, to_agent):
        print(f"🔄 Handoff: {from_agent.name} → {to_agent.name}")

    async def on_agent_end(self, context, agent, output):
        print(f"✅ Finished: {agent.name}")

result = await Runner.run(agent, "Hello", hooks=LoggingHooks())
```

### Two Hook Scopes

| Scope | Attached To | Observes |
|-------|------------|----------|
| **RunHooks** | `Runner.run(hooks=...)` | Entire run including handoffs |
| **AgentHooks** | `Agent(hooks=...)` | Only that specific agent |

---

## 15. Human in the Loop {#human-in-the-loop}

Pause execution and ask for human approval before continuing — especially useful for destructive actions.

**Real-life analogy:** A bank that calls you to confirm before a large transfer.

The SDK supports this through **interruptions and approvals**:

```python
from agents import Agent, Runner

result = await Runner.run(agent, "Delete all temporary files", session=session)

if result.interruptions:
    state = result.to_state()
    # Show to human for approval
    for interruption in result.interruptions:
        print(f"Agent wants to: {interruption}")
        state.approve(interruption)  # or state.reject(interruption)
    # Resume with approved actions
    result = await Runner.run(agent, state, session=session)
```

---

## 16. Tracing {#tracing}

Built-in tracing for **visualizing, debugging, and monitoring** agent workflows.

```python
from agents import Agent, Runner, trace

# Automatic tracing — just run your agent
result = await Runner.run(agent, "Hello")

# Custom trace spans
with trace("my-custom-workflow"):
    result1 = await Runner.run(agent_a, "Step 1")
    result2 = await Runner.run(agent_b, "Step 2")
```

Traces are sent to the **OpenAI dashboard** where you can view the full execution tree — every LLM call, tool invocation, and handoff.

**What you can see:**
- Full agent execution timeline
- Token usage per call
- Tool inputs and outputs
- Handoff chains
- Errors and retries

---

## 17. Using Different Models {#different-models}

Different agents can use different models based on task complexity and cost.

```python
from agents import Agent

# Fast & cheap — for simple routing
triage = Agent(
    name="Triage",
    model="gpt-4o-mini",
    instructions="Route users to the right agent.",
)

# Smart & powerful — for complex analysis
analyst = Agent(
    name="Analyst",
    model="gpt-4o",
    instructions="Perform deep analysis on data.",
)
```

### Model Settings

```python
from agents import Agent, ModelSettings

agent = Agent(
    name="Creative Writer",
    model="gpt-4o",
    model_settings=ModelSettings(
        temperature=0.9,    # High creativity
        top_p=0.95,
        tool_choice="auto", # Let model decide when to use tools
    ),
)
```

**Temperature guide:** 0 = deterministic/factual, 0.5 = balanced, 1.0 = creative/random.

---

## 18. Multi-Agent Patterns {#multi-agent-patterns}

### Pattern 1: Triage → Specialists (Handoffs)

```
User → Triage Agent → Billing Agent
                    → Tech Agent
                    → Sales Agent
```

**When:** User intent determines which specialist handles the request. Each specialist works independently.

### Pattern 2: Manager → Workers (Agents as Tools)

```
User → Manager Agent ──calls──→ Researcher
                      ──calls──→ Writer
                      ──calls──→ Editor
                      → Returns combined result
```

**When:** A single orchestrator needs to coordinate multiple sub-tasks and combine results.

### Pattern 3: Pipeline (Sequential Handoffs)

```
User → Research Agent → handoff → Analysis Agent → handoff → Report Agent
```

**When:** Work flows through stages, each building on the previous.

### Choosing the Right Pattern

| Need | Pattern | Why |
|------|---------|-----|
| Route user to right team | Triage + Handoffs | Each specialist is independent |
| Coordinate multiple subtasks | Manager + as_tool | Manager combines results |
| Step-by-step pipeline | Sequential handoffs | Each stage builds on previous |
| Mix of routing and coordination | Hybrid | Triage hands off to a manager |

---

## 19. Common Pitfalls and Fixes {#pitfalls}

| Pitfall | Cause | Fix |
|---------|-------|-----|
| Agent loops forever | No `max_turns` set | Pass `max_turns` to `Runner.run()` |
| Handoff not triggered | Unclear instructions | Be explicit: "If the user asks about X, hand off to Y" |
| Tool not called | Tool description too vague | Write clear docstrings with args descriptions |
| Guardrail not firing | Guardrail on wrong agent | Input guardrails run only on the FIRST agent |
| Session not saving | Mixing session with `previous_response_id` | Pick ONE memory strategy per conversation |
| `MaxTurnsExceeded` | Agent stuck in tool-call loop | Increase `max_turns` or simplify tools |
| Structured output fails | Pydantic model too complex | Simplify model, use `Optional` fields, add descriptions |
| Import error `from agents import ...` | Wrong package installed | Install `openai-agents` not `openai` |

---

## 20. Quick Reference Cheat Sheet {#cheat-sheet}

### Agent Creation
```python
Agent(name, instructions, model, tools, handoffs, output_type,
      input_guardrails, output_guardrails, model_settings, hooks,
      handoff_description, mcp_servers)
```

### Running Agents
```python
result = await Runner.run(agent, input, context, session, max_turns, hooks)
result = Runner.run_sync(agent, input, context, session, max_turns)
result = Runner.run_streamed(agent, input, context, session, max_turns)
```

### Function Tools
```python
@function_tool
def my_tool(arg: str) -> str:
    """Description of what this tool does.
    Args:
        arg: What this argument is.
    """
    return "result"
```

### Handoffs
```python
# Simple
agent = Agent(handoffs=[other_agent])

# Custom
from agents import handoff
agent = Agent(handoffs=[
    handoff(agent=other_agent, on_handoff=callback, input_type=MyModel)
])
```

### Agents as Tools
```python
agent = Agent(tools=[
    other_agent.as_tool(tool_name="expert", tool_description="Does X")
])
```

### Output Types
```python
agent = Agent(output_type=MyPydanticModel)
result.final_output  # → MyPydanticModel instance
```

### Sessions
```python
from agents import SQLiteSession
session = SQLiteSession("conversation_id")
result = await Runner.run(agent, "Hello", session=session)
```

### Guardrails
```python
from agents import input_guardrail, GuardrailFunctionOutput

@input_guardrail
async def my_guard(ctx, agent, input) -> GuardrailFunctionOutput:
    return GuardrailFunctionOutput(tripwire_triggered=False)

agent = Agent(input_guardrails=[my_guard])
```

### Context
```python
agent = Agent[MyContext](...)
result = await Runner.run(agent, "Hello", context=my_context_obj)
```

### Environment Variables
```python
import os
os.environ["OPENAI_API_KEY"] = "sk-..."
```

---

## OpenAI Agents SDK vs CrewAI — Quick Comparison

| Feature | OpenAI Agents SDK | CrewAI |
|---------|------------------|--------|
| **Core unit** | Agent | Agent + Task + Crew |
| **Orchestration** | Handoffs / as_tool() | Sequential / Hierarchical Process |
| **Tools** | @function_tool + hosted tools | crewai_tools + custom |
| **Memory** | Sessions (SQLite, Redis, etc.) | memory=True flag |
| **Safety** | Guardrails (input/output/tool) | Human feedback only |
| **Structured output** | output_type (Pydantic) | output_pydantic on Task |
| **Learning curve** | Python-native, minimal abstractions | More abstractions (Task, Crew, Process) |
| **Tracing** | Built-in (OpenAI dashboard) | AgentOps integration |

---

## Everything You Learned — The Complete Journey

```
The Journey:
Hospital Analogy → Core Primitives → First Agent
→ Function Tools → Hosted Tools → Handoffs (Triage Pattern)
→ Agents as Tools (Manager Pattern) → Structured Output
→ Context Injection → Guardrails → Sessions (Memory)
→ Streaming → Dynamic Instructions → Hooks
→ Human in Loop → Tracing → Multi-Agent Patterns
→ THIS GUIDE!
```

You now understand every building block of the OpenAI Agents SDK.
Time to build real multi-agent systems. Let's go!
