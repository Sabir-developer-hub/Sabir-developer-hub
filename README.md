### Hi, I'm Sabir 👋

**AI Engineer in the making** · LLM agents, RAG & evals · Python + C++ · Software Engineering @ Air University · Open to internships & freelance

I build LLM systems the way production teams do: my own agent loops instead of frameworks, retrieval I can measure, and evals that tell me when a change makes things worse. Every number in my READMEs comes from a real run.

---

### 🔎 Featured: [citewise](https://github.com/Sabir-developer-hub/citewise)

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

### 🛠️ What I work with

**Languages:** Python · C++
**LLM systems:** tool calling, RAG, embeddings, LLM-as-judge evals · Gemini, Claude and OpenAI APIs
**Backend & delivery:** FastAPI · Docker · GitHub Actions · pytest

### 🚧 Building next

A structured-extraction service: messy PDFs in, validated JSON out, with accuracy measured field by field.
