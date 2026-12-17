# MediBot — Healthcare Document Q&A

A retrieval-augmented generation (RAG) prototype for asking questions about healthcare reference documents. MediBot combines semantic search with keyword retrieval and Gemini-generated responses through a Flask web interface.

**[Live demo](https://medibot-7cqk.vercel.app/)** · **[Portfolio](https://abbhayy.github.io/)**

> Educational prototype only. Responses may be incomplete or incorrect; this is not medical advice or a clinical decision-support system. Do not upload patient records, confidential information, or personal health data.

## Key capabilities

- PDF ingestion, document chunking and Hugging Face embeddings.
- Pinecone vector similarity search over indexed reference documents.
- Optional BM25 keyword retrieval after document upload; results are combined and deduplicated before generation.
- Gemini-powered responses grounded in retrieved document context.
- Flask interface with PDF upload and a conversational question input.
- Dockerfile and GitHub Actions workflow for AWS-based deployment.

## Architecture

~~~mermaid
flowchart LR
    A[PDF documents] --> B[Extract and chunk]
    B --> C[Hugging Face embeddings]
    C --> D[(Pinecone index)]
    U[User question] --> F[Flask]
    F --> D
    F --> E[BM25 when initialized]
    D --> R[Combine and deduplicate]
    E --> R
    R --> G[LangChain + Gemini]
    G --> H[Response]
~~~

| Component | Implementation |
| --- | --- |
| Web application | Python, Flask, HTML templates |
| Retrieval | Pinecone, BM25, Hugging Face embeddings |
| Generation | LangChain, Google Gemini |
| Deployment artifacts | Docker, GitHub Actions, AWS |

## Run locally

Prerequisites: Python 3.10, a Pinecone account and a Gemini API key.

~~~bash
git clone https://github.com/abbhayy/Medi-Bot.git
cd Medi-Bot
python -m venv .venv
source .venv/bin/activate
# Windows: .venv\Scripts\activate
pip install -r requirements.txt
~~~

Create a local file named .env in the repository root:

~~~dotenv
PINECONE_API_KEY=your_pinecone_key
GEMINI_API_KEY=your_gemini_key
~~~

Do not commit the .env file or log credential values. Put permitted reference PDFs in data/ and run:

~~~bash
python store_index.py
python app.py
~~~

Open http://localhost:8080. The indexing script creates or uses the medical-chatbot index (384-dimensional cosine embeddings); use your own Pinecone project. The app also supports uploading PDFs through its interface. Provider availability and model access may change; verify your configured Gemini model and dependency versions before deployment.

## Repository layout

| Path | Purpose |
| --- | --- |
| app.py | Flask application, PDF upload, retrieval and answer generation |
| store_index.py | Initial document ingestion and vector indexing |
| src/ | Chunking, embeddings, retrieval helpers and prompt |
| templates/ and static/ | Application interface |
| research/ | Exploratory notebooks |
| .github/workflows/ and Dockerfile | CI/CD and container configuration |

## Evaluation and next steps

Suggested manual checks: index a small permitted PDF, ask an in-document question, try an unrelated question, and upload an invalid file. Automated retrieval evaluation, citation display, upload validation, session isolation, production-safe logging, and deployment hardening are future improvements. The local run commands have not been re-tested as part of this documentation update.

## Credits and license

Based on the [Medical Chatbot with LLMs, LangChain, Pinecone, Flask and AWS tutorial](https://github.com/entbappy/Build-a-Complete-Medical-Chatbot-with-LLMs-LangChain-Pinecone-Flask-AWS). This repository's implementation uses Gemini and hybrid retrieval. See [LICENSE](LICENSE) for the Apache-2.0 license.
