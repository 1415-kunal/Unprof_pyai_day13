# 📄 Text Chunking Utility for RAG Applications

A Python-based NLP project that extracts text from PDF documents, preprocesses the extracted text, applies multiple text chunking strategies, generates metadata for each chunk, and exports the processed chunks in JSON format.

This project demonstrates one of the most important preprocessing steps in **Retrieval-Augmented Generation (RAG)** systems, where large documents are divided into smaller, meaningful chunks before being indexed into a vector database.

---

## 🚀 Project Overview

Large Language Models (LLMs) have context window limitations and cannot efficiently process large documents at once. To overcome this limitation, documents are split into smaller chunks while preserving as much contextual information as possible.

This project implements different chunking techniques and prepares PDF documents for downstream AI applications such as document chatbots, semantic search, and RAG pipelines.

---

## ✨ Features

- Extract text from PDF documents
- Clean and preprocess extracted text
- Sentence-based chunking
- Paragraph-based chunking
- Fixed-size word chunking
- Chunk overlap implementation
- Metadata generation
- Export processed chunks to JSON
- Analyze chunk statistics
- Visualize chunk distribution

---

## 📂 Project Structure

```
Text_Chunking_Utility/
│
├── data/
│   └── World Bank Group Annual Report 2025.pdf
│
├── output/
│   └── chunks.json
│
├── notebook.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🛠️ Technologies Used

- Python
- Pandas
- pdfplumber
- NLTK
- Matplotlib
- JSON
- Regular Expressions (re)

---

## 📋 Workflow

```
PDF Document
      │
      ▼
Extract Text
      │
      ▼
Text Cleaning
      │
      ▼
Sentence Chunking
      │
      ▼
Paragraph Chunking
      │
      ▼
Fixed-Size Chunking
      │
      ▼
Chunk Overlap
      │
      ▼
Metadata Generation
      │
      ▼
JSON Export
```

---

## 🧠 Chunking Strategies

### 1. Sentence Chunking

The document is tokenized into sentences using NLTK. Multiple sentences are grouped together to form meaningful chunks.

---

### 2. Paragraph Chunking

The extracted text is divided using paragraph separators. Some PDFs may not preserve paragraph formatting during extraction, so paragraph chunking depends on the document layout.

---

### 3. Fixed-Size Chunking

The cleaned text is divided into chunks containing a fixed number of words.

Example:

- Chunk Size: **200 words**
- Overlap: **20 words**

This approach is widely used in production RAG systems.

---

## 🔁 Chunk Overlap

Chunk overlap helps preserve context between consecutive chunks.

Example:

```
Chunk 1
Words 1–200

Chunk 2
Words 181–380
```

Repeating a small portion of text improves retrieval quality and prevents important information from being split across chunk boundaries.

---

## 🏷️ Metadata

Each generated chunk contains metadata that can be used later during retrieval.

Example:

```json
{
    "chunk_id": 1,
    "page": 3,
    "word_count": 200,
    "text": "..."
}
```

Metadata includes:

- Chunk ID
- Page Number
- Word Count
- Chunk Text

---

## 📊 Project Output

The processed chunks are stored in **JSON** format.

Example:

```json
[
  {
    "chunk_id": 1,
    "page": 1,
    "word_count": 200,
    "text": "..."
  },
  {
    "chunk_id": 2,
    "page": 1,
    "word_count": 190,
    "text": "..."
  }
]
```

---

## 📈 Analysis

The project also performs basic analysis, including:

- Total pages processed
- Total chunks generated
- Average words per chunk
- Largest chunk
- Smallest chunk
- Number of chunks per page
- Word count distribution
- Chunk distribution visualization

---

## ▶️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Text_Chunking_Utility.git
```

Move into the project directory

```bash
cd Text_Chunking_Utility
```

Install the required packages

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook
```

Open `notebook.ipynb` and execute all cells.

---

## 📌 Applications

This project can be used as a preprocessing pipeline for:

- Retrieval-Augmented Generation (RAG)
- AI Document Chatbots
- Semantic Search Systems
- Knowledge Base Search
- PDF Question Answering
- Vector Databases (FAISS, ChromaDB, Pinecone)

---

## 🎯 Learning Outcomes

By completing this project, you will understand:

- PDF text extraction
- Text preprocessing
- Sentence tokenization
- Paragraph chunking
- Fixed-size chunking
- Chunk overlap
- Metadata generation
- JSON data storage
- Document preprocessing for RAG systems

---

## 🔮 Future Improvements

- Recursive Text Chunking
- LangChain Text Splitters
- Token-based Chunking
- Semantic Chunking
- FAISS Vector Database Integration
- OpenAI Embeddings
- Document Question Answering System

---
