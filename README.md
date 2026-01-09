# AI Deep Research

An AI-powered deep research assistant that conducts comprehensive web searches and generates detailed research reports. Built with OpenAI's Agents SDK using a multi-agent architecture.

## Features

- 🔍 **Intelligent Search Planning**: Automatically generates optimal search queries for any research topic
- 🌐 **Web Search Integration**: Uses OpenAI's built-in web search tool for real-time information
- 📊 **Parallel Processing**: Executes multiple searches concurrently for faster results
- 📝 **Comprehensive Reports**: Generates detailed markdown reports (5-10 pages, 1000+ words)
- 🔗 **Full Traceability**: View complete agent traces on OpenAI platform
- 💬 **Interactive UI**: Clean Gradio web interface for easy interaction

## Architecture

This project uses a multi-agent architecture:

1. **Planner Agent**: Analyzes the research query and generates a strategic search plan
2. **Search Agent**: Executes web searches and summarizes findings concisely
3. **Writer Agent**: Synthesizes all research into a cohesive, detailed report


## 🎥 Demo

[📹 Watch Demo Video](https://www.youtube.com/watch?v=MfFBlsiY-cY)

## Prerequisites

- Python 3.11 or higher
- [uv](https://github.com/astral-sh/uv) package manager
- OpenAI API key

## Quick Start

### 1. Clone or Set Up the Project

If cloning from GitHub:
```bash
git clone https://github.com/yourusername/ai-deep-research.git
cd ai-deep-research
```

### 2. Configure Environment Variables

Create a `.env` file with your OpenAI API key:
```bash
OPENAI_API_KEY=your_openai_api_key_here
```

### 3. Run the Application

That's it! Just run:
```bash
uv run deep_research.py
```

The `uv run` command will:
- Automatically create a virtual environment (`.venv/`)
- Install all dependencies from `pyproject.toml`
- Launch your application

The Gradio interface will launch and open in your browser automatically.

## Dependencies

The following packages are automatically installed when you run `uv run deep_research.py`:

- **openai-agents** (>=0.0.15) - OpenAI Agents SDK for building multi-agent systems
- **python-dotenv** (>=1.0.0) - Environment variable management
- **gradio** (>=4.0.0) - Web UI framework
- **pydantic** (>=2.0.0) - Data validation and settings management

## Project Structure

```
ai-deep-research/
├── .env                    # Your secrets (NOT in git)
├── .gitignore              # Files to ignore in git
├── .venv/                  # Virtual environment (auto-created, NOT in git)
├── README.md               # This file
├── pyproject.toml          # Project dependencies and metadata
├── uv.lock                 # Locked dependency versions (auto-generated)
├── deep_research.py        # Main application entry point
├── research_manager.py     # Research orchestration and coordination
├── planner_agent.py        # Search planning agent
├── search_agent.py         # Web search execution agent
└── writer_agent.py         # Report writing agent
```

## How It Works

1. **Query Input**: User enters a research topic via the Gradio interface
2. **Planning Phase**: The Planner Agent analyzes the query and creates a strategic search plan with 5 optimized search queries
3. **Search Phase**: The Search Agent executes all searches in parallel, summarizing each result
4. **Writing Phase**: The Writer Agent synthesizes all findings into a comprehensive markdown report
5. **Output**: The final report is displayed in the interface, complete with follow-up research suggestions

## Example Usage

Enter a research topic like:
- "What are the latest developments in quantum computing?"
- "Compare electric vehicle batteries: lithium-ion vs solid-state"
- "The impact of AI on healthcare diagnostics in 2024"

The system will generate a detailed report with summaries, analysis, and suggested follow-up topics.

## Viewing Traces

Each research run generates a trace ID that you can view on the OpenAI platform:
```
https://platform.openai.com/traces/trace?trace_id=<your-trace-id>
```

This provides full visibility into agent interactions and decision-making.

## Troubleshooting

### "Module not found" error
Run `uv sync` to ensure all dependencies are installed.

### Port already in use
Gradio will automatically try the next available port if the default is busy.

### OpenAI API error
Check that your `OPENAI_API_KEY` in `.env` is correct and has credit.

### Slow searches
The web search feature requires network access. Check your internet connection.

## Tips

- **Testing locally**: Always test with `uv run deep_research.py`
- **API costs**: Monitor your OpenAI usage at https://platform.openai.com/usage
- **Complex topics**: More specific queries tend to produce better results
- **Updates**: Keep dependencies updated with `uv sync --upgrade`

## License

MIT License - feel free to use and modify for your own research projects!

---

Built with ❤️ using OpenAI Agents SDK, Gradio, and Python. Created while enrolled in **[AI Engineer Agentic Track: The Complete Agent & MCP Course](https://www.udemy.com/course/the-complete-agentic-ai-engineering-course/)** on Udemy.
