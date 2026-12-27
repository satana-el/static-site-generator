# AI Agent

A command-line AI coding agent built with Python. It uses an LLM to interpret user requests and execute file-system and Python operations through function calling.

## Features

- Accepts natural-language instructions through a command-line interface.
- Uses OpenRouter to communicate with an LLM through the OpenAI Python SDK.
- Implements function calling to let the model interact with the local file system.
- Supports the following operations:
  - List files and directories.
  - Read file contents.
  - Execute Python files.
  - Write or overwrite files.
- Uses a system prompt to guide the agent's behaviour.
- Supports verbose output, including token usage and function-call details.
- Includes tests for the available file-system and execution tools.

## Tech Stack

- Python 3.13+
- OpenAI Python SDK
- OpenRouter API
- python-dotenv

## Setup

Clone the repository:

```bash
git clone https://github.com/satana-el/ai-agent.git
cd ai-agent
```

Install dependencies using [uv](https://docs.astral.sh/uv/):

```bash
uv sync
```

Create a `.env` file in the project root:

```env
OPENROUTER_API_KEY=your_api_key
```

## Usage

Run the agent with a prompt:

```bash
uv run python main.py "List the files in the current project"
```

Enable verbose output:

```bash
uv run python main.py "Explain the project structure" --verbose
```

## Project Structure

- `main.py` – CLI entry point and LLM interaction loop.
- `call_function.py` – Function definitions and tool dispatch.
- `prompts.py` – System prompt for the agent.
- `functions/` – File-system and Python execution operations.
- `calculator/` – Working directory used by the agent.
- `test_*.py` – Tests for the available operations.

## Learning Outcomes

This project explores LLM integration, function calling, tool execution, modular Python development, environment configuration and automated testing.
