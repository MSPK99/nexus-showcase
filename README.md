# NEXUS — Multi-Source AI Research Assistant

<div align="center">

**An intelligent multi-agent research platform that ingests documents, searches the web, and delivers AI-powered answers with source citations — in 25+ languages with voice support.**

[Features](#features) · [Demo](#demo) · [Architecture](#architecture) · [Tech Stack](#tech-stack) · [How It Works](#how-it-works)

</div>

---

## What It Does

NEXUS is a production-grade AI research assistant that combines **document intelligence** with **real-time web search** and **multi-agent orchestration** to answer complex questions. Upload any document, ask a question in any language, and get accurate, cited answers — streamed in real-time with voice input/output support.

**Built for:** Businesses and professionals who need fast, accurate answers from their own documents + the web, without switching between tools.

---

## Demo

🎥 **Video Walkthrough:** [Watch on Loom](PASTE_YOUR_LOOM_LINK_HERE)

### Main Chat Interface
> Ask questions, upload documents, and get AI-powered answers with streaming responses, source citations, and confidence scoring.

![Main Chat Interface](screenshots/01-main-chat.png)

### Document Upload & Management
> Multi-format document ingestion with automatic parsing, intelligent chunking, and session-scoped vector storage.

![Document Upload](screenshots/02-document-upload.png)

### Multi-Agent Pipeline Visualizer
> Real-time visualization showing which agents are active — Route → Retrieve → Rerank → Synthesize — with adaptive timing that reflects actual backend processing.

![Pipeline Visualizer](screenshots/03-pipeline-visualizer.png)

### Multilingual Conversation
> Ask in one language, get answers in another. Auto-detects language and responds naturally in 25+ languages.

![Multilingual Support](screenshots/04-multilingual.png)

### Voice Input/Output
> Speak your questions via Groq Whisper and hear answers read aloud with 300+ voice options via Microsoft Edge TTS.

![Voice Feature](screenshots/05-voice-feature.png)

---

## Architecture

![System Architecture](docs/architecture.svg)

The system is organized in 5 layers:

**Layer 1 — Input/Output:** Text or voice queries in any of 25+ languages. Responses stream token-by-token via Server-Sent Events with inline citations.

**Layer 2 — Query Processing:** A multi-stage pipeline that detects language, translates to English for processing, resolves multi-turn references (pronouns, "tell me more"), analyzes query intent, and makes a routing decision. After synthesis, the response is translated back to the user's language.

**Layer 3 — Agent Pipeline (LangGraph):** Three specialized agents orchestrated via a LangGraph state graph with conditional routing:
- **Retrieval Agent** — Session-scoped hybrid search (semantic + keyword), followed by a reranking and context compression pipeline. Supports HyDE (hypothetical document embedding) and parallel query expansion. Resolves parent-child chunk relationships and deduplicates.
- **Web Search Agent** — Dual-provider search (Tavily primary, DuckDuckGo fallback) with query optimization, result deduplication, caching, and optional content enrichment.
- **Synthesis Agent** — Builds numbered context from all sources, calls the LLM with strict citation instructions, computes a multi-factor confidence score, extracts follow-up suggestions, and formats the final response.

**Layer 4 — Tools & Services:** ChromaDB, Tavily, Groq LLM (DeepSeek/Llama/Mixtral), Groq Whisper, Edge TTS, Google Translate, DuckDuckGo, PDF export.

**Layer 5 — Storage:** Session-scoped vector store (ChromaDB), persistent conversation sessions (JSON-backed), tool traces and logs.

---

## Features

### Core AI Capabilities
- **3-Agent Architecture** — Retrieval, Web Search, and Synthesis agents orchestrated via LangGraph with conditional routing (retrieval-only, web-only, both, or direct LLM)
- **RAG Pipeline** — Documents are parsed, chunked using 4 strategies, embedded, and stored in ChromaDB for session-scoped semantic retrieval
- **Advanced Retrieval** — Hybrid search → reranking → context compression → parent-child chunk deduplication
- **Query Intelligence** — Multi-turn resolution (handles pronouns, follow-ups), HyDE generation, and parallel query expansion
- **Confidence Scoring** — Multi-factor composite score: 30% retrieval quality + 25% content depth + 25% grounding + 20% source coverage

### Document Intelligence
- **5 Format Parsers** — PDF, DOCX, TXT, web URLs, and YouTube transcripts, each implementing a shared abstract interface
- **4 Chunking Strategies** — Semantic (meaning boundaries), recursive (hierarchical splitting), parent-child (preserves context hierarchy), and code-aware (respects function boundaries)
- **Source Citations** — Every answer includes inline [SOURCE N] citations linked to specific document sections
- **Smart Summary Detection** — Detects when users want a broad overview vs. a specific answer, and adjusts retrieval accordingly

### Multilingual & Voice
- **25+ Languages** — Auto-detection with translation at input/output boundaries. Supports Telugu, Hindi, Chinese, Spanish, French, German, Japanese, Korean, Arabic, and more
- **Voice Input** — Groq Whisper API for speech-to-text transcription
- **Text-to-Speech** — Microsoft Edge TTS with 300+ voice options, adjustable speed and pitch
- **Auto-play** — Optional automatic audio playback of responses

### Production Features
- **Real-Time Streaming** — Token-by-token SSE streaming at ~33 words/sec with fallback to synchronous endpoint
- **Session Management** — Persistent conversation sessions with history, titles, and disk-backed storage (survives server restarts)
- **Pipeline Visualizer** — Adaptive 4-stage animation (Route → Retrieve → Rerank → Synthesize) that reflects real backend processing
- **3 Themes** — Void (purple), Midnight (blue), Aurora (green) with smooth CSS transitions
- **Health Monitoring** — 15-second heartbeat with latency display, connectivity status bars
- **Command Palette** — ⌘K for actions, ⌘F for message search, ⌘E for export, ⌘T for theme cycling
- **PDF Export** — Server-side PDF generation of conversations
- **Responsive Design** — Full mobile support with swipe navigation, safe area insets, touch-optimized controls

---

## Tech Stack

|        Layer     |  Technology|                      Purpose                                 |
|------------------|------------|----------------------------------------------------------------|
| **Orchestration** | LangGraph | Multi-agent state graph with conditional routing |
| **Backend** | FastAPI (Python, async) | API server with SSE streaming |
| **LLM** | Groq (DeepSeek / Llama / Mixtral) | Language model inference via OpenRouter |
| **Vector DB** | ChromaDB | Session-scoped embedding storage & hybrid search |
| **Embeddings** | Sentence Transformers | Document & query embedding generation |
| **Chunking** | 4 custom strategies | Semantic, recursive, parent-child, code-aware |
| **Retrieval** | Reranker + Context Compressor | Precision retrieval with parent-chunk resolution |
| **Parsers** | 5 custom format parsers | PDF, DOCX, TXT, URL, YouTube transcript extraction |
| **Web Search** | Tavily + DuckDuckGo | Dual-provider with caching, dedup, content enrichment |
| **Voice Input** | Groq Whisper API | Speech-to-text transcription |
| **Voice Output** | Microsoft Edge TTS | Text-to-speech with 300+ voices |
| **Translation** | Google Translate | 25+ language support with auto-detection |
| **Frontend** | HTML, CSS, JavaScript | Custom responsive dashboard |
| **Streaming** | Server-Sent Events | Real-time token streaming with typed events |
| **Sessions** | JSON-backed persistent store | Conversation history surviving server restarts |

---

## How It Works

### Query Flow
```
User Question (any language)
    ↓
Language Detection → Translate to English (if needed)
    ↓
Multi-turn Resolution (resolve pronouns, "tell me more")
    ↓
Query Analysis → Routing Decision
    ↓
┌─────────────────────┬────────────────┐
│ Retrieval Agent     │ Web Search     │  ← conditional
│ (session-scoped)    │ Agent          │     routing
│                     │                │
│ Hybrid Search       │ Tavily         │
│ → Reranker          │ → DuckDuckGo   │
│ → Compressor        │ → Dedup        │
│ → Parent Dedup      │ → Cache        │
└─────────┬───────────┴───────┬────────┘
          ↓                   ↓
      Synthesis Agent (always runs)
      → Build context → LLM call → Citations
      → Confidence scoring → Follow-ups
          ↓
Translate response back to user's language
          ↓
Stream via SSE (token-by-token) → UI renders
```

### Ingestion Flow
```
File Upload / URL / YouTube Link
    ↓
Parser (PDF / DOCX / TXT / URL / YouTube)
    ↓
Smart Chunking (auto-selects strategy)
  • Semantic: split by meaning boundaries
  • Recursive: hierarchical text splitting
  • Parent-child: preserves chunk hierarchy
  • Code-aware: respects function/class boundaries
    ↓
Embed (sentence-transformers)
    ↓
Store in ChromaDB (session-scoped)
    ↓
Register source → UI refresh
```

---

## Technical Deep-Dives

Detailed architecture diagrams for specific subsystems:

| Diagram | What It Shows |
|---------|--------------|
| [Pipeline Visualizer](docs/pipeline_visualizer.svg) | Route → Retrieve → Rerank → Synthesize stages, thinkSteps feed, 3-agent constellation |
| [Ingestion & RAG Index](docs/ingestion_rag-index.svg) | Upload → parsing → 4 chunking strategies → embedding → ChromaDB → citations |
| [Chat Handling](docs/chat.svg) | Input dock → send() → SSE stream reader → finalize + metadata enrichment |
| [Final Product Flow](docs/final_product_flow.svg) | Sessions, knowledge base, ask, live pipeline, answer & output |

---

## Project Highlights

- **20+ Python modules** across agents, parsers, retrieval, chunking, and services
- **5 document parsers** with a shared abstract interface for extensibility
- **4 chunking strategies** with automatic selection based on document type
- **2-stage retrieval pipeline** (reranker + context compressor) for precision
- **Dual web search providers** with automatic fallback and result caching
- **Multi-factor confidence scoring** with 4 weighted components
- **Session isolation** — each chat tab has its own document scope and history
- **Full conversation persistence** — sessions survive server restarts
- **3 visual themes** with CSS custom properties and smooth transitions
- **Keyboard-first UX** — command palette, shortcuts, cycling placeholders

---

## Roadmap

- [x] Multi-agent RAG pipeline with LangGraph orchestration
- [x] 4 chunking strategies (semantic, recursive, parent-child, code-aware)
- [x] Reranking + context compression retrieval pipeline
- [x] Query analysis, HyDE, and parallel query expansion
- [x] Multi-turn conversation resolution
- [x] Multi-format parsing (PDF, DOCX, TXT, URL, YouTube)
- [x] Dual web search (Tavily + DuckDuckGo fallback)
- [x] Real-time streaming responses (SSE) with typed events
- [x] 25+ language support with auto-detection and translation
- [x] Voice input (Groq Whisper) + TTS output (Edge TTS, 300+ voices)
- [x] Session management with persistent disk-backed storage
- [x] Multi-factor confidence scoring with grounding analysis
- [x] PDF export of conversations
- [x] Adaptive pipeline visualization
- [x] 3 visual themes (Void, Midnight, Aurora)
- [x] Command palette and keyboard shortcuts
- [ ] Multi-user authentication
- [ ] Database-backed session storage (PostgreSQL)
- [ ] Spreadsheet and presentation parsing
- [ ] Fine-grained citation highlighting in source documents

---

## Access

The full source code is maintained in a **private repository**.

If you're a potential client or collaborator and would like a live demo or code walkthrough, please reach out:

📧 praneethkumar.m@yahoo.com
🔗 [GitHub](https://github.com/MSPK99)

---

<div align="center">

**Built by [Sai Praneeth Kumar Molleti](https://github.com/MSPK99)**

M.Sc. Robotics & AI — University of Glasgow

</div>