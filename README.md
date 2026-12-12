# Reflective RAG — Colab Workflow

A set of Google Colab notebooks for building, querying, evaluating, and serving a Reflective Retrieval-Augmented Generation (RAG) system with local Qdrant storage.

The workflows use the adjacent `reflective-rag` project directory and add Colab-specific patches for embedded Qdrant storage.

## Features

- Index PDF, TXT, MD, and DOCX documents into Qdrant
- Fall back to FinanceBench evidence pages when no local documents are provided
- Run reflective query rewriting and answer generation with LangGraph
- Inspect retrieval evidence, grounding feedback, and answer traces
- Compare baseline RAG with reflective RAG using SQuAD v2
- Expose the pipeline through FastAPI and a Gradio UI
- Support optional public access through ngrok

## Project Files

| File | Purpose |
|---|---|
| `01_reflective_rag_setup_and_ingest_colab.ipynb` | Configure Colab, install dependencies, and ingest documents |
| `02_reflective_rag_query_and_trace_colab.ipynb` | Run queries and inspect the reflective RAG trace |
| `03_reflective_rag_quick_eval_colab.ipynb` | Compare baseline and reflective RAG on a small SQuAD v2 sample |
| `04_reflective_rag_api_ui_colab.ipynb` | Start FastAPI, launch the Gradio UI, and optionally create an ngrok tunnel |
| `run_rag_from_rag_folder.py` | Run one sample question against the local RAG index |
| `requirements.txt` | Python dependencies |

## Required Project Layout

The notebooks and local runner expect this directory layout:

```text
myProjects/
├── RAG/
│   ├── 01_reflective_rag_setup_and_ingest_colab.ipynb
│   ├── 02_reflective_rag_query_and_trace_colab.ipynb
│   ├── 03_reflective_rag_quick_eval_colab.ipynb
│   ├── 04_reflective_rag_api_ui_colab.ipynb
│   ├── requirements.txt
│   └── run_rag_from_rag_folder.py
└── reflective-rag/
    ├── app.py
    ├── ingest.py
    ├── rag_pipeline.py
    ├── resources.py
    └── data/
```

In Colab, upload or clone the `reflective-rag` project at:

```text
/content/reflective-rag
```

## Colab Setup

1. Open `01_reflective_rag_setup_and_ingest_colab.ipynb` in Google Colab.
2. Add documents to `/content/reflective-rag/data/`.
3. Run every notebook cell from top to bottom.
4. Confirm that the notebook reports an indexed chunk count greater than zero.

The default local language model is:

```text
Qwen/Qwen2.5-1.5B-Instruct
```

The notebooks use embedded local Qdrant storage at `/content/qdrant_storage`.

## Add Documents

Supported document formats depend on the installed readers and loaders, but the ingestion workflow is intended for:

- PDF
- TXT
- Markdown
- DOCX

Place documents under:

```text
/content/reflective-rag/data/
```

If `data/` is empty, ingestion falls back to FinanceBench evidence pages.

## Run a Query

Open `02_reflective_rag_query_and_trace_colab.ipynb` and run the cells. The notebook prints:

- Pipeline status
- Decline reason, if applicable
- Grounding result
- Query rewrites
- Number of generations
- Retrieved evidence
- Grounding feedback
- Final answer
- Source documents

Example question:

```text
What is the FY2018 capital expenditure amount for 3M?
```

## Run Locally

Install dependencies from the working directory:

```powershell
python -m pip install -r requirements.txt
```

Then run:

```powershell
python run_rag_from_rag_folder.py
```

This script locates the adjacent `reflective-rag` directory, verifies that the local Qdrant collection contains indexed data, and asks the sample question.

> The local runner currently uses `rag_project/reflective-rag/data/qdrant_storage` if the adjacent project layout matches the script's configured base path. It raises an error if no documents have been indexed.

## API and UI

Use `04_reflective_rag_api_ui_colab.ipynb` to start the service. It launches Uvicorn on port `8000` and mounts the Gradio UI.

Local endpoints:

| Endpoint | Purpose |
|---|---|
| `GET /health` | Health check |
| `POST /ask` | Submit a question |
| `GET /ui` | Open the Gradio interface |

Example request:

```json
{
  "question": "What is the FY2018 capital expenditure amount for 3M?"
}
```

Example API call:

```powershell
Invoke-RestMethod -Method Post `
  -Uri "http://127.0.0.1:8000/ask" `
  -ContentType "application/json" `
  -Body '{"question":"What is the FY2018 capital expenditure amount for 3M?"}'
```

## Optional ngrok Tunnel

For public access in Colab:

```python
import os
os.environ['NGROK_AUTHTOKEN'] = 'your_token'
```

The notebook creates a tunnel for the FastAPI server and prints public URLs for `/health`, `/ui`, and `/ask`.

## Evaluation

`03_reflective_rag_quick_eval_colab.ipynb` loads a small SQuAD v2 validation sample and reports:

- Baseline grounding rate
- Reflective grounding rate
- Reflective answer rate

Set `RAG_API_BASE_URL` to evaluate against a running API, or leave it empty to run the reflective graph directly in the notebook.

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `LLM_MODEL` | `Qwen/Qwen2.5-1.5B-Instruct` | Hugging Face model used for generation |
| `TOP_K` | `4` | Number of retrieval results |
| `MAX_QUERY_REWRITES` | `2` | Maximum query rewrite attempts |
| `MAX_GENERATIONS` | `3` | Maximum generation attempts |
| `WANDB_MODE` | `disabled` | Weights & Biases mode |
| `HF_TOKEN` | — | Optional token for gated Hugging Face resources |
| `NGROK_AUTHTOKEN` | — | Optional ngrok authentication token |
| `RAG_API_BASE_URL` | — | Optional API URL for evaluation |

## Troubleshooting

### Project folder not found

Confirm that `reflective-rag` exists at `/content/reflective-rag` in Colab or beside `RAG` on the local machine.

### Index is empty

Run notebook `01` or call `ingest_documents()` after placing files in the data directory.

### API does not start

Verify that `uvicorn`, `app.py`, and the required dependencies are available in the project directory.

### Model download or authentication failure

Set `HF_TOKEN` before starting the pipeline if the selected Hugging Face model or dataset requires authentication.

## License

Add a project license before distributing or publishing this repository.
