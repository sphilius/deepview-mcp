# CLAUDE.md - AI Assistant Guide for DeepView MCP

**Last Updated**: 2025-11-16
**Version**: 0.2.3
**Repository**: deepview-mcp

## Project Overview

DeepView MCP is a Model Context Protocol (MCP) server that enables IDEs like Cursor, Windsurf, and Claude Desktop to analyze large codebases using Google's Gemini AI models. It leverages Gemini's extensive context window (up to 2 million tokens) to process entire codebases loaded from a single file and answer natural language questions about them.

**Primary Author**: Dmitry Degtyarev (ddegtyarev@gmail.com)
**License**: MIT
**Published**: PyPI as `deepview-mcp`

## Architecture

### Core Components

1. **`deepview_mcp/server.py`** - Main MCP server implementation
   - Creates FastMCP server instance
   - Implements `deepview` tool for querying codebases
   - Manages Gemini API integration
   - Handles codebase loading and storage (global variable)

2. **`deepview_mcp/cli.py`** - Command-line interface
   - Entry point: `deepview-mcp` command
   - Parses arguments (codebase file, model, log level)
   - Configures logging to stderr (MCP requirement)
   - Initializes and runs MCP server

3. **`deepview_mcp/__init__.py`** - Package initialization
   - Currently defines `__version__ = "0.1.0"` (NEEDS UPDATE to 0.2.3)

4. **`deepview_mcp/test.py`** - Integration test script
   - Demonstrates MCP client usage
   - Not part of automated test suite

5. **`compress.py`** - Experimental LLMLingua compression utility
   - Standalone script for compressing large codebases
   - Not integrated into main workflow
   - Uses LLMLingua-2 for prompt compression

### Key Technologies

- **MCP Framework**: FastMCP for server implementation
- **AI Model**: Google Gemini (configurable: flash-lite, pro, experimental)
- **Language**: Python 3.10+ (despite README claiming 3.13+)
- **Build System**: Poetry
- **Distribution**: PyPI, Smithery, Docker

### Data Flow

```
User Question → IDE (MCP Client) → DeepView MCP Server → Gemini API
                                    ↑
                                Codebase File (XML/JSON/TXT)
```

## File Structure

```
deepview-mcp/
├── deepview_mcp/           # Main package
│   ├── __init__.py         # Package init (version 0.1.0 - OUTDATED)
│   ├── server.py           # MCP server implementation
│   ├── cli.py              # CLI entry point
│   ├── test.py             # Manual integration test
│   └── .env.example        # Environment variable template
├── compress.py             # Experimental LLMLingua compression script
├── pyproject.toml          # Poetry configuration (version 0.2.3)
├── setup.py                # Setuptools compatibility shim
├── requirements.txt        # Minimal dependencies
├── poetry.lock             # Locked dependencies
├── Dockerfile              # Docker container definition
├── smithery.yaml           # Smithery installation config
├── README.md               # User documentation
├── LICENSE                 # MIT License
└── .gitignore              # Git ignore patterns
```

## Configuration & Environment

