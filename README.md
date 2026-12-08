# Python AI Coding Agent

A command-line AI coding agent built with Python, OpenRouter and the OpenAI Python SDK. It uses LLM function calling to inspect and modify files in a configured working directory and execute Python scripts.

This is an educational project developed while following Boot.dev's **Build an AI Agent in Python** course. It demonstrates the basic building blocks of an agentic coding workflow; it is not intended to be a production coding assistant.

> [!WARNING]
> **Educational toy project — do not use as-is.** What we've built is a simplified, toy version of tools such as Cursor or Zed's Agentic Mode and Claude Code. Even mature coding agents are not perfectly secure, so be very careful about what you give them access to. This project does not provide a secure execution sandbox and should not be trusted with sensitive files, credentials, or important systems. Do not use it on a machine or in an environment where the agent could cause damage.

## Features

- **LLM integration:** Connects to OpenRouter using the OpenAI Python SDK.
- **Function calling:** Exposes predefined Python functions to the model as tools.
- **File inspection:** Lists directory contents and reads file contents within the configured working directory.
- **File writing:** Creates or overwrites files within the configured working directory.
- **Python execution:** Runs Python files and captures standard output and standard error.
- **Iterative agent loop:** Sends tool results back to the model and continues until a final response is returned or the iteration limit is reached.
- **Verbose mode:** Optionally displays function arguments and token usage.

## How it works

1. The user submits a task through the command line.
2. The application sends the prompt, system instructions and available tool definitions to the LLM.
3. The model can respond with a final answer or request one or more tool calls.
4. The application executes the requested functions and appends their results to the conversation.
5. The process repeats until the model returns a response without tool calls or the maximum number of iterations is reached.

The available tools are implemented in the `functions/` package. The working directory and iteration limit are configured in `config.py`.

## Technology stack

- Python 3.13+
- OpenRouter API
- OpenAI Python SDK
- JSON function/tool calling
- python-dotenv
- uv
- Git

## Project structure

```text
.
├── calculator/              # Example working directory and calculator app
├── functions/
│   ├── get_file_content.py  # Read a file
│   ├── get_files_info.py    # List files and directories
│   ├── run_python_file.py   # Execute a Python file
│   └── write_file.py        # Create or overwrite a file
├── call_function.py         # Tool definitions and function dispatcher
├── config.py                # Working directory and iteration limit
├── main.py                  # Main agent loop and OpenRouter client
├── main2.py                 # Standalone LLM API example
├── prompts.py               # System prompt
├── pyproject.toml
└── uv.lock
```

## Requirements

- Python 3.13 or newer
- [uv](https://docs.astral.sh/uv/)
- An OpenRouter API key

## Setup

Clone the repository and enter the project directory:

```bash
git clone https://github.com/GKatanski/Python-AI-Coding-Agent.git
cd python-ai-coding-agent
```

Install dependencies:

```bash
uv sync
```

Create a `.env` file in the project root:

```env
OPENROUTER_API_KEY=your_openrouter_api_key
```

Keep your `.env` file private. Never commit API keys or other credentials to GitHub.

## Usage

Pass a task as a command-line argument:

```bash
uv run main.py "Inspect the calculator project and explain how it works."
```

Enable verbose output to see additional information about tool calls and token usage:

```bash
uv run main.py "Find and fix a bug in the calculator." --verbose
```

The agent's configured working directory is `./calculator` (see `config.py`). File tools receive paths relative to that directory.

## Tests and examples

The repository includes example scripts for exercising the file-operation functions:

```bash
uv run python test_get_files_info.py
uv run python test_get_file_content.py
uv run python test_write_file.py
uv run python test_run_python_file.py
```

The calculator example also contains a `unittest` test suite:

```bash
uv run python -m unittest calculator.tests
```

The `test_*.py` files at the project root are demonstration scripts rather than pytest-style automated test cases.

## Security limitations

This project is for learning and experimentation only. In particular:

- The agent can ask the model to write files and execute Python code.
- Executed scripts run as the current operating-system user; setting a working directory does not isolate or sandbox the process.
- The path checks are not a complete security boundary, including against symlink-based path escapes.
- There are no production-grade controls for process isolation, permissions, network access, secrets, or resource consumption.

Use only a disposable test environment with non-sensitive files. Do not provide access to personal data, credentials, production systems, or directories you cannot afford to lose.

## Learning objectives

- Integrating an LLM through an API
- Understanding function/tool calling
- Building an iterative agent execution loop
- Defining JSON tool schemas and dispatching function calls
- Working with files and subprocesses in Python
- Handling API responses, execution output and errors

## Acknowledgements

Built while following [Boot.dev's Build an AI Agent in Python](https://www.boot.dev/courses/build-ai-agent-python).
