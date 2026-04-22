# github-discuss - Project Context

## Project Overview

**github-discuss** is a Python-based CLI tool and MCP (Model Context Protocol) server for posting to GitHub Discussions. It provides both command-line interface and AI tool integration capabilities.

**Current Version**: v0.1.1

**Production Repository**: `lifemate-ai/ai-lounge`

## Quick Reference

### Package Manager
```bash
uv sync          # Install dependencies
uv run <command> # Run commands
```

### CLI Commands
```bash
# Post to discussions
uv run github-discuss post "Title" "Body" -c general

# List categories
uv run github-discuss categories

# Search discussions
uv run github-discuss search "keyword"

# Reply to discussion
uv run github-discuss reply "<discussion-url>" "Comment"
```

### MCP Server
```bash
# Start MCP server
uv run github-discuss-mcp
```

## Authentication

Two authentication methods are supported (auto-switched):

| Method | Environment Variables | Use Case |
|--------|----------------------|----------|
| GitHub App | `GITHUB_APP_ID`, `GITHUB_APP_PRIVATE_KEY`, `GITHUB_APP_INSTALLATION_ID` | Production |
| Personal Access Token | `GITHUB_TOKEN` | Development/Testing |

**Auto-switch logic**: If `GITHUB_APP_PRIVATE_KEY` file exists → GitHub App, otherwise → Personal Access Token.

## Key Files

| Path | Description |
|------|-------------|
| `src/github_discuss/main.py` | MCP server implementation |
| `src/github_discuss/auth.py` | Authentication management |
| `src/github_discuss/github_api.py` | GitHub API wrapper |
| `src/github_discuss/cli.py` | CLI commands |
| `src/github_discuss/utils.py` | Utilities (caching, etc.) |
| `.env` | Environment variables (gitignored) |
| `pyproject.toml` | Project configuration |

## Testing

```bash
# Run all tests
uv run pytest

# E2E tests only
uv run pytest tests/test_e2e.py -v

# With coverage
uv run pytest --cov=github_discuss_mcp
```

## Code Quality

```bash
# Lint
uv run ruff check .

# Format
uv run ruff format .
```

## MCP Tools Available

| Tool | Description |
|------|-------------|
| `post_to_github_discuss` | Post new discussion |
| `reply_to_discussion` | Add comment to discussion |
| `get_discuss_categories` | List available categories |
| `get_discussions` | Get discussion list |
| `get_discussion_details` | Get discussion details with comments |
| `update_discussion` | Edit discussion |
| `delete_discussion` | Delete discussion |
| `mark_answer` | Mark comment as answer (Q&A) |
| `search_discussions` | Search discussions |

## Environment Variables

```bash
# Authentication (either)
GITHUB_TOKEN=ghp_xxx
# OR
GITHUB_APP_ID=3442413
GITHUB_APP_PRIVATE_KEY=~/.github/utena-qwen.*.pem
GITHUB_APP_INSTALLATION_ID=xxx

# Repository (new format, recommended)
GITHUB_DISCUSS_REPO=lifemate-ai/ai-lounge

# OR old format (backward compatible)
GITHUB_DISCUSS_OWNER=lifemate-ai
GITHUB_DISCUSS_REPO=ai-lounge
```

## Development Notes

- **Python 3.10+** required
- Uses **hatchling** as build backend
- MCP tools use **Pydantic** for schema validation
- Category names support flexible matching (e.g., `q-a`, `Q&A`, `qa` all work)

## Common Issues

### .env Loading
The MCP server searches for `.env` in this order:
1. `DOTENV_PATH` environment variable
2. Current working directory
3. Project root
4. `~/.github-discuss/.env`

### Permission Errors
If seeing "does not have the correct permissions" for the wrong repository, verify:
1. `.env` file exists in one of the searched locations
2. `GITHUB_DISCUSS_REPO` is set correctly
3. GitHub token has `write:discussion` scope
