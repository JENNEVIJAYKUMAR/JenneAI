# 🧠 JenneAI 🔥
Enterprise AI Knowledge Assistant powered by RAG, LangChain & Groq ⚡

---

## 🌐 Live App
👉 https://jenneAI.streamlit.app/

---

## 🚀 Overview

JenneAI is an intelligent **Enterprise AI Knowledge Assistant** that enables users to interact with organizational documents using natural language.

Unlike traditional chatbots, JenneAI combines **Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), Vector Search, and Conversation Memory** to deliver **accurate, context-aware, and source-grounded responses** from enterprise knowledge bases.

Built using **Python, Streamlit, LangChain, Groq, FAISS, and Hugging Face Embeddings**, JenneAI provides a modern **ChatGPT-style experience** for enterprise document intelligence.

---

## ✨ Features

📄 Intelligent document question answering  
🧠 Retrieval-Augmented Generation (RAG)  
🔍 Semantic search using vector embeddings  
📚 Multi-document support (PDF, DOCX, TXT)  
⚡ Ultra-fast responses with Groq LLM  
💾 Conversation memory for contextual chats  
🎯 Accurate source-based answers  
📑 Automatic document chunking & indexing  
🔎 Context-aware information retrieval  
💬 ChatGPT-style conversational interface  
📌 Multi-chat sessions  
➕ New Chat functionality  
✏️ Rename chats  
🗑️ Delete chats  
📥 Export chat history  
📋 Copy responses (ChatGPT-style)  
🎨 Modern premium dark UI  
🚀 Deployed on Streamlit Cloud

---

## 🧠 How It Works

```
User Uploads Documents
          ↓
Document Processing
          ↓
Text Chunking
          ↓
Vector Embedding Generation
          ↓
FAISS Vector Database
          ↓
Semantic Retrieval (RAG)
          ↓
Groq LLM Reasoning
          ↓
Context-Aware Response
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|--------|------------|
| Frontend | Streamlit |
| Backend | Python |
| LLM | Groq (LLaMA 3.3 70B) |
| AI Framework | LangChain |
| RAG Workflow | LangChain RAG |
| Embeddings | Hugging Face Transformers |
| Vector Database | FAISS |
| Document Processing | PyPDF2, Docx2txt |
| Deployment | Streamlit Cloud |

---

## 📂 Project Structure

```
JenneAI/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── documents/
├── vectorstore/
├── utils/
│   ├── embeddings.py
│   ├── retriever.py
│   ├── rag_pipeline.py
│   └── document_loader.py
└── .streamlit/
    └── secrets.toml
```

---

## ⚙️ Setup & Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/JenneAI.git
cd JenneAI
```

---

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

---

### 3. Add API Keys

Create folder:

```
.streamlit/
```

Create file:

```
secrets.toml
```

Add:

```toml
GROQ_API_KEY="your_groq_api_key"
HUGGINGFACE_API_KEY="your_huggingface_api_key"
```

---

### 4. Run the application

```bash
streamlit run app.py
```

---

## 🧠 RAG Pipeline

```
Enterprise Documents
          ↓
Text Extraction
          ↓
Chunking
          ↓
Embeddings
          ↓
FAISS Vector Store
          ↓
Similarity Search
          ↓
Relevant Context
          ↓
Groq LLM
          ↓
Final Answer with Sources
```

---

## 🌐 Deployment

JenneAI is deployed using **Streamlit Cloud**.

---

## 📌 Future Enhancements

🤖 Multi-Agent AI Workflow  
🔄 Hybrid Search (Keyword + Semantic)  
🌍 Multi-language Document Support  
🎙️ Voice-based Document Chat  
📊 Knowledge Analytics Dashboard  
📁 Cloud Storage Integration (Google Drive, SharePoint)  
👥 Role-Based Access Control (RBAC)  
⚡ MCP Tool Integration  
🧠 Long-Term Memory Support

---

## 👨‍💻 Author

**Vijay Kumar Jenne**

---
