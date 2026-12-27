# automotive-rag-assistant

> **Status:** Work in Progress

A lightweight Retrieval-Augmented Generation (RAG) prototype for querying technical automotive documents, specifications, and manuals (PDFs) with verifiable page citations.

## Planned Architecture
- **Ingestion:** PDF text extraction & chunking with page metadata
- **Retrieval:** Local vector store / embeddings search
- **Generation:** LLM-grounded Q&A returning exact source pages
- **UI:** Interactive Streamlit web interface

## Tech Stack (Planned)
Python · Streamlit · Google GenAI SDK · Vector Search (FAISS / ChromaDB)
