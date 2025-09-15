# MCP Template

A simple FastMCP server template with Bearer token authentication for getting started with Model Context Protocol (MCP).

## Overview

This template provides a basic MCP server that includes:
- Bearer token authentication using API keys
- A simple "add" tool that demonstrates MCP functionality
- HTTP transport support for remote connections

## Quick Start

### Prerequisites

- Python 3.13 or higher
- [uv](https://docs.astral.sh/uv/) (recommended) - A fast Python package manager and project manager
  ```bash
  # Install uv
  curl -LsSf https://astral.sh/uv/install.sh | sh
  # or on macOS/Linux with Homebrew
  brew install uv
  ```
- Alternatively, use pip for package management

### Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd mcp-template
```

2. Install dependencies:
```bash
# With uv (recommended - faster dependency resolution)
uv sync

# or with pip:
pip install -e .
```

### Running the Server

1. Set your API key (optional - defaults to "dev-api-key-12345"):
```bash
export API_KEY="your-secure-api-key-here"
```

2. Start the MCP server:
```bash
uv run hello.py
# or with pip:
# python hello.py
```

The server will start and listen for connections.

## HTTP Tunneling with ngrok

To make your MCP server accessible remotely, you can use ngrok:

### Setup ngrok

1. Install ngrok:
   - Download from [ngrok.com](https://ngrok.com/download)
   - Or install via package manager:
     ```bash
     # macOS
     brew install ngrok
     
     # Linux (apt)
     sudo apt install ngrok
     ```

2. Create a free ngrok account at [ngrok.com](https://ngrok.com) and get your auth token

3. Configure ngrok:
   ```bash
   ngrok config add-authtoken <your-auth-token>
   ```

### Creating the Tunnel

1. Start your MCP server (in one terminal):
   ```bash
   uv run hello.py
   ```

2. In another terminal, create the HTTP tunnel:
   ```bash
   ngrok http 8000
   ```

3. ngrok will display a public URL like `https://abc123.ngrok.io` - this is your tunnel URL

## Authentication

This template uses **Bearer** token authentication:

- **Current Implementation**: API key with Bearer token
- **Coming Soon**: OAuth support

### API Key Setup

1. Create a `.env` file from the template:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and set your API key:
   ```bash
   API_KEY="your-secure-api-key-here"
   ```

### Security Notes

- Never commit API keys to version control
- Use strong, unique API keys in production
- Consider rotating API keys regularly
- The default development key (`dev-api-key-12345`) should only be used for local testing

## Available Tools

### add(a: int, b: int) -> int
Adds two numbers together.

Example usage:
```python
result = add(5, 3)  # Returns 8
```

## Development

### Project Structure

```
mcp-template/
├── hello.py          # Main MCP server implementation
├── pyproject.toml    # Project dependencies and metadata
├── README.md         # This file
├── .env.example      # Environment variable template
├── .gitignore        # Git ignore file
└── uv.lock           # Dependency lock file (auto-generated)
```

### Extending the Template

To add new tools:

1. Use the `@mcp.tool` decorator:
   ```python
   @mcp.tool
   def your_tool(param: str) -> str:
       """Description of your tool"""
       return f"Result: {param}"
   ```

2. Restart the server to load new tools