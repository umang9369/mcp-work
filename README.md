# ✈️ TripMate AI — Multi-Agent Travel Planner with LangGraph & MCP

An AI travel planner that turns natural-language trip requests into structured, budget-aware travel plans with flight insights, hotel recommendations, live weather forecasts, and a day-by-day itinerary. Built with **LangGraph**, **LangChain**, **FastAPI**, **Groq**, **PostgreSQL**, and **Model Context Protocol (MCP)**, featuring an input guardrail, dynamic supervisor routing, and Human-in-the-Loop (HITL) approval.

---

## Why This Project?

Planning a trip usually means jumping between flight search sites, hotel listings, weather forecasts, and budget spreadsheets. TripMate AI coordinates everything in a single stateful workflow combining:

- **Input Guardrail & Supervisor Agent** — filters off-topic/unsafe prompts and dynamically selects only the specialist agents needed for the request
- **Flight Agent** — gathers airport/airline context via `aviationstack-mcp` and generates route & booking guidance
- **Hotel Agent** — performs live accommodation research via the remote Tavily MCP endpoint
- **Weather Agent** — extracts the destination and queries current weather + 3-hour forecasts via a custom OpenWeather MCP server
- **Budget Agent** — analyzes cost categories, budget risks, and money-saving options
- **Itinerary Agent + Human-in-the-Loop Approval** — pauses after drafting the itinerary (`langgraph.types.interrupt`) so the user can approve or request revisions before finalizing
- **Final Response Agent** — polishes the approved or revised travel plan into a formatted Markdown report

---

## Features

- 🛡️ **Input Guardrail & Dynamic Supervisor** with LangGraph conditional routing
- ✈️ **Flight Research** via `uvx aviationstack-mcp` (`stdio` MCP)
- 🏨 **Hotel Suggestions** via remote **Tavily MCP** (`streamable_http`)
- 🌤 **Live Weather & Forecast** via a custom **FastMCP** server (`mcp/custom_weather_mcp_server.py`)
- 💰 **Budget Feasibility Analysis** tailored to user constraints
- 🧑‍⚖️ **Human-in-the-Loop Review** (`Approve & Finalize` or `Request Revision` with feedback)
- 💾 **Thread Persistence** using PostgreSQL (`psycopg_pool` + `langgraph-checkpoint-postgres`), with automatic `InMemorySaver` fallback when no database is reachable
- ⚡ **Low-Latency LLM Inference** powered by **Groq** (`openai/gpt-oss-120b` default, configurable via `GROQ_MODEL`)
- 🌐 **FastAPI + Vanilla JS UI** with Markdown rendering (`marked.js`), clipboard copy, and client-side PDF export (`html2pdf.js`)

---

## Tech Stack

- **Backend:** Python 3.12 (3.10+ compatible), FastAPI, Uvicorn, Jinja2, Pydantic
- **AI & Orchestration:** LangGraph, LangChain, Groq (`langchain-groq`), MCP (`mcp`, `langchain-mcp-adapters`)
- **Database:** PostgreSQL (`psycopg[binary]`, `psycopg_pool`, `langgraph-checkpoint-postgres`)
- **Frontend:** HTML5, CSS3, Vanilla JavaScript, `marked.js`, `html2pdf.js`
- **External Services:** Groq API, Tavily MCP, AviationStack API, OpenWeather API

---

## Project Structure

```text
.
├── backend/
│   ├── app.py                        # FastAPI app, CORS, static/template mounting, REST endpoints
│   └── main.py                       # LangGraph supervisor, guardrail, specialist agents, HITL & checkpointer
├── frontend/
│   ├── static/
│   │   ├── config.js                 # Optional API_BASE_URL for decoupled Vercel + Render deployments
│   │   ├── script.js                 # UI interactions, /api/travel & /api/travel/approve calls, PDF export
│   │   └── style.css                 # Glassmorphism UI & approval panel styles
│   ├── templates/
│   │   └── index.html                # Main Jinja2 / static web page
│   └── vercel.json                   # Vercel rewrite rules when deploying frontend/ standalone
├── mcp/
│   ├── mcp_client.py                 # MultiServerMCPClient (Tavily, AviationStack, Weather) + destination extractor
│   └── custom_weather_mcp_server.py  # Custom FastMCP server for OpenWeather current & forecast tools
├── .env.example                      # Environment variable template
├── .vercelignore                     # Excludes .venv, .env, caches, and .git on Vercel builds
├── pyproject.toml                    # Project metadata, Python dependencies, and Vercel FastAPI entrypoint
└── requirements.txt                  # Pinned Python dependencies
```

---

## State & MCP Integration

`mcp/mcp_client.py` configures a `MultiServerMCPClient` across three transports:

- **Tavily (`streamable_http`):** `https://mcp.tavily.com/mcp/?tavilyApiKey=...` → `tavily_mcp_search`
- **AviationStack (`stdio`):** `uvx aviationstack-mcp` → `aviation_mcp_call`
- **Weather (`stdio`):** `python mcp/custom_weather_mcp_server.py` → `weather_mcp_search` (`get_current_weather`), `forecast_mcp_search` (`get_forecast`)

It also exposes `extract_destination` using Groq to resolve the target city/country for weather lookups.

---

