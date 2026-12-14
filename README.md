# Agentic AI & RAG – Hands-on Learning

This repository documents my hands-on learning and practical implementation of **Generative AI, LLMs, Retrieval-Augmented Generation (RAG), and Agentic AI concepts** using Python and LangChain.

The goal is to understand core concepts, explore practical implementations, and build AI-powered applications through structured learning and experimentation.

## Repository Structure

| Folder | Description |
|---|---|
| `1_simple_llm_calling` | Basic LLM integration and API calls |
| `2_health_analysis` | Health data analysis agent |
| `3_vector_db` | Vector databases using ChromaDB |
| `4_rag_basics` | Retrieval-Augmented Generation fundamentals |
| `5_single_agent` | Single-agent workflows |
| `6_memory` | Memory management in AI agents |
| `7_multimodal` | Multimodal AI (vision and text) |
| `8_guardrails` | AI safety and guardrails |
| `9_eval` | AI application evaluation |
| `10_project_shopping_agent` | Shopping agent implementation |
| `11_project_telecom_chatbot` | Telecom chatbot using RAG |

## Tech Stack

- **Language:** Python
- **LLM Framework:** LangChain
- **Vector Database:** ChromaDB
- **Notebook Environment:** Jupyter
- **LLM Providers:** Google AI, Groq
- **Tracing & Monitoring:** LangSmith

## Getting Started

### Prerequisites

- Python 3.14+
- [uv](https://docs.astral.sh/uv/) (recommended) or pip

### Installation

Clone the repository:

```bash
git clone <repo-url>
cd agentic-ai-crash-course
```

Install dependencies using uv:

```bash
uv sync
```

Alternatively, using pip:

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate

pip install -e .
```

### Environment Configuration

Create a `.env` file using the sample configuration:

```bash
cp .env.sample .env
```

Add your API credentials:

```env
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
LANGSMITH_API_KEY=your_langsmith_api_key
```

API resources:

- [Google AI Studio](https://aistudio.google.com/)
- [Groq Console](https://console.groq.com/)
- [LangSmith](https://smith.langchain.com/)

### Running Notebooks

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the numbered folders and execute the notebooks to explore each implementation.

## Learning Approach

The repository follows a structured, hands-on approach:

1. Understand LLM fundamentals and API integration.
2. Explore vector databases and embeddings.
3. Implement RAG workflows.
4. Understand agent workflows and memory.
5. Explore multimodal AI, guardrails, and evaluation.
6. Build practical AI-powered applications.

## Purpose

This is a learning and experimentation repository focused on strengthening my practical understanding of LLMs, RAG systems, and AI application development.

---

**Learning through implementation, experimentation, and continuous improvement.**