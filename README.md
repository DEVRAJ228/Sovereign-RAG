# Multi-format Document Chatbot (RAG with Ollama)

This repository implements a retrieval-augmented generation (RAG) pipeline that ingests multi-format documents (PDF, DOCX, PPTX, images, spreadsheets, etc.), builds a vector store using sentence-transformers + FAISS, and answers natural-language questions using an LLM served locally via Ollama.

The goal is a simple, extensible demo you can run locally to experiment with document QA, OCR, and semantic search.

## Highlights

- Ingests many document types and extracts text and table content.
- Uses Tesseract OCR when native extraction fails (images, scanned PDFs).
- Produces embeddings with `sentence-transformers` and indexes them with `faiss` for fast retrieval.
- Uses Ollama as the LLM backend to generate grounded answers from retrieved contexts.

## Quick start (Windows PowerShell)

1. Create and activate the provided virtual environment or create a new one. If you want to use the included `chatbot_env` venv, run (PowerShell):

```powershell
# If you want to activate the existing venv in this repo
.\chatbot_env\Scripts\Activate.ps1

# Or create & activate a new venv
python -m venv .venv; .\.venv\Scripts\Activate.ps1
```

2. Install Python dependencies:

```powershell
pip install -r requirements.txt
```

3. Requirements & external installs

- Install Tesseract OCR (separate system install). Add the Tesseract executable to your PATH or set `pytesseract.pytesseract.tesseract_cmd` in code.
- Install and run Ollama (https://ollama.com/) locally and ensure the Ollama daemon is running and accessible from the machine.

4. Run the app

```powershell
python app.py
```

The interactive CLI will load the initial files (see `data/`), build the vector index, and let you ask questions or upload new files at runtime.

## How it works (high level)

1. Ingestion: `document_loader.py` handles different file formats and returns plain text. It falls back to OCR for images and scanned pages.
2. Indexing: `qa_chain.py` uses `SentenceTransformer` to embed text chunks and `faiss` to build a similarity index.
3. Retrieval: Given a query, the index returns top-k relevant chunks.
4. Generation: Retrieved chunks are passed to Ollama (via `ollama` Python client) to generate a grounded answer.

## Key files

- `app.py` — Simple CLI: loads data, extracts URLs, builds index, and provides interactive Q&A/upload flow.
- `document_loader.py` — Extracts text from PDF, DOCX, PPTX, XLSX, CSV, JSON, images and plain text.
- `qa_chain.py` — Embedding, FAISS index building, search and Ollama chat/generation helpers.
- `vector_store.py` — Helper functions to create/save/load FAISS indexes (alternate utility).
- `web_extractor.py` — Extracts URLs and fetches readable text from web pages.
- `utils.py` — Small helpers: text cleaning and chunking.
- `requirements.txt` — Python dependencies used by the project.

## Configuration notes

- Models: By default the project uses `all-MiniLM-L6-v2` for embeddings and expects an Ollama model name (e.g. `llama3.2`) for generation. Adjust names in `qa_chain.py` or via small wrappers.
- Tesseract: On Windows, install Tesseract and ensure the binary is on PATH. If installed to a custom location, set `pytesseract.pytesseract.tesseract_cmd`.
- Ollama: Requires a local Ollama installation. See Ollama docs for model download and server setup.

## Troubleshooting

- FAISS/pip issues: Use `faiss-cpu` (already in `requirements.txt`) to avoid GPU build problems.
- Memory: Large documents produce many chunks; lower `chunk_size` or increase `overlap` in `qa_chain.py` to tune recall vs. memory.
- Encoding/Unicode: If you encounter decoding errors, ensure files are opened with the correct encoding (UTF-8) or preprocess binaries.

## Next steps / Improvements

- Add persistent vector store saving/loading (currently supported via `vector_store.py`).
- Add unit tests and CI for ingestion and search pipelines.
- Add a web UI (FastAPI/Streamlit) and batching for large corpora.

## License & Credits

This repository is a personal project. Feel free to reuse the ideas and code snippets, and add an appropriate open-source license if you plan to publish or share widely.

---

If you want, I can also add a short demo script, a minimal tests folder, or a small FastAPI wrapper for a web UI — tell me which one and I’ll implement it next.
