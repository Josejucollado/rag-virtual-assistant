# Docente virtual — a RAG tutor for an Operating Systems course

[![tests](https://github.com/Josejucollado/rag-virtual-assistant/actions/workflows/tests.yml/badge.svg)](https://github.com/Josejucollado/rag-virtual-assistant/actions/workflows/tests.yml)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

Since I started my Computer Science degree, I have been interested in the application of Artificial Intelligence to solve educational problems, and RAG (Retrieval-Augmented Generation) has emerged as a powerful technique for building intelligent tutoring systems. This project is the culmination of my learning and research in this area, and I am excited to share it with you.

I started working on it during my Icaro grant during 3 months. At first I thought it was a really straightforward project but i was totally wrong, when i dived deeper and deeper into the RAG system, i realized that there were many things to consider. So i didn't stop my research on my own until I had the chance to continue the project with my final degree project (TFG).


# Overview 

The RAG (Retrieval-Augmented Generation) system is a good method to have a question answering chatbot in which we can ingest documents and ask questions about them in a closed and private environment.

The main advantages we get with this approach are the following:

- We have complete control over the different pieces that compose our pipeline.
- The system is completely isolated, which is really useful for sensitive data.
- We have complete traceability of the answers thanks to the citations.
- RAG prevents hallucinations thanks to chat templates and prompt engineering.
- It can be fine-tuned for any corpus of documents, so it's completely customizable.

Although we tested out many frameworks such as LlamaIndex, we decided to use LangChain as our main framework given its versatility.

# How to use the project

To run the repository locally and test the RAG through the web UI, follow these steps.

### Prerequisites

- **Python 3.12+** (see [`pyproject.toml`](pyproject.toml))
- A **Blablador API token** (`BLABLADOR_API_KEY`) from [Helmholtz Codebase](https://codebase.helmholtz.cloud) (with `read_user` scope). It provides free access to the embeddings, generator, and query-rewriter models. The cross-encoder reranker runs locally on CPU.

### 1. Local setup

1. **Clone the repository and create a virtual environment:**

   ```bash
   git clone https://github.com/Josejucollado/rag-virtual-assistant.git
   cd rag-virtual-assistant
   python -m venv .venv
   ```

   Activate it:
   - **Linux / macOS:** `source .venv/bin/activate`
   - **Windows (PowerShell):** `.\.venv\Scripts\Activate.ps1`

2. **Install dependencies:**

   On Linux without a GPU, install CPU-only PyTorch first so `sentence-transformers` does not download multi-GB CUDA packages:

   ```bash
   pip install torch --index-url https://download.pytorch.org/whl/cpu
   ```

   Then install the core dependencies for the RAG, CLI, and web UI:

   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment variables:**

   Copy [`.env.example`](.env.example) to `.env` and set your `BLABLADOR_API_KEY`:

   ```bash
   cp .env.example .env
   ```

   *(On Windows PowerShell: `Copy-Item .env.example .env`)*

   > Keep temporary experiment overrides (such as `RERANK_K` or `ESTILO_RESPUESTA`) in your shell rather than inside `.env`, because [`rag/config.py`](rag/config.py) loads `.env` with `override=True`.

4. **Build the ChromaDB vector index:**

   The course Markdown files are already included in `data/documentacion_md/`, while the vector store (`chroma_db_blablador/`) is not tracked in git. Generate the index before launching the UI:

   ```bash
   python -m cli.process_md --reset
   ```

   *(Optional: run `python -m cli.process_md --dry-run` first to inspect chunking statistics without calling the API.)*

5. **Start the Web UI:**

   ```bash
   python -m web
   ```

   This launches the FastAPI server at `http://127.0.0.1:8000` and opens your browser automatically. Useful flags from [`web/__main__.py`](web/__main__.py):
   - `--sin-navegador`: do not open a browser tab automatically.
   - `--puerto 8080`: use a custom port.
   - `--recargar`: enable auto-reload when editing source files.

   On startup, [`web/nucleo.py`](web/nucleo.py) builds the in-memory BM25 index and loads the local Hugging Face cross-encoder (`cross-encoder/mmarco-mMiniLMv2-L12-H384-v1`) in a background thread while the UI displays a loading screen.

### 2. Testing the RAG in the UI

Once the loading screen finishes, use the three views in the sidebar:

- **Documentos (`#/documentos`)**: Browse and search the Operating Systems PDFs and Markdown documents, preview PDFs alongside their indexed sections and chunks, or download them.
- **Chat (`#/chat`)**: Ask questions about the course (or click one of the suggested prompts) and test multi-turn follow-up questions. Answers stream over SSE with clickable `[n]` citations pointing to the exact retrieved chunk, and out-of-corpus questions should trigger the refusal response (`"No tengo la suficiente información para contestar a su pregunta."`).
- **Sistema (`#/sistema`)**: Inspect the active models, retrieval/chunking parameters, and corpus statistics reported by `/api/estado`. You can also explore the OpenAPI docs at `/api/docs`.

You can test different RAG configurations in the UI by overriding environment variables in your shell before running `python -m web` (the **Sistema** view reflects the active values):

```bash
# Example (Linux/macOS): disable reranker and return 3 chunks
USAR_RERANKER=0 RERANK_K=3 python -m web
```

```powershell
# Example (PowerShell)
$env:USAR_RERANKER="0"; $env:RERANK_K="3"; python -m web
```

### 3. Alternative: Run with Docker Compose

If you prefer containers ([`compose.yaml`](compose.yaml)):

1. Copy `.env.example` to `.env` and fill in `BLABLADOR_API_KEY`.
2. Build the vector index into the Docker volume (only needed if the image was built without `INDICE_URL`):
   ```bash
   docker compose run --rm web python -m cli.process_md --reset
   ```
3. Start the web UI at `http://localhost:8000`:
   ```bash
   docker compose up
   ```

### 4. Running automated tests (optional)

The unit/API test suite runs offline without API keys or ChromaDB:

```bash
pip install -r requirements-dev.txt
ruff check .
python -m pytest -q
```

> The code, comments and UI are in Spanish, the language of the course and the thesis.

<!-- Screenshots: add docs/img/chat.png and docs/img/documentos.png and uncomment.
![Chat with cited sources](docs/img/chat.png)
-->


## License

Code under the [MIT License](LICENSE). The course material in `data/` belongs to
its authors at the Universidad de Jaén and is not covered by that license.
