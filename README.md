# AI Agent

A small command-line AI coding agent built with the Google Gemini API. The agent accepts a user prompt, sends it to Gemini, and lets the model call a limited set of local Python tools to inspect, run, and edit files inside the `calculator` workspace.

## Features

- Chat-style CLI entry point in `main.py`
- Gemini function calling through `google-genai`
- Local tool functions for:
  - listing files and directories
  - reading file contents
  - running Python files
  - writing files
- Path checks that keep tool access inside the configured `./calculator` working directory
- Example calculator project used as the agent sandbox

## Project Structure

```text
.
|-- main.py                    # CLI entry point
|-- call_function.py           # Gemini function-call dispatcher
|-- prompts.py                 # System prompt for the agent
|-- functions/                 # Tool implementations and schemas
|   |-- get_files_info.py
|   |-- get_file_content.py
|   |-- run_python_file.py
|   `-- write_file.py
|-- calculator/                # Sandboxed project the agent can work on
|   |-- main.py
|   |-- tests.py
|   `-- pkg/
|       `-- calculator.py
|-- test_*.py                  # Simple tool smoke-test scripts
|-- pyproject.toml
`-- uv.lock
```

## Requirements

- Python 3.12 or newer
- A Gemini API key
- `uv` for dependency installation, or another Python package manager

## Setup

Install dependencies:

```bash
uv sync
```

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_api_key_here
```

## Usage

Run the agent with a prompt:

```bash
uv run python main.py "inspect the calculator app and run its tests"
```

Enable verbose output to see token counts and tool-call details:

```bash
uv run python main.py "fix the calculator bug" --verbose
```

The agent can only operate on files under `./calculator`; `call_function.py` injects that working directory into every tool call.

## Tool Smoke Tests

The root-level `test_*.py` files are executable smoke tests for each tool:

```bash
uv run python test_get_files_info.py
uv run python test_get_file_content.py
uv run python test_run_python_file.py
uv run python test_write_file.py
```

You can also run the calculator project directly:

```bash
uv run python calculator/main.py "3 + 5 * 2"
uv run python calculator/tests.py
```

## Notes

- `get_file_content` returns at most 10,000 characters per file.
- `run_python_file` only executes `.py` files and times out after 30 seconds.
- `write_file` creates missing parent directories, but refuses paths outside the sandbox.
