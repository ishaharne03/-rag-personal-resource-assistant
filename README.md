# RAG Personal Resource Assistant
**LangChain · Cohere · ChromaDB**

A Retrieval-Augmented Generation (RAG) pipeline that answers natural language questions about your own PDF documents — grounded responses, no hallucinations.

## How It Works

```
Indexing:   PDF  →  Text Extraction  →  Chunking  →  Cohere Embeddings  →  ChromaDB
                                                                               ↕
Querying:   Question  →  Embed  →  Similarity Search  →  Top-K Chunks  →  LLM  →  Answer
```

## Tech Stack

| Component | Role |
|-----------|------|
| **LangChain** | Orchestration via LCEL — chains retrieval, prompting, and generation |
| **Cohere** | Embeddings (`embed-english-v3.0`) + LLM (`command-r`) |
| **ChromaDB** | Local vector store — no external infrastructure needed |
| **pdfminer.six** | PDF text extraction |

## Demo

The notebook processes two landmark AI papers and lets you query them with natural language:

| Paper | Topic |
|-------|-------|
| [Attention Is All You Need (2017)](https://arxiv.org/abs/1706.03762) | Transformer architecture |
| [You Only Look Once / YOLO (2015)](https://arxiv.org/abs/1506.02640) | Real-time object detection |

**Example queries:**
- *"What is YOLO?"*
- *"How is Transformer different than YOLO?"*
- *"What are the 3 vectors in the Transformer architecture?"*

## Getting Started

1. Open the notebook in [Google Colab](https://colab.research.google.com/)
2. Get a free API key from [dashboard.cohere.com](https://dashboard.cohere.com/)
3. Add it as a Colab secret named `COHERE_KEY`
4. Upload your PDF files (or use the demo papers)
5. Run all cells

## Features

- End-to-end RAG pipeline built with LangChain Expression Language (LCEL)
- Persistent local vector store with ChromaDB
- Three query modes: `.invoke()`, `.batch()`, `.stream()`
- Drop-in support for any PDF documents
