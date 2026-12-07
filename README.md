# Local LLM RAG System

> Retrieval-Augmented Generation (RAG) from First Principles using Python, Ollama, local embedding models, and custom cosine similarity search.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-green)
![RAG](https://img.shields.io/badge/RAG-Offline-orange)
![NumPy](https://img.shields.io/badge/NumPy-Semantic%20Search-blue)
![Status](https://img.shields.io/badge/Status-Active-success)

---

## Overview

This project demonstrates the core mechanics of a Retrieval-Augmented Generation (RAG) system implemented from scratch without using frameworks such as LangChain, ChromaDB, or FAISS.

The system ingests Markdown documents, generates embeddings using a local embedding model, performs similarity search using cosine similarity, retrieves the most relevant context, and sends that context to a configurable local Large Language Model (LLM) running through Ollama.

Everything runs locally and completely offline.

---

# Architecture

![System Architecture](assets/architecture.png)

---

# Retrieval Process

![Retrieval Process](assets/retrieval_process.png)

---

## Features

- ✅ 100% Local Execution
- ✅ No Cloud APIs Required
- ✅ Offline RAG
- ✅ Configurable Chat Models
- ✅ Configurable Embedding Models
- ✅ Multi-Document Support
- ✅ Markdown Document Ingestion
- ✅ Custom Retrieval Logic
- ✅ Semantic Search
- ✅ Cosine Similarity Ranking
- ✅ Hallucination Prevention
- ✅ Lightweight and Framework-Free

---

## Technology Stack

### Core Technologies

- Python
- Ollama
- NumPy
- Requests

### Models

**Chat Models**

Examples:

```text
qwen3:4b-instruct
gemma4:26b
```

Any Ollama-compatible chat model can be used.

**Embedding Model**

```text
nomic-embed-text
```

---

## How It Works

```text
Markdown Documents
       │
       ▼
Document Chunking
       │
       ▼
Embedding Generation
       │
       ▼
Vector Creation
       │
       ▼
Question Embedding
       │
       ▼
Cosine Similarity Search
       │
       ▼
Top-K Retrieval (k=3)
       │
       ▼
Context Construction
       │
       ▼
Local LLM
       │
       ▼
Grounded Answer
```

---

## Project Structure

```text
local-llm-rag-system
│
├── assets
│   ├── architecture.png
│   ├── retrieval_process.png
│   ├── models.png
│   ├── successful_query.png
│   └── grounded_response.png
│
├── docs
│   ├── astronomy.md
│   ├── academy.md
│   └── additional_documents.md
│
├── local_llm_rag.py
│
├── requirements.txt
│
└── README.md
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/local-llm-rag-system.git

cd local-llm-rag-system
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / macOS

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install numpy requests
```

---

## Install Ollama

Download Ollama:

https://ollama.com

Pull Embedding Model:

```bash
ollama pull nomic-embed-text
```

Pull Chat Model:

```bash
ollama pull qwen3:4b-instruct
```

or

```bash
ollama pull gemma4:26b
```

---

## Configuration

Modify the following variables inside:

```python
local_llm_rag.py
```

```python
EMBED_MODEL = "nomic-embed-text"

CHAT_MODEL = "qwen3:4b-instruct"
```

---

## Usage

Place Markdown files inside:

```text
docs/
```

Run:

```bash
python local_llm_rag.py
```

Example:

```text
Question:
Who founded Aurora Space Academy?

Question:
What type of telescope is located in the observatory?

Question:
When are emergency drills conducted?
```

---

# Example Queries

### Valid Question

```text
What steps must students complete before leaving for a holiday break?
```

### Answer

```text
Students must secure all laboratory equipment, remove food from dormitory refrigerators, and submit a departure form through the Campus Portal before leaving for a holiday break.
```

---

## Screenshots

### Available Models

![Available Models](assets/models.png)

---

### Successful Retrieval

![Successful Retrieval](assets/successful_query.png)

---

### Grounded Response

![Grounded Response](assets/grounded_response.png)

---

# Hallucination Prevention

This project intentionally restricts the LLM to answering only from the retrieved context.

Prompt:

```text
Answer the question only using context below.

If the answer is not in the context,
say "I don't know".
```

This ensures that generated answers remain grounded in the indexed documents.

### Example

**Question**

```text
What are the top 5 brightest galaxies in the universe?
```

**Answer**

```text
I don't know
```

The response above is expected and demonstrates retrieval-grounded generation rather than unrestricted language model completion.

---

## Why This Project?

Many RAG projects rely heavily on external frameworks.

This project demonstrates a deeper understanding of the underlying mechanics by implementing:

- Embedding generation
- Vector similarity search
- Semantic retrieval
- Context assembly
- Prompt construction
- Hallucination mitigation

using lightweight Python code and local models.

---

## Future Enhancements

- [ ] PDF Support
- [ ] DOCX Support
- [ ] Metadata Filtering
- [ ] Hybrid Search
- [ ] Conversation Memory
- [ ] Streamlit UI
- [ ] Evaluation Metrics
- [ ] Source Attribution
- [ ] Advanced Chunking Strategies

---

## Learning Outcomes

This project demonstrates practical experience with:

- Retrieval-Augmented Generation (RAG)
- Local LLM Deployment
- Semantic Search
- Embeddings
- Vector Similarity
- Prompt Engineering
- Hallucination Prevention
- AI Engineering Fundamentals

---

## License

MIT License