### Required Environment Variables
- `GEMINI_API_KEY` - Google Gemini API key from [AI Studio](https://aistudio.google.com/)

### Command-line Arguments
- `codebase_file` (optional) - Path to codebase file
- `--model MODEL` - Gemini model to use (default: gemini-2.0-flash-lite)
- `--log-level LEVEL` - Logging level (default: INFO)

### MCP Configuration Example
```json
{
  "mcpServers": {
    "deepview": {
      "command": "/path/to/deepview-mcp",
      "args": ["/path/to/codebase.txt", "--model", "gemini-2.5-pro-exp-03-25"],
      "env": {
        "GEMINI_API_KEY": "your_api_key_here"
      }
    }
  }
}
```

## MCP Tools Exposed

### `deepview`
Ask a question about the codebase using Gemini.

**Parameters:**
- `question` (required, string) - The question to ask about the codebase
- `codebase_file` (optional, string) - Path to codebase file (overrides global codebase)

**Returns:**
- String response from Gemini with code analysis
- OR dict with `{"error": "message"}` on failure

**Implementation Notes:**
- Uses global `codebase_content` variable for default codebase
- Accepts codebase_file parameter for per-query codebase loading
- Sends entire codebase to Gemini on each query (no caching)
- System prompt instructs model to provide specific references and list related files

## Development Workflow

### Setup Development Environment
```bash
# Clone and enter directory
cd deepview-mcp

# Install with Poetry
poetry install

# Or install with pip in editable mode
pip install -e .

# Set up environment
cp deepview_mcp/.env.example deepview_mcp/.env
# Edit .env and add your GEMINI_API_KEY
```

### Testing
```bash
# Manual integration test (requires repomix-output.xml)
python deepview_mcp/test.py "What does this codebase do?"

# No automated test suite exists yet
```

### Building and Publishing
```bash
# Build with Poetry
poetry build

# Publish to PyPI (maintainers only)
poetry publish
```

## Known Issues & Limitations

### Version Inconsistencies
- `deepview_mcp/__init__.py` shows version 0.1.0
- `pyproject.toml` shows version 0.2.3
- **Action Required**: Update __init__.py to match pyproject.toml

### Python Version Confusion
- README claims "Python 3.13+"
- pyproject.toml specifies "^3.10"
- **Action Required**: Align documentation with actual requirements

### Error Handling
- Returns dict with "error" key instead of raising MCP exceptions
- Should use proper MCP error responses

### Single Codebase Limitation
- Uses global variable for codebase storage
- Cannot manage multiple codebases simultaneously
- **Potential Enhancement**: Add codebase management with unique IDs

### No Caching
- Every query sends full codebase to Gemini
- Can be expensive for large codebases or frequent queries
- **Potential Enhancement**: Implement response caching or RAG approach

### Compression Script
- `compress.py` exists but isn't integrated into main workflow
- No documentation on when/how to use it
- **Action Required**: Either integrate or document separately

### Testing
- Only manual integration test exists
- No pytest suite, no unit tests
- **Action Required**: Add comprehensive test coverage

## Common Tasks for AI Assistants

### Adding a New Tool
1. In `server.py`, add a new function decorated with `@mcp_server.tool()`
2. Define clear docstring with Args and Returns
3. Implement tool logic
4. Update README with tool documentation

### Updating the Gemini Model
- Default model is set in `cli.py` line 18
- Users can override with `--model` argument
- Ensure model name matches available Gemini models

### Fixing the Version Issue
```python
# In deepview_mcp/__init__.py
__version__ = "0.2.3"  # Update to match pyproject.toml
```

### Adding Tests
- Create `tests/` directory
- Add `conftest.py` for pytest fixtures
- Create test files: `test_server.py`, `test_cli.py`
- Add pytest to dev dependencies
- Mock Gemini API calls in tests

### Improving Error Handling
Replace error dict returns with proper MCP exceptions:
```python
from mcp.server.exceptions import McpError

# Instead of:
return {"error": "message"}

# Use:
raise McpError("ERROR_CODE", "message")
```

## Codebase Preparation with Repomix

Users prepare codebases using [repomix](https://github.com/yamadashy/repomix):

```bash
# Basic usage - creates repomix-output.xml
npx repomix

# Custom configuration
npx repomix --init  # Creates repomix.config.json
npx repomix          # Uses custom config
```

Repomix bundles entire codebases into single files (XML/JSON/TXT format) suitable for AI analysis.

## Git Workflow

### Current Branch
- Main development: `claude/add-project-documentation-01EdpfxaoTmBDFQjDvwTYsYY`

### Recent Notable Commits
- `af9805c` - Merged Smithery configuration PR
- `36cf11f` - Added Smithery configuration
- `44f818a` - Added Dockerfile
- `062919d` - Version 0.2.3 release
- `1e51bb0` - Version 0.2.2, improved Gemini prompt format

### Pushing Changes
Always push to branches starting with `claude/` and ending with matching session ID.

## Dependencies

### Core Runtime
- `mcp` - Model Context Protocol framework
- `google-generativeai` - Gemini API client
- `python-dotenv` - Environment variable management
- `pydantic` - Data validation

### Development
- `pytest` - Testing framework (declared but no tests exist)
- `black` - Code formatting
- `isort` - Import sorting

### Optional
- `llmlingua` - For compression script (not in requirements.txt)

## Future Roadmap

### High Priority
1. Fix version inconsistencies
2. Add automated test suite
3. Improve error handling with proper MCP exceptions
4. Add response streaming for better UX

### Medium Priority
5. Multi-codebase support with unique identifiers
6. Implement caching to reduce API costs
7. Integrate or document compression script
8. Add MCP prompts and resources

### Low Priority / Future
9. RAG integration for efficient retrieval
10. Code navigation tools
11. Diff analysis capabilities
12. Multi-model support (beyond Gemini)
13. Usage analytics and cost tracking

## Additional Resources

- **MCP Specification**: https://modelcontextprotocol.io/
- **Gemini API Docs**: https://ai.google.dev/docs
- **FastMCP Framework**: https://github.com/jlowin/fastmcp
- **Repomix Tool**: https://github.com/yamadashy/repomix
- **PyPI Package**: https://pypi.org/project/deepview-mcp/
- **Smithery Listing**: https://smithery.ai/server/@ai-1st/deepview-mcp

## Notes for Claude/AI Assistants

When working on this codebase:

1. **Always preserve MCP compliance** - Log to stderr, return proper responses
2. **Test with real Gemini API** when possible, or mock it in tests
3. **Update version in both places** when bumping versions
4. **Document new tools** in README with examples
5. **Consider API costs** - Gemini charges per token, large codebases can be expensive
6. **Respect the MIT license** - Keep copyright notices intact
7. **Follow existing code style** - Use black for formatting
8. **Update this file** when making significant architectural changes

---

*This document is intended to help AI assistants understand and contribute to the DeepView MCP project effectively.*
