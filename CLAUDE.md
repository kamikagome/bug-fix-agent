# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
uv sync

# Run the main entry point
uv run python main.py

# Run the agent example
uv run python agent.py
```

## Architecture

This is a Python project using `uv` for package management, requiring Python 3.14.

- **`agent.py`** — Example of using the `claude-agent-sdk` to run an agentic loop. It calls `query()` with a prompt and streams back `AssistantMessage` and `ResultMessage` objects. This is the primary pattern for building agents in this repo.
- **`utils.py`** — Utility functions (e.g., `calculate_average`, `get_user_name`).
- **`main.py`** — Minimal entry point placeholder.

### claude-agent-sdk usage pattern

```python
async for message in query(prompt="...", options=ClaudeAgentOptions(...)):
    if isinstance(message, AssistantMessage):
        # handle streaming content blocks (text, tool calls)
    elif isinstance(message, ResultMessage):
        # final result with message.subtype
```

Key options: `allowed_tools` controls which tools Claude can use; `permission_mode="acceptEdits"` auto-approves file edits.