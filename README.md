<div align="center">

# CYBERYAN

### AI Engineer · Senior Backend Developer

**Building intelligent applications, reliable backend systems and AI-powered automation.**

[![Telegram](https://img.shields.io/badge/Telegram-161B22?style=for-the-badge&logo=telegram&logoColor=26A5E4)](https://t.me/Cyb3rJ4N)
[![Email](https://img.shields.io/badge/Email-161B22?style=for-the-badge&logo=gmail&logoColor=EA4335)](mailto:ioan.cybulski@gmail.com)

</div>

---

## Engineering Profile

I am a software engineer with 12+ years of commercial development experience, combining backend architecture and full-stack development with applied AI engineering.

My background spans payment processing, affiliate platforms, service management, e-commerce, monitoring systems and business automation. I have worked across the software development lifecycle: architecture, API design, implementation, integrations, database optimization, deployment, legacy modernization and production maintenance.

My current focus is on building AI-powered products around large language models: conversational systems, intelligent assistants, local inference, context management, retrieval-augmented generation and persistent memory. I also work on learning-based game AI, including reinforcement learning and simulation-based evaluation of autonomous agents.

I approach AI as a software engineering problem. A useful AI application needs more than a model API: it needs reliable data flows, thoughtful context construction, persistent state, predictable integrations, clear failure handling and maintainable infrastructure.

## What I Build

- **AI applications & assistants** — conversational interfaces, Telegram bots, specialized assistants and character-based AI experiences.
- **LLM integration** — cloud model APIs and locally hosted language models, prompt construction, model configuration and inference workflows.
- **Context & memory systems** — session history, persistent user facts, semantic retrieval and dynamic context enrichment.
- **Learning-based game AI** — reinforcement learning, neural-network policies, league-based training and competitive agent evaluation.
- **Backend platforms** — modular applications, REST APIs, administrative systems, CRM and business logic.
- **Business automation** — external service integrations, webhooks, notifications, asynchronous processing and operational tooling.
- **Data-driven software** — SQL optimization, search, caching, analytics and reporting.

## AI Engineering

| Domain | Technical focus |
| :--- | :--- |
| LLM integration | OpenAI API, DeepSeek API, Ollama, Qwen |
| Conversational AI | System prompts, persona design, dialogue state, contextual responses |
| Context engineering | Prompt composition, bounded conversation history, session management, retrieved context |
| RAG & retrieval | Embeddings, semantic similarity, vector retrieval, lexical fallback, relevance filtering |
| Persistent memory | Long-term user facts, shared and character-specific memories, deduplication |
| Structured generation | JSON Schema, structured fact extraction, application-side parsing |
| Inference | Local model hosting, generation parameters, context budgets, CPU/GPU resource-aware design |
| Response reliability | Output validation, repetition detection, retry strategies, graceful fallbacks |
| Integration & delivery | FastAPI, REST APIs, Telegram Bot API, async HTTP, NDJSON response delivery |
| Diagnostics | Generation and retrieval latency logging, regression checks, debugging dialogue behavior |

## Applied Machine Learning & Game AI

| Domain | Technical focus |
| :--- | :--- |
| Reinforcement learning | PPO, actor-critic policies, rollout-based training |
| Game AI | Autonomous decision-making, simulation-based training |
| League-based training | Successive model generations, historical opponents, weighted opponent pools |
| Imitation learning | Demonstration collection and behavior-cloning training configurations |
| Experiment tracking | Model checkpoints, reproducible seeds, match logs and evaluation reports |
| Model evaluation | Baseline comparisons, head-to-head matches, candidate selection, scenario variation |

## Selected Work

### AI Characters — Local Conversational AI & Memory System

> Personal R&D prototype exploring persistent memory, semantic retrieval and character-driven LLM conversations.

A local conversational application designed to explore how AI assistants can maintain distinct personas and recall relevant information across conversations without continually expanding the prompt.

**Technical implementation**

- Modular Python / FastAPI backend with a separate browser interface.
- Local Qwen inference through Ollama.
- Configurable character system prompts and separate conversation sessions.
- SQLite-backed message history and persistent memory notes.
- Separate character-specific memories and shared user facts.
- Automatic fact extraction using LLM-generated structured JSON in a background task.
- Embeddings stored in SQLite, cosine similarity scoring and configurable relevance thresholds.
- Lexical retrieval fallback when the embedding service is unavailable.
- Memory deduplication using exact matching and semantic similarity.
- CPU-based embedding inference designed to reduce competition for GPU memory.
- Dynamic prompt enrichment with selected memories and dialogue state.
- Response cleanup, duplicate detection and regeneration logic.
- JSON and buffered NDJSON chat endpoints with retrieval and generation timings.
- Docker Compose environment for local development.

**Stack:** Python · FastAPI · Ollama · Qwen · SQLite · Embeddings · Docker · JavaScript

**Status:** Local experimental prototype; repository and demo to be published after cleanup.

### AI Assistants & Telegram Automation

LLM-integrated assistants and Telegram bots developed for service-oriented business workflows.

- Cloud LLM API integration and dialogue handling.
- System prompt configuration and conversation context management.
- Backend services for processing incoming messages and automating interactions.
- Delivery of project-specific solutions for service and repair businesses.

**Stack:** Python · FastAPI · OpenAI API · DeepSeek API · REST APIs · Telegram Bot API

### Competitive Game AI — League-Based Reinforcement Learning

> Experimental game AI research project exploring autonomous decision-making and competitive gameplay through two iterations of a neural-network agent.

Developed and experimentally trained game-playing agents in a Godot-based simulation, intended to compete against human players in a future game release.

**Technical implementation**

- V5: PPO-style actor-critic training using Stable-Baselines3, PyTorch and Gymnasium.
- Successive agent generations, weighted opponent pools and historical model checkpoints.
- Candidate evaluation against baseline bots and previous policy versions.
- Scenario variation across map configurations, factions and match conditions.
- V6: PyTorch actor-critic architecture with a separate policy and value components.
- Gameplay demonstration collection and behavior-cloning training configuration.
- Parallel simulation workers, rollout collection and resumable model checkpoints.
- Evaluation reports, match logs, simulation fingerprints and JSON model-weight exports for game integration.

**Experimental work:** Multiple generations of trained agents, iterative model refinement, saved checkpoints and competitive evaluation across different game scenarios.

**Stack:** Python · PyTorch · Stable-Baselines3 · Gymnasium · NumPy · Godot

**Status:** Experimental game AI prototype. The game and its AI systems are currently in active development.

### Commercial Backend Engineering

| Project domain | Engineering contribution |
| :--- | :--- |
| Payment processing | REST APIs, payment integrations, administration, business logic and server configuration |
| Affiliate platforms | Backend modules, partner integrations, statistics, reporting and performance optimization |
| Monitoring systems | Website and server checks, HTTP/Ping/Selenium workflows, notifications, webhooks and service integrations |
| Service management | Customer and order workflows, administrative interfaces, CRM-like modules and APIs |
| E-commerce | Store and administration features, search and third-party integrations |

Commercial source code is not included in this public portfolio.

## Technology Stack

### AI & Python

`Python` · `FastAPI` · `OpenAI API` · `DeepSeek API` · `Ollama` · `Qwen` · `Embeddings` · `RAG` · `Pydantic` · `HTTPX`

### Machine Learning & Game AI

`PyTorch` · `Stable-Baselines3` · `Gymnasium` · `NumPy` · `PPO` · `Actor-Critic` · `Reinforcement Learning` · `Godot`

### Backend & API Engineering

`PHP 7/8` · `Laravel` · `Symfony` · `Zend Framework` · `Node.js` · `Go` · `REST API` · `Webhooks` · `Telegram Bot API`

### Frontend

`JavaScript ES6+` · `Vue.js` · `Inertia.js` · `Alpine.js` · `HTML` · `CSS`

### Databases, Search & Caching

`PostgreSQL` · `MySQL` · `MariaDB` · `SQLite` · `MongoDB` · `ClickHouse` · `Elasticsearch` · `Redis` · `Memcached`

### Messaging & Background Processing

`RabbitMQ` · `Apache Kafka` · `Background Tasks` · `Event-Driven Integrations`

### Infrastructure & Delivery

`Linux` · `Docker` · `Docker Compose` · `Nginx` · `Apache` · `AWS EC2` · `AWS S3` · `AWS RDS` · `Kubernetes` · `GitHub Actions` · `Jenkins`

### Development Tools

`Git` · `GitHub` · `GitLab` · `Bitbucket` · `Postman` · `Selenium` · `Jira` · `Trello`

## Engineering Interests

Areas I am interested in exploring further:

- Tool-using AI agents, function calling and Model Context Protocol (MCP).
- Multi-agent orchestration and AI workflow systems.
- Advanced retrieval, memory architectures and long-context applications.
- LLM evaluation, observability and inference optimization.
- Reliable integration of AI capabilities into existing business platforms.

## Contact

For AI engineering, backend development, technical collaboration and project inquiries:

- **Telegram:** [@Cyb3rJ4N](https://t.me/Cyb3rJ4N)
- **Email:** [ioan.cybulski@gmail.com](mailto:ioan.cybulski@gmail.com)

---

<div align="center">

**CYBERYAN** — Software engineering meets applied intelligence.

</div>
