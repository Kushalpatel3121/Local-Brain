# 🧠 Local-Brain

**Local-Brain** is a privacy-first Retrieval-Augmented Generation (RAG) system that allows you to chat with your local documents using AI.

Instead of sending your files to external services, Local-Brain indexes documents on your machine, retrieves relevant context, and generates answers grounded in your own knowledge base.

> Your documents. Your knowledge. Your brain.

---

## Features

* 📄 Ingest local documents (PDF, DOCX, TXT, Markdown)
* 🔍 Semantic search using vector embeddings
* 🤖 AI-powered question answering
* 🔒 Privacy-first local processing
* ⚡ Fast retrieval with vector databases
* 📚 Source-aware responses
* 🧩 Modular architecture for easy extension
* 🖥️ Local-first deployment

---

## How It Works

Local-Brain follows a Retrieval-Augmented Generation (RAG) workflow:

1. Documents are loaded from local storage.
2. Content is split into smaller chunks.
3. Chunks are converted into vector embeddings.
4. Embeddings are stored in a vector database.
5. User questions are embedded and matched against stored content.
6. Relevant context is retrieved.
7. An LLM generates an answer using the retrieved context.

```text
Documents
    ↓
Chunking
    ↓
Embeddings
    ↓
Vector Store
    ↓
Retrieval
    ↓
LLM
    ↓
Answer
```

---

## Project Structure

```text
local-brain/
├── data/               # Source documents
├── embeddings/         # Vector database storage
├── docs/               # Project documentation
├── src/
│   ├── ingestion/
│   ├── retrieval/
│   ├── embeddings/
│   ├── llm/
│   ├── api/
│   └── ui/
├── tests/
├── .env
├── .gitignore
├── README.md
├── requirements.txt
└── pyproject.toml
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/Kushalpatel3121/local-brain.git
cd local-brain
```

Create a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Technology Stack

* Python
* Vector Database (ChromaDB)
* Embedding Models
* Local LLMs (Ollama)
* FastAPI
* Streamlit

---

## Why Local-Brain?

Many AI-powered document assistants require uploading sensitive data to external services.

Local-Brain is designed around a different principle:

* Your files stay local.
* Your embeddings stay local.
* Your knowledge stays local.

You remain in control of your data while still benefiting from modern AI-powered retrieval and question answering.

---

## Contributing

Contributions are welcome.

Feel free to open issues, submit pull requests, or suggest new features.

---

## License

MIT License

See the LICENSE file for details.
