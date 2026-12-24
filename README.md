# RU-Student-Assistant
A Streamlit assistant for Rutgers Business School resources, using FAISS and BM25 hybrid search with Groq-powered answers.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-red)
![Retrieval](https://img.shields.io/badge/Search-FAISS%20%2B%20BM25-green)
![Model API](https://img.shields.io/badge/LLM-Groq-orange)

## Features

- Ask questions about contacts, events, courses, requirements, and student life.
- Route questions to a broad topic using lightweight intent detection.
- Search with SentenceTransformers embeddings and FAISS, plus BM25 keyword ranking.
- Combine semantic and keyword results with Reciprocal Rank Fusion (RRF).
- Inspect the source passages retrieved for each answer in the Streamlit app.
- Build structured JSON files for contacts, events, and requirement references during ingestion.

## Example questions

- Who should I contact about the MITA program?
- What events are listed in the student resource documents?
- What requirements or credit information is included for a program?
- Which student organizations are mentioned?

## Architecture

```mermaid
flowchart TD
    subgraph Build[Build the local knowledge base]
        Files[Text files in data/] --> Parse[Parse sections and metadata]
        Parse --> Chunks[Split documents into chunks]
        Chunks --> Embed[SentenceTransformers embeddings]
        Embed --> FAISS[FAISS vector index]
        Chunks --> BM25[BM25 keyword index]
        Parse --> JSON[Structured JSON files]
        FAISS --> Artifacts[Saved artifacts in output/]
        BM25 --> Artifacts
        JSON --> Artifacts
    end

    subgraph Ask[Answer a student question]
        User[Student question] --> Router{Intent router}
        Router --> Dense[Semantic search with FAISS]
        Router --> Sparse[Keyword search with BM25 and category boost]
        Dense --> Fusion[RRF rank fusion]
        Sparse --> Fusion
        Fusion --> TopK[Top retrieved passages]
        TopK --> Prompt[Build context prompt]
        User --> Prompt
        Prompt --> Model[Groq API: Llama 3.1 8B Instant]
        Model --> Answer[Answer in Streamlit with retrieved sources]
    end

    Artifacts -. loaded by .-> Dense
    Artifacts -. loaded by .-> Sparse
```

## Tech stack

| Part | Technology |
| --- | --- |
| Interface | Streamlit |
| Embeddings | SentenceTransformers, `all-MiniLM-L6-v2` |
| Vector search | FAISS (`faiss-cpu`) |
| Keyword search | BM25 (`rank_bm25`) |
| Ranking combination | Reciprocal Rank Fusion |
| Answer generation | Groq OpenAI-compatible API with `llama-3.1-8b-instant` |
| Language | Python |

## Project structure

```text
RUStudentAssist/
├── app.py                 # Streamlit chat interface
├── ingest.py              # Parse documents and build indexes
├── retrieval.py           # Intent routing, FAISS, BM25, and RRF
├── generator.py           # Answer generation through Groq
├── evaluate.py            # Evaluation utilities
├── list_models.py         # Model listing helper
├── test_gemini.py         # Gemini API experiment
├── data/
│   ├── contacts.txt
│   ├── courses.txt
│   ├── events.txt
│   ├── general.txt
│   ├── student_life.txt
│   └── requirements.txt   # Resource text, not Python dependencies
├── requirements.txt       # Python package dependencies
├── .streamlit/config.toml # Streamlit configuration
└── output/                # Generated indexes and JSON (created at runtime)
```

## Setup

You need Python 3.10 or later and a Groq API key.

```bash
git clone https://github.com/YOUR-USERNAME/RUStudentAssist.git
cd RUStudentAssist
python -m venv .venv
```

Activate the environment:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install the packages:

```bash
python -m pip install -r requirements.txt
```

Set your Groq API key in the terminal session. Keep the key private and do not commit it to GitHub.

```bash
# macOS / Linux
export GROQ_API_KEY="your-groq-api-key"

# Windows PowerShell
$env:GROQ_API_KEY="your-groq-api-key"
```

## Build the indexes

From the repository root, run:

```bash
python ingest.py
```

This processes the text files in `data/`, writes the FAISS and BM25 retrieval artifacts and structured JSON files to `output/`, and may download the embedding model the first time it runs. The generated `output/` files are ignored by Git, so rebuild them after cloning.

## Run the app

```bash
streamlit run app.py
```

Open the local address shown by Streamlit, enter a question, and expand **View Retrieved Sources** to review the passages used by the answer.

## Notes and limitations

- The assistant can only retrieve information present in the files under `data/`.
- The resource collection and event details may become outdated. Check official Rutgers pages for current information.
- Search results and generated responses can be incomplete or incorrect; review the displayed sources before relying on an answer.
- The project uses a simple keyword based intent router and does not personalize results to individual students.

## License

This repository does not currently include a license file. Add a license only if you have the rights to license all included project contents.

