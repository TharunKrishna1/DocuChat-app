# DocuChat App 📄🤖

[![Google Colab](https://img.shields.io/badge/Google%20Colab-Launch%20Notebook-orange?logo=googlecolab&logoColor=white)](https://colab.research.google.com/drive/1XFSZpLX7Yuf0EJ09s3BAGHE4mBMzvC6K?usp=sharing) 
[![LangChain](https://img.shields.io/badge/Framework-LangChain-blue?logo=langchain&logoColor=white)](https://www.langchain.com/)
[![ChromaDB](https://img.shields.io/badge/Vector%20DB-ChromaDB-red)](https://www.trychroma.com/)
[![HuggingFace](https://img.shields.io/badge/Embeddings-HuggingFace-yellow?logo=huggingface&logoColor=white)](https://huggingface.co/)
[![Google Gemini](https://img.shields.io/badge/LLM-Gemini--1.5--Flash-purple?logo=google&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![Security Verified](https://img.shields.io/badge/Security-No%20Hardcoded%20Keys-brightgreen?logo=shield&logoColor=white)](#security--environment-setup)

> **DocuChat App** is a Retrieval-Augmented Generation (RAG) notebook application that allows users to perform intelligent, context-aware Q&A on PDF documents using LangChain, HuggingFace embeddings, ChromaDB, and Google Gemini LLM.

---

## 🔗 Open in Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1XFSZpLX7Yuf0EJ09s3BAGHE4mBMzvC6K?usp=sharing)

Click the badge above or use this direct link to launch and execute the notebook in **[Google Colab](https://colab.research.google.com/drive/1XFSZpLX7Yuf0EJ09s3BAGHE4mBMzvC6K?usp=sharing)**.

---

## ⚡ Architecture & Workflow

The application follows a standard RAG pipeline to process documents, build a vector index, retrieve contextually relevant passages, and synthesize precise answers:

```mermaid
graph TD
    A[📄 PDF Document Source] -->|PyPDFLoader| B[🧩 Text Extraction]
    B -->|RecursiveCharacterTextSplitter| C[✂️ Text Chunks]
    C -->|all-mpnet-base-v2 Embeddings| D[🔢 Vector Embeddings]
    D -->|Persist| E[(🗄️ Chroma Vector Store)]
    
    F[❓ User Query] -->|Similarity Search| E
    E -->|Top-K Context Retrieval| G[📋 Relevant Context]
    G -->|Prompt + Context| H[🤖 Google Gemini 1.5 Flash]
    H -->|Grounded Answer + Sources| I[💬 DocuChat Response]
```

---

## ✨ Features

- **Automated PDF Ingestion**: Fetches and parses document contents directly from web URLs or local paths using `PyPDFLoader`.
- **Optimal Text Splitting**: Uses `RecursiveCharacterTextSplitter` (`chunk_size=1000`, `chunk_overlap=200`) to preserve context boundaries.
- **High-Dimensional Embeddings**: Leverages `sentence-transformers/all-mpnet-base-v2` via HuggingFace for accurate semantic representation.
- **Persistent Vector Storage**: Integrates `ChromaDB` for indexing and similarity search.
- **Context-Grounded Q&A**: Uses Google Gemini 1.5 Flash via `langchain-google-genai` to deliver accurate, hallucination-free answers tied strictly to document context.
- **Zero Hardcoded Secrets**: Designed with Google Colab Secrets (`userdata.get('GEMINI_API_KEY')`) and environment variable support for top security.

---

## 📁 Repository Structure

```text
DocuChat-app/
├── DocuChat_application.ipynb  # Primary Jupyter / Colab Notebook
├── .gitignore                  # Git ignore rules for secrets, DBs, and checkpoints
└── README.md                   # Comprehensive documentation
```

---

## 🔑 Security & Environment Setup

To keep your credentials secure, **never hardcode API keys directly in notebooks or code**.

### In Google Colab (Recommended)
1. Open the notebook in **[Google Colab](https://colab.research.google.com/drive/1XFSZpLX7Yuf0EJ09s3BAGHE4mBMzvC6K?usp=sharing)**.
2. Click on the **Secrets** icon (🔑) in the left sidebar.
3. Add a new secret named `GEMINI_API_KEY` and paste your Google AI Studio API key.
4. Enable **Notebook access** for the secret.

### Local Environment
Set the environment variable in your terminal before running:
```bash
export GEMINI_API_KEY="your-google-gemini-api-key"
```

---

## 🚀 Quickstart Guide

### 1. Prerequisites & Dependencies
Install the required Python packages:

```bash
pip install -qU langchain langchain-community pypdf langchain-text-splitters
pip install -qU langchain-huggingface sentence_transformers
pip install -qU langchain-chroma langchain-google-genai
```

### 2. Execution Flow inside Notebook
1. **Load Document**: Load target PDF via `PyPDFLoader`.
2. **Chunking**: Split raw text into manageable chunks.
3. **Embeddings & Vector Store**: Compute HuggingFace embeddings and store them in ChromaDB.
4. **Context Retrieval**: Run similarity queries against the vector store.
5. **Ask Questions**: Execute `docu_chat("Your question here")` to receive grounded answers.

---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **Framework** | LangChain |
| **Document Parsing** | PyPDF / PyPDFLoader |
| **Embeddings Model** | HuggingFace (`sentence-transformers/all-mpnet-base-v2`) |
| **Vector Database** | ChromaDB (`langchain-chroma`) |
| **Language Model** | Google Gemini 1.5 Flash (`langchain-google-genai`) |
| **Runtime** | Jupyter Notebook / Google Colab |

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page or submit a pull request.

---

## 📜 License

Distributed under the [MIT License](LICENSE).
