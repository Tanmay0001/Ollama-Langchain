# LLM Engineering Playground

> Local LLM experimentation environment built with Ollama and LangChain  covering tool calling, multimodal reasoning and agent style orchestration.

---

## Overview

This project is a hands on LLM engineering sandbox that demonstrates how modern AI systems are architected using local model deployment, structured tool execution and orchestration frameworks. It is designed to mirror production-grade AI engineering practices in a self contained environment.

---

## System Architecture

```
          User Input
              │
              ▼
   ┌─────────────────────┐
   │  LangChain Layer    │
   │  Prompt Management  │
   │  Tool Routing       │
   │  Chain/Agent Logic  │
   └──────┬──────┬───────┘
          │      │      │
          ▼      ▼      ▼
    Ollama    Tool     LLaVA
    Models  Executor  Vision
          │      │      │
          └──────┴──────┘
                 │
          Structured Output
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| LLM Runtime | [Ollama](https://ollama.com) |
| Orchestration | [LangChain](https://langchain.com) |
| Language | Python 3.x |
| Environment | Jupyter Notebooks |
| Models | LLaMA 3.1, Qwen 2.5, Gemma 2, LLaVA |

---

## Project Structure

```
.
├── app.ipynb                # Base setup and initial experiments
├── ollama_api.ipynb         # Ollama generate, chat and streaming APIs
├── tool_calling.ipynb       # Function calling system design
├── langchain_ollama.ipynb   # LangChain + Ollama integration
├── Modelfile                # Custom model configuration
└── chicago.jpg              # Multimodal image input for vision tests
```

---

## Features

### Local LLM Inference
Deployed and tested multiple models locally via Ollama LLaMA 3.1, Qwen 2.5, Gemma 2 and LLaVA. Implemented both `generate()` and `chat()` APIs with low latency local inference.

### Streaming Response Pipeline
Built token by token streaming output for real time conversational UX, simulating production chatbot responsiveness without API dependency.

### Tool Calling / Function Execution Engine
Designed a schema driven tool execution framework where the LLM decides when to invoke a tool, Python executes the function and results are fed back into the model context mirroring agentic AI system design.

### Custom Model Behavior via Modelfile
Configured custom LLM personalities using Ollama's Modelfile — system prompt tuning, temperature control, response formatting and task specific behavior shaping.

### Multimodal AI (Vision + Language)
Used LLaVA to process image inputs alongside text including caption generation and visual reasoning experiments, demonstrating an early stage multimodal pipeline.

### LangChain Orchestration
Integrated LangChain with Ollama for chaining workflows, message based chat pipelines3 and a scalable foundation for agent-based system design.

---

## Key Concepts Demonstrated

- Local first LLM deployment
- Prompt engineering and system design
- Tool calling and function routing architecture
- Multimodal AI pipeline (vision + language)
- LLM orchestration patterns — chains, tools and memory
- Agent style reasoning workflows
- Custom model behavior configuration

---

## Planned Enhancements

- [ ] RAG pipeline with PDF ingestion and vector database
- [ ] FastAPI backend exposing LLM services
- [ ] LangGraph style multi step agent workflows
- [ ] React/Next.js web UI for chat interface
- [ ] Multi model routing with intelligent model selection

---

## Author

**Tanmay** — AI / LLM Engineering Practitioner

Focus: Local LLM systems · RAG · Tool Calling Architectures · Agentic AI
