# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

`RepoHarness` is a lightweight local coding agent harness that runs in the terminal. It reads a codebase, uses constrained tools (read/write/search/shell) to make changes, and persists session state to `.pico/`. It supports four model backends: Ollama, OpenAI-compatible, Anthropic-compatible, and DeepSeek.

## Common Commands

```bash
# Install dependencies (requires Python 3.10+)
uv sync

# Run RepoHarness
uv run repoharness --provider deepseek
uv run repoharness --provider deepseek "one-shot prompt here"
python -m pico --provider deepseek

# Lint
uv run ruff check .

# Run all tests
uv run pytest -q

# Run a single test file
uv run pytest tests/test_pico.py -q

# Run a single test
uv run pytest tests/test_pico.py::test_agent_runs_tool_then_final -q
```

## Architecture

The package lives in `pico/pico/`. All source is flat (no subpackages).

**Runtime core (`runtime.py`)**: The `Pico` class is the agent control loop. `ask()` is the main entry point per user request — it builds a prompt, calls the model, parses tool calls, executes them, and loops until a `<final>` answer or step limit. `MiniAgent` is a legacy alias for `Pico`. `SessionStore` handles JSON session persistence to `.pico/sessions/`.

**Model backends (`models.py`)**: Four client classes behind a unified `complete(prompt, max_new_tokens)` interface:
- `OllamaModelClient` — calls `/api/generate`
- `OpenAICompatibleModelClient` — calls `/responses`, supports prompt cache on select hosts
- `AnthropicCompatibleModelClient` — calls `/messages`
- `FakeModelClient` — deterministic scripted outputs for testing

DeepSeek reuses `AnthropicCompatibleModelClient` with a different base URL.

**Tools (`tools.py`)**: Explicit whitelist of agent actions — `list_files`, `read_file`, `search`, `run_shell`, `write_file`, `patch_file`, plus `delegate` (bounded read-only child agent). Each tool has validation, a runner function, and is registered via `build_tool_registry()`. Risky tools (`run_shell`, `write_file`, `patch_file`) respect the approval policy.

**Context management (`context_manager.py`)**: `ContextManager` assembles each prompt from sections (prefix, memory, relevant_memory, history, current_request) within a character budget (default 12000). It compresses sections in a defined order when over budget.

**Memory (`memory.py`)**: `LayeredMemory` maintains structured working memory (task summary, recent files, episodic notes, file summaries) plus durable topic-based memory stored as markdown files. Memory is serialized into the session JSON and selectively injected into prompts.

**Workspace snapshot (`workspace.py`)**: `WorkspaceContext.build()` captures git state (branch, status, recent commits) and whitelisted project docs (AGENTS.md, README.md, pyproject.toml, package.json) as a stable prefix for prompts.

**Task state (`task_state.py`)**: `TaskState` is a dataclass tracking a single `ask()` invocation — run_id, tool step count, attempts, stop reason. Written to `.pico/runs/<run_id>/task_state.json`.

**Run store (`run_store.py`)**: `RunStore` manages per-run artifact directories under `.pico/runs/`, writing task_state.json, trace.jsonl (append-only), and report.json (atomic write).

**CLI (`cli.py`)**: `main()` parses args, `build_agent()` assembles the object graph (model client + workspace + session store), then either runs one-shot or enters the REPL loop. REPL commands: `/help`, `/memory`, `/session`, `/reset`, `/exit`.

**Config (`config.py`)**: Loads `.env` from project root. `provider_env()` resolves env vars with legacy fallback chains.

## Key Design Decisions

- Tool calls are XML-tagged in model output (`<tool>...</tool>`, `<final>...</final>`), not function-calling API format.
- `patch_file` requires `old_text` to match exactly once in the target file — deterministic edits.
- `delegate` creates a read-only child `Pico` at depth+1, capping recursive delegation.
- Prompt prefix is fingerprinted; workspace changes trigger prefix rebuild for cache invalidation.
- Secrets are redacted from traces/reports via `secret_env_names` matching.
- The `evaluator.py` and `metrics.py` modules implement a benchmark harness with scripted model outputs for reproducible testing.

## Testing Pattern

Tests use `FakeModelClient` with pre-scripted outputs. The `build_agent(tmp_path, outputs)` helper in test files constructs a `Pico` (aliased as `MiniAgent`) with a temporary workspace. Tests assert on final answers, session history contents, and memory state. The safety invariant tests verify approval policies and secret redaction.
