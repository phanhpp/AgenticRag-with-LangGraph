# 🤖 Advanced RAG Systems: CRAG and Agentic RAG

This repository demonstrates two cutting-edge Retrieval-Augmented Generation (RAG) implementations using LangGraph:

1. **CRAG (Corrective RAG)** - Self-correcting RAG with document grading and web search fallback
2. **Agentic RAG** - Autonomous agent-based RAG with dynamic decision-making

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- OpenAI API key
- Tavily API key (for web search)
- LangSmith API key (for tracking)

### Environment Setup

Create a `.env` file with your API keys:

```bash
OPENAI_API_KEY=your_openai_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

## 📊 Architecture Overview

### CRAG (Corrective RAG)
```
Query → Retrieve → Grade Documents → Generate Answer
         ↓                ↓
    Web Search ←── Rewrite Query (if documents irrelevant)
```

**Key Features:**
- ✅ Document relevance grading
- ✅ Automatic query rewriting
- ✅ Web search fallback
- ✅ Quality-controlled generation

### Agentic RAG
```
Query → Agent Decision → Tool Selection → Generate Answer
                ↓              ↓
            Retrieve    Check Relevance
                ↓              ↓
         Grade Documents → Rewrite if needed
```

**Key Features:**
- 🤖 Autonomous decision-making
- 🛠️ Tool-based architecture
- 📊 State management with LangGraph
- 🔄 Adaptive query handling

## 🔧 Key Components

### 1. Document Indexing
- Web document loading from Lilian Weng's blog
- Text chunking and embedding generation
- ChromaDB vector store setup

### 2. CRAG Implementation
- Document relevance grader
- Query rewriter for improved search
- Web search integration with Tavily
- LangGraph state management

### 3. Agentic RAG
- Tool-based agent architecture
- Dynamic retrieval decisions
- Message-based state handling
- Autonomous query processing
