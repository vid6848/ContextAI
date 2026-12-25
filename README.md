# ContextAI

**An AI assistant that shows its work.** ContextAI answers questions using live data, your PDFs and what it remembers about you. Each answer comes with the steps it took and the sources it used.

[![CI](https://github.com/vid6848/ContextAI/actions/workflows/ci.yml/badge.svg)](https://github.com/vid6848/ContextAI/actions/workflows/ci.yml)
[![Live demo](https://img.shields.io/badge/demo-live-5b47f5)](https://contextai-ahp8.onrender.com)
![Python 3.13](https://img.shields.io/badge/python-3.13-3776AB?logo=python&logoColor=white)
![React 19](https://img.shields.io/badge/react-19-61DAFB?logo=react&logoColor=black)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**[Open the live demo](https://contextai-ahp8.onrender.com)**. No account is needed. The demo runs on free hosting that sleeps when idle, so the first visit can take one to two minutes.

![ContextAI answering a multi-tool question and a question about an attached PDF, with its agent steps and citations](docs/demo.gif)

## Contents

- [Overview](#overview)
- [Features](#features)
- [Try it](#try-it)
- [Results](#results)
- [Architecture](#architecture)
- [Design decisions](#design-decisions)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [API](#api)
- [Data model](#data-model)
- [Security and privacy](#security-and-privacy)
- [Testing and CI](#testing-and-ci)
- [Deployment](#deployment)
- [Project structure](#project-structure)
- [Limitations](#limitations)
- [Possible improvements](#possible-improvements)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Overview

Chat assistants often give an answer without showing where it came from. ContextAI records each stage of its work, from memory lookup to tool calls to document passages, and shows that record beside the answer. You can open a step to see its input and output, or follow a citation to the exact passage.

The project covers the full path of an AI product: an agent with tools, retrieval over documents, long-term memory, a streaming interface, sign-in, an evaluation suite and a deployment that fits in 512 MB of memory.

## Features

| Area | What it does |
|---|---|
| **Visible steps** | Shows a live, timed trace of memory, routing, tools and documents. Each step expands to its input and output. |
| **Tool use** | Calls tools in parallel and chains them for up to four rounds in one answer. |
| **PDF questions** | Handles topics, whole-document summaries, named pages and comparisons, with inline citations. Scanned pages are transcribed with Gemini vision. |
| **Long-term memory** | Extracts lasting facts and reconciles them, so "I moved to Pune" updates your city. You can edit or delete any memory. |
| **Reminders** | Understands plain-language times in your timezone and sends push notifications when no tab is open. |
| **Conversations** | Streams answers and supports stopping, editing, regenerating, renaming, searching and rating. |
| **Accounts** | Works as a guest. Signing in with Google or email carries your guest data into the account. |
| **Responsive interface** | Adapts from small phones to ultra-wide screens. |

### Tools the agent can call

| Tool | Source |
|---|---|
| Current weather, 5-day forecast, air quality | OpenWeather |
| Cryptocurrency price, 24-hour change, market cap | CoinGecko |
| Web search | Tavily |
| Calculator | Built in |
| Create and list reminders | Built in |
| Search and list documents | Your uploaded PDFs |

## Try it

| Prompt | What it shows |
|---|---|
| "What's the weather in Tokyo right now?" | A live lookup that skips the planning step |
| "Bitcoin and Ethereum prices, and how many ETH one BTC buys" | Two price lookups feeding a calculation |
| "Remember that I prefer answers with Python examples" | A preference that carries over to later chats |
| Attach a PDF, then "Summarize the PDF I uploaded" | A summary with citations that open the source passage |

## Results

Measured with the [evaluation suite](evals/run.py) on 100 labelled requests and 25 document questions.

| Measure | Result |
|---|---|
| Right tools chosen, hybrid router | **97%** |
| Right tools chosen, function calling alone | 94% |
| Requests answered with no planning call | 38%, all routed correctly, in a few milliseconds |
| Right passage ranked first | 100% |
| Answers supported by their passages | 100% |
| Admits when a document doesn't cover the question | 100% |
| Container memory, after warm-up / peak during a PDF upload | 239 MiB / 280 MiB |

The document questions all use one 10-section test handbook, so treat those scores as a regression check and not a general benchmark. A language model judges whether answers are supported by their passages.

## Architecture

```mermaid
flowchart LR
    UI["React app"] -- "REST + SSE" --> API["FastAPI"]
    API --> Agent

    subgraph Agent["LangGraph agent"]
        direction LR
        M["Recall memory"] --> R{"Hybrid router"}
        R -- "confident, single tool" --> T["Tool"] --> G["Answer"]
        R -- "otherwise" --> L["Function-calling loop"]
        G --> S["Save"]
        L --> S
    end

    L & G <--> LLM["Gemini"]
    T & L --> Tools["Weather · Crypto · Search<br/>Calculator · Reminders · Documents"]
    Agent --> DB[("Postgres + pgvector")]
    Agent -.-> LF["Langfuse"]
```

### How a request is answered

1. **Recall.** The agent loads the conversation and the memories relevant to the message.
2. **Route.** Two classifiers read the message. If they agree with enough confidence and only one tool is needed, that tool runs straight away. Otherwise Gemini plans the answer with function calling.
3. **Act.** Tools run, and web and document results are numbered so citations always point to the right source.
4. **Answer.** Text streams to the browser along with the trace. If the main model is unavailable, a fallback model answers.
5. **Save and learn.** The answer, its trace and its sources are stored. Lasting facts are then added to memory, updated or removed.

### How documents are searched

1. **Ingest.** The text and headings are extracted, and pages without text are transcribed from their images.
2. **Chunk and embed.** Passages keep their page and section, and are embedded with MiniLM (384 dimensions).
3. **Retrieve.** Named pages and whole-document questions read those passages directly. Other questions use vector search to collect extra candidates.
4. **Re-rank.** Candidates are scored on embedding similarity and keyword coverage. Those weak on both are dropped, unless you attached the file to your question.

## Design decisions

| Decision | Reason | Trade-off |
|---|---|---|
| Two classifiers must agree before skipping the planner | A wrong shortcut costs more than a slower answer | 62% of test requests still need a planning call |
| Vector search blended with keyword coverage | Names and exact terms can be missed by embeddings alone | The blend is fixed, so it may not suit every document |
| Embeddings run in-process with ONNX | No extra service or cost per call | Uses part of the 512 MB budget |
| A small HTTP client in place of an LLM SDK | Freed about 190 MB of memory | Provider features have to be added by hand |
| One graph for streaming and JSON | Both endpoints behave the same, and the visible trace is the saved one | Nodes must work with and without a stream |
| Postgres in production, SQLite and ChromaDB locally | Local setup needs no database | Two storage backends to maintain and test |

## Tech stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS, shadcn/ui, Zustand |
| **Backend** | Python, FastAPI, LangGraph, Server-Sent Events |
| **AI** | Gemini, MiniLM (ONNX), TF-IDF classifier, hybrid retrieval and re-ranking |
| **Data and auth** | Supabase Postgres, pgvector, Supabase Auth |
| **Local storage** | SQLite, ChromaDB |
| **Observability** | Langfuse |
| **Quality** | pytest, Vitest, Ruff, Oxlint, GitHub Actions |
| **Hosting** | Docker on Render |

## Getting started

### Requirements

- A [Gemini API key](https://aistudio.google.com/apikey)
- Docker, or Python 3.11+ and Node 20+ for development

### Run with Docker

```bash
git clone https://github.com/vid6848/ContextAI.git && cd ContextAI
cp .env.example .env     # then add your GEMINI_API_KEY
docker compose up        # http://localhost:8000
```

### Run for development

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
uvicorn src.backend.main:app --reload --port 8000

# in a second terminal
cd frontend && npm install && npm run dev            # http://localhost:5173
```

Without a database URL, data is kept in `./data` using SQLite and ChromaDB.

## Configuration

Settings are read from environment variables or `.env`. Only `GEMINI_API_KEY` is required.

| Variable | Default | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | none | Access to Gemini. **Required.** |
| `MODEL_NAME` | `gemini-3.5-flash-lite` | Main chat model |
| `FALLBACK_MODEL_NAME` | `gemini-3.1-flash-lite` | Used when the main model is unavailable |
| `OPENWEATHER_API_KEY` | none | Weather, forecast and air quality |
| `TAVILY_API_KEY` | none | Web search |
| `DATABASE_URL` | none | Postgres connection string. Empty means local storage. |
| `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` | none | Sign-in. Empty means guests only. |
| `AUTH_REQUIRED` | `false` | Turns guest access off |
| `ROUTER_MODE` | `hybrid` | `hybrid`, `llm` or `classifier` |
| `MAX_TOOL_ROUNDS` | `4` | Tool rounds allowed per answer |
| `MEMORY_MODE` | `llm` | `llm`, or `heuristic` for offline use |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_CONTACT` | generated keys | Push notifications. Set fixed keys in production. |
| `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY` | none | Tracing. Empty means off. |
| `RATE_LIMIT_CHAT_PER_MINUTE` | `20` | Chat requests per IP address |
| `RATE_LIMIT_UPLOAD_PER_MINUTE` | `5` | Uploads per IP address |
| `MAX_UPLOAD_MB` | `10` | Largest PDF accepted |

The complete list is in [`config.py`](src/backend/core/config.py).

## API

All routes start with `/api/v1`. Interactive documentation is served at `/docs` while the app is running.

| Method and path | Purpose |
|---|---|
| `POST /chat` | Answer a message and return JSON |
| `POST /chat/stream` | Answer a message as Server-Sent Events |
| `GET`, `POST /conversations` | List or create conversations |
| `PATCH`, `DELETE /conversations/{id}` | Rename or delete a conversation |
| `GET /conversations/{id}/messages` | Read a conversation |
| `PUT /conversations/{id}/messages/{message_id}/feedback` | Rate an answer |
| `GET`, `POST`, `DELETE /memories` | List, add or clear memories |
| `PATCH`, `DELETE /memories/{id}` | Edit or delete one memory |
| `POST /documents/upload` | Upload a PDF |
| `GET /documents`, `DELETE /documents/{id}` | List or delete documents |
| `GET`, `POST /reminders` | List or create reminders |
| `PATCH /reminders/{id}/complete`, `DELETE /reminders/{id}` | Complete or delete a reminder |

`GET /health` sits outside the prefix and is used by the hosting platform.

```bash
curl -X POST localhost:8000/api/v1/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "What is 15% of 2400?", "user_id": "demo"}'
```

The response holds the answer, the detected intent, any sources and the list of steps.

### Streaming events

| Event | Contents |
|---|---|
| `meta` | Conversation id and title |
| `step` | Progress of a memory, routing, tool or document step |
| `token` | The next piece of the answer |
| `done` | Tools used, sources, result cards and saved message ids |
| `memory` | Facts added, updated or removed |
| `title` | A generated title for a new conversation |
| `error` | A message that is safe to show the user |

Closing the connection stops generation and saves the partial answer.

## Data model

| Table | Holds |
|---|---|
| `conversations` | Title, owner and timestamps |
| `conversation_history` | Messages, with each answer's trace and sources |
| `memories` | Facts about a user and their embeddings |
| `document_chunks` | Passages, page numbers, sections and embeddings |
| `reminders` | Text, due time, timezone and status |
| `push_subscriptions` | Browser push endpoints |

Tables are created on first start from [`schema.sql`](src/backend/db/schema.sql). Embeddings are indexed with HNSW.

## Security and privacy

- **Sign-in.** Access tokens are verified against Supabase's public signing keys, so the server stores no authentication secret.
- **Data separation.** Queries are limited to the current user. A guest cannot use an account's id.
- **Database access.** Row Level Security is enabled with no policies, which blocks Supabase's public API from reading the tables.
- **Upload checks.** File size and content are checked, so renaming another file to `.pdf` does not work.
- **Abuse limits.** Chat and uploads are limited per IP address.
- **Safe errors.** Internal details and API keys stay out of responses. Tests cover this.
- **Container.** The app runs as an unprivileged user.

**What leaves the server:** messages, relevant memories and document passages are sent to Gemini to write answers, and scanned pages are sent as images. Search queries go to Tavily, and place names go to OpenWeather. If Langfuse is enabled, it receives the traces.

Guests are identified by an id held in their browser and not by a password. Sign in before storing anything sensitive, and avoid uploading confidential documents to the public demo.

## Testing and CI

```bash
ruff check src tests evals && pytest
cd frontend && npm run lint && npm run typecheck && npm test
python -m evals.run            # add --online for model-based evals
```

GitHub Actions runs these checks on each pull request and each push to `main`:

| Job | What it checks |
|---|---|
| Backend | Ruff and the test suite on local storage |
| Backend on Postgres | All 307 backend tests against Postgres with pgvector |
| Evaluations | Routing and retrieval scores. The build fails if they drop below their floors. |
| Frontend | Lint, types, 18 unit tests and the production build |
| Docker | Starts the image with 512 MB of memory, uploads a PDF, and fails above 480 MiB |

## Deployment

The app ships as one Docker image that serves both the API and the interface. The live demo runs on Render's free plan with data in Supabase. The [deployment guide](docs/DEPLOY.md) covers the database, sign-in, push keys and hosting.

## Project structure

```
ContextAI/
├── src/backend/
│   ├── agent/         LangGraph agent and its tools
│   ├── api/           Routes and request handling
│   ├── classifier/    Hybrid router
│   ├── core/          Settings, rate limits and tracing
│   ├── db/            Postgres stores, schema and embeddings
│   ├── llm/           Gemini client with fallback
│   ├── memory/        Long-term memory
│   ├── rag/           PDF parsing, OCR, retrieval and re-ranking
│   ├── reminders/     Time parsing and push notifications
│   └── tools/         Weather, crypto, search and calculator
├── frontend/          React app
├── evals/             Evaluation suite and datasets
├── tests/             Backend tests
├── docs/              Deployment guide and demo
└── Dockerfile
```

## Limitations

- **The evaluation set is small.** Its 125 examples were written for this project, so they may not reflect everyday use.
- **Reminders need a running server.** On hosting that sleeps, a push notification can arrive late.
- **PDFs only.** Uploads are capped at 10 MB, and at most 20 scanned pages are transcribed per file.
- **Forecasts stop at five days.** Later dates fall back to web search.
- **Rate limits live in memory.** They reset on restart and assume a single server process.
- **Answers can be wrong.** The trace and citations are there so you can check them.

## Possible improvements

- Evaluate on public question-answering datasets and longer documents
- Support Word, text and web page sources
- Move rate limits and reminder delivery into shared services so the app can scale out

## Troubleshooting

| Problem | What to try |
|---|---|
| The demo shows a loading page | The server is waking up. Wait up to two minutes. |
| "The AI model is temporarily unavailable" | Gemini is busy or over quota. Try again shortly. |
| Weather or web search fails locally | Add `OPENWEATHER_API_KEY` or `TAVILY_API_KEY`. |
| No sign-in button | Set `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY`. |
| Reminders stop after a redeploy | Set fixed VAPID keys, as described in the [deployment guide](docs/DEPLOY.md). |
| "Too many requests" | Wait for the time given in the `Retry-After` header. |

## Contributing

Bug reports and suggestions are welcome in [Issues](https://github.com/vid6848/ContextAI/issues). For code changes, open an issue first, add a test for new behaviour, and run the commands under [Testing and CI](#testing-and-ci) before opening a pull request.

## License

Released under the [MIT License](LICENSE).

## Author

Built by [Vidhi Patel](https://github.com/vid6848).
