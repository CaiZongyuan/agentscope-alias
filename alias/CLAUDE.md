# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Alias-Agent** is an LLM-powered general-purpose intelligent assistant built on [AgentScope](https://github.com/agentscope-ai/agentscope) and [AgentScope-runtime](https://github.com/agentscope-ai/agentscope-runtime/). It features five operational modes: General (Meta Planner), Browser Use, Deep Research, Financial Analysis, and Data Science.

**Tech Stack:**
- **Backend**: Python 3.10+ with FastAPI, AgentScope framework
- **Frontend**: React 18 with TypeScript, Vite, Ant Design components
- **Database**: PostgreSQL/SQLite with SQLAlchemy ORM
- **Cache**: Redis for session management and caching
- **Sandbox**: Docker-based code execution via AgentScope-runtime

## Common Commands

### Installation
```bash
# Install Python package in development mode
pip install -e .
or
uv sync
# This project uses uv as the package manager. You can use uv to install dependencies.

# Install frontend dependencies
cd frontend && bun install
```

### CLI Usage
```bash
# General mode
alias_agent run --mode general --task "Your task here"

# Browser Use mode
alias_agent run --mode browser --task "Search latest research papers"

# Deep Research mode
alias_agent run --mode dr --task "Research topic"

# Financial Analysis mode
alias_agent run --mode finance --task "Analyze stock performance"

# Data Science mode (with file upload)
alias_agent run --mode ds --task "Analyze data" --files ./data.csv

# Enable long-term memory (General mode only)
alias_agent run --mode general --task "Task" --use_long_term_memory
```

### Full-Stack Development
```bash
# Backend server (after setting required API keys in environment)
python -m uvicorn alias.server.main:app --host 0.0.0.0 --port 8000 --reload

# Frontend dev server
cd frontend && bun run dev

# Frontend build
cd frontend && bun run build

# Sandbox server (required for code execution features)
runtime-sandbox-server --extension src/alias/runtime/alias_sandbox/alias_sandbox.py

# Memory service (required for long-term memory features)
bash script/start_memory_service.sh
```

### Infrastructure Services
```bash
# Redis (required for caching/sessions)
docker run -d -p 6379:6379 --name alias-redis redis:7-alpine

# Sandbox image
docker pull agentscope/runtime-sandbox-alias:latest
```

### Testing
```bash
# Run tests (pytest is in dev dependencies)
pytest

# Run specific test file
pytest src/alias/runtime/alias_sandbox/test.py
```

## Architecture

### Multi-Mode Agent System

The core architecture revolves around five operational modes, each with specialized agents and toolkits:

1. **General Mode (Meta Planner)**: Central coordinator that auto-switches between specialized agents based on task context. Located in `src/alias/agent/agents/meta_planner.py` and utils.

2. **Browser Use Mode**: Enhanced browser automation with multimodal capabilities (image/video understanding, dynamic subtask management). Agent in `src/alias/agent/agents/browser_agent.py`.

3. **Deep Research Mode**: Tree-structured research with hypothesis-driven exploration and pre-search for informed question generation. Agent in `src/alias/agent/agents/deep_research_agent.py`.

4. **Financial Analysis Mode**: Hypothesis-driven analysis with explainable reasoning chains and tree-structured search. Adapts deep research patterns for financial logic. Agent in `src/alias/agent/agents/finance_agent.py`.

5. **Data Science Mode**: End-to-end workflows with intelligent routing to EDA/Predictive Modeling/Exact Computation scenarios. Agent in `src/alias/agent/agents/datascience_agent.py`.

### Key Components

**Agent Orchestration** (`src/alias/agent/agents/`):
- Each mode has a dedicated agent class with specialized prompts and toolkits
- `MetaPlanner` routes tasks to appropriate specialized agents
- Toolkits are composed in `src/alias/agent/tools/` using `AliasToolkit` class
- Shared tools across modes via `share_tools()` mechanism

