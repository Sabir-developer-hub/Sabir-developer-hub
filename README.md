### Hi, I'm Sabir 👋

**AI Engineer in the making** · LLM agents, RAG & evals · Python + C++ · Software Engineering @ Air University · Open to internships & freelance

I build LLM systems the way production teams do: my own agent loops instead of frameworks, retrieval I can measure, and evals that tell me when a change makes things worse. Every number in my READMEs comes from a real run.

---

## Projects

| | | |
|---|---|---|
| 🔎 **[citewise](#-citewise)** | **[📄 fieldwise](#-fieldwise)** | **[🔀 routewise](#-routewise)** |
| A research agent that cites every claim and checks its own citations | Structured data from documents, scans and photos, with evidence for every field | An LLM gateway: one endpoint for every model, with fallbacks, caching and budgets |

---

### 🔎 [citewise](https://github.com/Sabir-developer-hub/citewise)

A research agent that answers questions from your documents and the web, **cites every claim, and checks its own citations before you see them.**

![citewise demo](https://raw.githubusercontent.com/Sabir-developer-hub/citewise/main/docs/demo.gif)

- **Own agent loop** with one interface for Gemini, Claude, OpenAI and local models (Ollama)
- **RAG**: structure-aware chunking, embeddings, BM25, hybrid search, and a persistent incremental index
- **Citation checking**: every citation is matched against what the agent actually read; bad ones trigger an automatic repair round
- **Evals**: an LLM judge scores each claim, and is itself calibrated against hand-labelled claims (0 false passes)
- **Benchmarks** of models, search modes and the repair loop on quality, latency and cost per question
- Streaming web UI, Docker image, 82 offline tests, CI on every push

| on the 12-question eval | result |
|---|---|
| facts found | 100% |
| citations verified | 100% |
| claims supported (judge) | 89% |
| cost per question | ~$0.0016 |

---

### 📄 [fieldwise](https://github.com/Sabir-developer-hub/fieldwise)

Pulls structured data out of invoices, whether they arrive as PDFs, scans or phone photos. **Every value comes with the text it was read from on the page and a confidence**, and anything doubtful goes to a review queue instead of slipping through.

[![fieldwise: a phone photo of an invoice and the fields extracted from it](https://raw.githubusercontent.com/Sabir-developer-hub/fieldwise/main/docs/card.png)](https://github.com/Sabir-developer-hub/fieldwise)

- **Grounding**: each field is checked against the document text, with fuzzy matching for OCR, so made-up values are caught
- **Business rules and repair**: line items must add up to the total, and a failed rule triggers a targeted repair that can't win by deleting data
- **Three routes for images**: OCR, vision, or both, compared on held-out scans and photos
- **Confidence and review**: per-field scores and a local review page; corrections are saved as new answer keys
- **Field-level evals** that record and replay model answers, so CI catches regressions without calling a model
- HTTP API with background batch jobs, Excel and CSV export, Docker, 134 offline tests

| on held-out scans and photos | result |
|---|---|
| fields correct (vision) | 100% |
| fields correct (OCR) | ~80% |
| OCR errors sent to review | 77 of 89 |
| cost per page | ~$0.002–0.003 |

---

### 🔀 [routewise](https://github.com/Sabir-developer-hub/routewise)

An OpenAI-compatible gateway in front of Gemini, OpenAI, Claude and local models. **Apps call one endpoint; routewise handles keys, caching, routing, retries and cost tracking.**

[![routewise: your app calls routewise, which sits in front of Gemini, OpenAI, Claude and local models](https://raw.githubusercontent.com/Sabir-developer-hub/routewise/main/docs/card.png)](https://github.com/Sabir-developer-hub/routewise)

- **Works with any OpenAI client**: the Claude API is translated both ways, including tool calls and streaming
- **Reliability**: retries with backoff, fallbacks to the next model, and circuit breakers that skip a failing one
- **Response cache** shared by streamed and plain requests
- **Virtual keys** with spend budgets, rate limits and model allowlists
- **Routing**: cheapest or fastest, learned from live traffic
- **Request log**: tokens, cost and latency for every request, on a live dashboard
- Benchmarks, Docker, 85 offline tests

[![routewise dashboard](https://raw.githubusercontent.com/Sabir-developer-hub/routewise/main/docs/dashboard.jpg)](https://github.com/Sabir-developer-hub/routewise#routing-and-dashboard)

| measured | result |
|---|---|
| latency added to a request (p50) | under 1 ms |
| cache hit | 5.5 ms |
| success with two upstreams each failing 30% | 68% → 99% |

---

### 🛠️ What I work with

**Languages:** Python · C++
**LLM systems:** tool calling, RAG, embeddings, structured extraction, LLM-as-judge evals, LLM gateways · Gemini, Claude and OpenAI APIs
**Documents:** OCR, vision models, PDF rendering
**Backend & delivery:** FastAPI · SQLite · Docker · GitHub Actions · pytest
