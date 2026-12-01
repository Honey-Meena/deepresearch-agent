# DeepResearch Agent

An autonomous multi-agent research engine that conducts deep web and local document research, cross-verifies sources, and synthesizes comprehensive, citation-backed reports.

## Key Features
- **Planner-Executor Agent Architecture:** Generates sub-queries, spawns parallel web/local scraper agents, filters context via vector/BM25 scoring, and synthesizes structured reports.
- **Hybrid & Deep Research Modes:** Supports tree-based recursive deep research across web sources and local knowledge bases (PDF, DOCX, CSV, Markdown).
- **Multi-Agent Orchestration:** Built-in workflows utilizing LangGraph and AG2 for multi-step drafting, critique, and fact-checking.
- **Full-Stack Interface & Streaming:** Includes a FastAPI WebSocket backend and a Next.js frontend for real-time research progress tracking, source inspection, and report exports.

## Tech Stack
- **Backend:** Python, FastAPI, WebSockets, LangGraph, LangChain
- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Retrieval & Storage:** Vector Stores, Tavily/Web Scrapers, MCP Server Support
- **Deployment:** Docker, Docker Compose

## Quick Start

### Using Docker Compose
```bash
cp .env.example .env
docker-compose up --build
```

### Local Setup
```bash
# Backend
pip install -r requirements.txt
python -m uvicorn backend.server.app:app --reload --port 8000

# Frontend (Next.js)
cd frontend/nextjs && npm install && npm run dev
```

## Author & Acknowledgments
- **Maintained & Customized by:** Honey Bagari (@Honey-Meena)
- **Acknowledgments:** Built upon the open-source [GPT Researcher](https://github.com/AssafElovic/gpt-researcher) architecture by Assaf Elovic under the Apache 2.0 License.
