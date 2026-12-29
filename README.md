# NovaRAG

### A research copilot for materials science

NovaRAG combines document retrieval, materials-science context, and generative AI in one workspace. Ask questions about your research, explore crystal structures, or create a research report grounded in uploaded documents.

<p align="center">
  <img src="logo.png" alt="NovaRAG materials-science network logo" width="720">
</p>

<p align="center">
  <a href="https://nova-rag.vercel.app"><strong>Open the live app</strong></a>
  &nbsp;·&nbsp;
  <a href="https://novarag-api.onrender.com/docs"><strong>API docs</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/LLM-Groq-f55036" alt="Groq">
  <img src="https://img.shields.io/badge/Retrieval-FAISS%20%2B%20Pinecone-4f46e5" alt="FAISS and Pinecone">
  <img src="https://img.shields.io/badge/Domain-Materials%20Science-06b6d4" alt="Materials science">
</p>

## What you can do

- **Chat with research documents:** Upload PDFs and get answers with page-level source citations.
- **Explore materials data:** Add CIF or text files to a workspace and ask questions about their contents.
- **Search across knowledge sources:** Retrieve from a temporary, session-local FAISS index and, when configured, a shared Pinecone index.
- **Use live web results:** Enable DuckDuckGo search to bring current information into retrieval.
- **Generate research reports:** Run the Auto-Scholar workflow to plan queries, gather context, and stream a structured report.
- **Choose response speed or depth:** The app uses Groq-hosted Llama models, with quality and speed modes.
- **Work across devices:** Firebase sign-in and Firestore-backed chat sync are available in the web client.
- **Stream and export:** Watch responses arrive in real time and export research reports as PDF.

> AI-generated research can be incomplete or incorrect. Check important claims against the cited source material and primary literature.

## How it works

```text
Browser
  ├─ Chat UI, Firebase sign-in and chat sync
  └─ FastAPI API
       ├─ PDF parsing and page-aware citations
       ├─ Session-local FAISS retrieval
       ├─ Optional shared Pinecone retrieval
       ├─ Optional DuckDuckGo web search
       └─ Groq-hosted Llama responses and research reports
```

Uploaded PDF indexes and CIF/text context are held in server-side sessions; sessions expire after one hour. PDF chunks may be added to the shared Pinecone index only when the uploader opts in and Pinecone is configured.

## Run locally

### Requirements

- Python 3.10 or later
- API credentials for Groq and Hugging Face
- A Pinecone API key if you want shared knowledge-base retrieval

### Install

```powershell
git clone https://github.com/vrath1708-lab/NovaRag.git
cd NovaRag
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

On macOS or Linux, activate the virtual environment with:

```bash
source .venv/bin/activate
```

### Configure

The backend reads configuration from environment variables. Set credentials in your shell or deployment platform; the app does not load a `.env` file.

PowerShell:

```powershell
$env:GROQ_API_KEY = "your-groq-api-key"
$env:HF_TOKEN = "your-huggingface-token"
$env:PINECONE_API_KEY = "your-pinecone-api-key" # Optional
```

| Variable | Required | Purpose |
|---|---:|---|
| `GROQ_API_KEY` | Yes | Chat and report generation |
| `HF_TOKEN` | Yes | Text embeddings for retrieval |
| `PINECONE_API_KEY` | No | Shared vector search and opt-in document publishing |
| `FIREBASE_PROJECT_ID` | No | Backend Firebase token verification; defaults to `novarag-69b41` |
| `ALLOWED_ORIGINS` | No | Comma-separated CORS origins; defaults include the live app and local dev origins |

The Firebase web client also needs to be configured for your Firebase project in the frontend.

### Start the server

```powershell
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) for the app, [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) for the API reference, or [http://127.0.0.1:8000/health](http://127.0.0.1:8000/health) for service status.

## Deploy

The repository includes a single-page frontend and a FastAPI backend. Deploy them to your preferred static hosting and Python service, then:

1. Install backend dependencies with `pip install -r requirements.txt`.
2. Start the API with `uvicorn main:app --host 0.0.0.0 --port $PORT`.
3. Configure the environment variables above in the backend service.
4. Set `ALLOWED_ORIGINS` to the URL serving the frontend.
5. Configure Firebase Authentication and Firestore for the frontend project.

The live frontend is currently at [nova-rag.vercel.app](https://nova-rag.vercel.app), with its API hosted at [novarag-api.onrender.com](https://novarag-api.onrender.com).

## API endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Health and configured-service status |
| `POST` | `/upload` | Upload a PDF, CIF, or TXT file |
| `POST` | `/chat` | Stream a RAG-assisted chat response |
| `POST` | `/api/v1/research/stream` | Stream an Auto-Scholar research report |

Interactive API documentation is available at `/docs` when the server is running.

## Project layout

```text
.
├── app/
│   ├── main.py                 # FastAPI app and service initialization
│   ├── config.py               # Environment-based settings
│   ├── auth.py                 # Firebase token verification
│   ├── routers/                # Health, upload, chat, and research endpoints
│   └── services/               # Parsing, embeddings, retrieval, search, and LLM
├── index.html                  # Web client
├── logo.png                    # App branding
├── main.py                     # ASGI entry point
├── manifest.json               # Web app manifest
└── requirements.txt            # Python dependencies
```

## Contributor spotlight

**[@vrath1708-lab](https://github.com/vrath1708-lab)**<br>
Project contributions: **frontend · backend · RAG · deployment**

---

<p align="center">Built to make materials-science research easier to explore.</p>
