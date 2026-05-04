# Project 3: Multi-Language Content Pipeline

## What You'll Learn

| Concept | Description |
|---------|-------------|
| **output_type** | Forcing structured Pydantic output from agents |
| **Context** | Injecting shared state/dependencies into agents and tools |
| **Agent[ContextType]** | Type-safe context binding |
| **Chaining results** | Feeding one agent's structured output into the next |

## The Problem

You run a content agency that takes a topic, generates a blog post in English, translates it to multiple languages, and produces a structured content package with metadata. You need structured output at each stage to feed into the next.

## How It Works

```
Topic → Content Creator → Translator (as_tool) → Package Builder
         (English post)    (Hindi, Spanish)        (structured output)
```

1. **Content Creator** writes a blog post and returns structured output (title, body, tags)
2. **Translator** agents translate the content to Hindi and Spanish
3. **Package Builder** assembles everything into a final structured content package with metadata

## Key Takeaway

`output_type` gives you typed Python objects instead of raw text. Combined with context injection, you can build type-safe, multi-stage pipelines where each agent's structured output feeds cleanly into the next.

## Run

Open `content_pipeline.ipynb` and run all cells. Change the topic and target languages as desired.