**Sandbox System** (`src/alias/runtime/alias_sandbox/`):
- Docker-based isolation for secure code execution
- Workspace mounts for file persistence
- Multi-language execution support (Python, SQL, etc.)
- Files uploaded via `--files` flag are copied to `/workspace`

**Memory System** (`src/alias/memory_service/`):
- **Tool Memory**: Persistent tool invocation traces via ReMe
- **User Profiling**: User behavior capture and personalization via mem0
- Redis + Qdrant backend for vector storage
- Only available in General mode with `--use_long_term_memory` flag

**Backend API** (`src/alias/server/`):
- FastAPI REST API in `main.py` with JWT authentication
- SQLAlchemy ORM models in `db/` directory
- Pydantic schemas in `schemas/` directory
- API endpoints in `api/` directory organized by feature

**Frontend** (`frontend/`):
- Spark Design components (`@agentscope-ai/design`) for UI
- CodeMirror for code editing
- Socket.io for real-time updates
- Vite bundler with TypeScript

### Configuration System

**Environment Variables** (see `.env.example`):
- `MODEL`: Default LLM model (maps to `MODEL_FORMATTER_MAPPING` in `src/alias/agent/run.py`)
- `VISION_MODEL`: Vision model for multimodal tasks
- `DASHSCOPE_API_KEY`: Required for default models
- `TAVILY_API_KEY`: Required for Deep Research mode search
- `DASHSCOPE_MCP_API_KEY`: Optional, for Financial Analysis MCP tools
- `REDIS_HOST`, `REDIS_PORT`: Redis connection
- Database, sandbox, and storage configuration

**Model Registration**: To add new models, add entries to `MODEL_FORMATTER_MAPPING` in `src/alias/agent/run.py:42` with model instance and formatter pairs.

### Entry Points

- **CLI**: `alias_agent` command defined in `src/alias/cli.py`
- **Main execution functions**: `arun_*_agent()` functions in `src/alias/agent/run.py`
- **Web server**: `alias.server.main:app` for FastAPI application

### Extension Points

1. **Adding New Tools**: Modify `AliasToolkit` in `src/alias/agent/tools/` and use `add_tools()` function
2. **New Agents**: Inherit from AgentScope base classes, register in `src/alias/agent/agents/__init__.py`
3. **New Modes**: Create agent class, add toolkit in `src/alias/agent/run.py`, wire up in CLI
4. **Frontend Components**: React components using Spark Design patterns

## Working with AgentScope and AgentScope Runtime

**IMPORTANT**: When working with AgentScope framework or AgentScope-runtime components, you are NOT expected to be familiar with their APIs and best practices. Always use the available skills to get accurate guidance:

- **Use `agentscope-sdk` skill** for questions about AgentScope framework (agents, tools, memory, models, RAG, workflows, evaluation, etc.)
- **Use `agentscope-runtime` skill** for questions about AgentScope-runtime (deployment, services architecture, API integration, CLI workflows, etc.)

Invoke skills using the Skill tool:
- `agentscope-sdk` - For AgentScope framework development questions
- `agentscope-runtime` - For runtime deployment and operation questions

These skills provide authoritative documentation and examples. Do not guess or make assumptions about AgentScope APIs without consulting the appropriate skill first.

## Development Notes

- **No formal linting configured**: The project lacks linting/formatting configs (no ruff, black, flake8, pylint)
- **Testing**: Minimal test coverage; only one test file exists at `src/alias/runtime/alias_sandbox/test.py`
- **File handling**: When using `--files` flag, files are auto-copied to sandbox `/workspace`. Generated files appear in `sessions_mount_dir` subdirectories.
- **Sandbox signal handling**: Custom SIGINT handler in `src/alias/cli.py` prevents sandbox destruction on interrupt
- **Mode-specific bootstrapping**: Each mode initializes different toolkits and configurations at startup