## Prerequisites

- **Python 3.12** (or Python 3.10+)
- **API Keys:**
  - `GROQ_API_KEY`
  - `TAVILY_API_KEY`
  - `OPENWEATHER_API_KEY`
  - `AVIATIONSTACK_API_KEY`
- **`uv` / `uvx`** installed for `aviationstack-mcp` (optional—`flight_agent` gracefully falls back to general flight guidance if `uvx` or API access is unavailable)
- **PostgreSQL** (optional—e.g. Neon, Render PostgreSQL, or local Postgres; if unreachable, the app automatically falls back to `InMemorySaver`)

---

## Environment Variables

Copy `.env.example` to `.env` in the project root and fill in your values (never commit `.env` to Git):

```env
DATABASE_URL=postgresql://user:password@localhost:5432/travel_db
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
TAVILY_API_KEY=your_tavily_api_key
OPENWEATHER_API_KEY=your_openweather_api_key
DEFAULT_ORIGIN_IATA=DAC
```

Optional deployment variables:
- `ALLOWED_ORIGINS` — comma-separated CORS origins for `backend/app.py` (defaults to `*`)

---

## Local Installation & Running

1. **Create and activate a virtual environment:**

   ```bash
   python -m venv .venv
   # Linux / macOS:
   source .venv/bin/activate
   # Windows (PowerShell):
   .venv\Scripts\activate
   ```

2. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

3. **Start the FastAPI server (from the project root):**

   ```bash
   python backend/app.py
   ```

   Or via Uvicorn directly:

   ```bash
   uvicorn backend.app:app --host 127.0.0.1 --port 8000 --reload
   ```

4. **Open in your browser:**

   ```text
   http://127.0.0.1:8000/
   ```

---

## Connecting a Live PostgreSQL Database

1. Create a PostgreSQL instance on **Neon** (`neon.tech`) or **Render**.
2. Set `DATABASE_URL` in `.env` (or your host's environment variables) to the external connection string (`postgresql://...?sslmode=require`).
3. Start the server—`PostgresSaver.setup()` in `backend/main.py` automatically creates the LangGraph checkpoint tables (`checkpoints`, `checkpoint_blobs`, `checkpoint_writes`, `checkpoint_migrations`). No manual SQL migrations are required.

---

## Deployment

### Option A: Full-Stack on Vercel (from Repository Root)

1. Import the repository into **Vercel** with Root Directory set to `.` (repo root).
2. Vercel reads `pyproject.toml` (`entrypoint = "backend.app:app"`) and installs dependencies automatically.
3. Add all environment variables from `.env.example` under **Project Settings → Environment Variables**.

> **Note:** `uvx` is not preinstalled in Vercel Serverless Functions, so `flight_agent` falls back to general LLM flight guidance when deployed serverless, and long multi-agent runs are subject to your Vercel plan's function timeout.

### Option B: Frontend on Vercel + Backend on Render (Recommended for Full MCP Support)

1. **Deploy Backend on Render:**
   - **Build Command:** `pip install -r requirements.txt && pip install uv`
   - **Start Command:** `uvicorn backend.app:app --host 0.0.0.0 --port $PORT`
   - Add all environment variables from `.env.example`.
2. **Point Frontend to Backend:**
   - Set `window.API_BASE_URL = "https://your-backend.onrender.com";` in `frontend/static/config.js`.
3. **Deploy Frontend on Vercel:**
   - Import the repo in Vercel and set **Root Directory** to `frontend`.
   - Leave Build Command and Output Directory blank; `frontend/vercel.json` routes `/` to `/templates/index.html`.

---

## API Endpoints

- `GET /` — Serves the TripMate AI web interface
- `GET /health` — Health check and enabled feature list
- `POST /api/travel` — Runs guardrail, supervisor, specialist agents, and returns the draft itinerary paused for human review
- `POST /api/travel/approve` — Resumes a paused `thread_id` with approval or revision feedback to generate the final plan

### Example Flow

```bash
# 1. Start a travel request
curl -X POST http://127.0.0.1:8000/api/travel \
  -H "Content-Type: application/json" \
  -d '{"message":"Plan a 3-day trip to Tokyo with a budget of $1200"}'

# 2. Approve or revise using the returned thread_id
curl -X POST http://127.0.0.1:8000/api/travel/approve \
  -H "Content-Type: application/json" \
  -d '{"thread_id":"user_...","approved":true,"feedback":""}'
```

---

## How the Workflow Works

1. **Submit Request:** User sends a trip prompt via the web UI or `POST /api/travel`.
2. **Guardrail Check:** `supervisor_agent` validates that the request is travel-related and safe.
3. **Dynamic Routing:** Supervisor extracts trip constraints and selects needed agents (`flight_agent`, `hotel_agent`, `weather_agent`, `budget_agent`, `itinerary_agent`).
4. **Research & Synthesis:** Selected MCP agents gather flight, hotel, and weather data, followed by budget analysis and a draft itinerary.
5. **Human-in-the-Loop Pause:** `human_approval_agent` interrupts execution so the user can approve or submit revision feedback via `POST /api/travel/approve`.
6. **Final Plan:** `final_agent` produces the polished itinerary, which can be copied or downloaded as a PDF.

---

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Open a pull request
