# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
uv sync

# Run an agent via ADK CLI
adk run <directory>        # e.g. adk run weather_bot

# Run the ADK web UI
adk web --port <port>

# Run an agent directly (only for agents with main())
uv run python -m <directory>.agent   # e.g. uv run python -m weather_bot.agent

# Create a new agent scaffold
adk create <directory>
```

## Architecture

Each agent lives in its own top-level directory and must expose a `root_agent` object (an instance of `google.adk.agents.Agent`). The ADK CLI discovers and runs agents by importing `root_agent` from the package.

**`time_weather/`** — Minimal agent pattern. Defines `root_agent` only; no runner or session setup. Intended to be launched exclusively via `adk run` or `adk web`.

**`weather_bot/`** — Extended agent pattern. Sets up its own `InMemorySessionService` and `Runner`, and defines an async `main()` so it can also be run directly with `python -m weather_bot.agent`. Uses `dotenv` to load a `.env` file for API keys.

**`util/`** — Shared constants (`USER_ID`, `SESSION_ID`) used by agents that manage their own sessions.

Tools are plain Python functions passed to `Agent(tools=[...])`. Each function's docstring and type annotations are what the model uses to understand and call the tool.
