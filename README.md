
# 🧠 Multimodal Knowledge Retrieval & Generation with RAG

This notebook demonstrates a multimodal Retrieval-Augmented Generation (RAG) system that extracts, indexes, and retrieves both textual and visual content from documents such as PDFs. It integrates vector databases and LLMs to generate context-aware responses.

## 🔍 Key Features

- PDF parsing using PyMuPDF or similar libraries
- Text and image extraction from documents
- Embedding and indexing content using Sentence Transformers
- Retrieval with FAISS or other vector stores
- Answer generation using LLMs (e.g., OpenAI, Hugging Face models)
- Optional evaluation using BERTScore or semantic similarity metrics

## 🧰 Tech Stack

- Python
- PyMuPDF (fitz)
- Sentence Transformers (e.g., `all-MiniLM-L6-v2`)
- FAISS (or compatible vector DB)
- OpenAI or Hugging Face Transformers
- Jupyter Notebook

## 🛡️ Security Best Practices

Ensure API keys (e.g., OpenAI) are handled securely using environment variables:

```python
import os
openai.api_key = os.getenv("OPENAI_API_KEY")
```

### Set your API key before running:

```bash
export OPENAI_API_KEY="your-key"     # macOS/Linux
set OPENAI_API_KEY="your-key"        # Windows CMD
```

## 🚀 How to Run

1. Clone the repo and install requirements:
```bash
pip install openai sentence-transformers PyMuPDF faiss-cpu
```

2. Set environment variables for any required API keys

3. Run the notebook:
```bash
jupyter notebook <your_notebook_filename>.ipynb
```

## 📌 License

For academic and demonstration purposes only. Ensure external data and APIs comply with usage terms.
