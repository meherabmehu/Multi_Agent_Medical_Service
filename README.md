# 🩺 Multi-Agent Medical Service

An AI-powered multi-agent medical assistant that combines **Large Language Models (LLMs)**, **Retrieval-Augmented Generation (RAG)**, **medical image analysis**, **PubMed literature search**, and **web intelligence** to support healthcare-related decision making.

---

# 📌 Project Overview

Multi-Agent Medical Service is a modular healthcare AI platform where specialized AI agents collaborate to analyze medical images, retrieve trusted medical knowledge, search scientific literature, and generate context-aware responses.

The system integrates multiple AI components into a unified workflow to improve the quality, transparency, and reliability of medical assistance.

---

# ✨ Features

- 🤖 Multi-Agent AI Architecture
- 🧠 Retrieval-Augmented Generation (RAG)
- 📚 PubMed Literature Search
- 🌐 Web Search Integration
- 🫁 Chest X-ray Analysis
- 🧠 Brain Tumor Detection
- 🩹 Skin Lesion Classification
- 🛡️ AI Guardrails
- 📂 Medical Document Processing
- 🔎 Semantic Search with Qdrant
- 🐳 Docker Support
- 🌐 Browser-based User Interface

---

# 🛠 Tech Stack

## AI & Machine Learning

- Python
- Large Language Models (LLMs)
- LangChain
- Retrieval-Augmented Generation (RAG)

## Computer Vision

- Brain Tumor Classification
- Chest X-ray Analysis
- Skin Lesion Classification

## Knowledge Retrieval

- Qdrant Vector Database
- PubMed Search
- Web Search

## Deployment

- Docker
- GitHub Actions

---

# 📂 Repository Structure

```text
Multi_Agent_Medical_Service/
│
├── agents/
│   ├── image_analysis_agent/
│   ├── rag_agent/
│   ├── web_search_processor_agent/
│   └── guardrails/
│
├── sample_images/
├── templates/
├── uploads/
├── app.py
├── config.py
├── ingest_rag_data.py
├── Dockerfile
├── requirements.txt
└── LICENSE
```

---

# 🔄 System Workflow

```text
User Query
      │
      ▼
Agent Router
      │
      ├──────────────┐
      │              │
      ▼              ▼
Image Agent      RAG Agent
      │              │
      ▼              ▼
Medical AI     Qdrant Search
      │              │
      └──────┬───────┘
             │
             ▼
PubMed / Web Search
             │
             ▼
LLM Response Generator
             │
             ▼
Final Medical Response
```

---

# 🤖 AI Agents

### Image Analysis Agent

- Brain Tumor Detection
- Chest X-ray Classification
- Skin Lesion Classification

### RAG Agent

- Document Parsing
- Query Expansion
- Semantic Search
- Response Generation

### Web Search Agent

- PubMed Search
- Web Knowledge Retrieval
- Evidence Collection

### Guardrails

- Input Validation
- Safe Response Generation

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/meherabmehu/Multi_Agent_Medical_Service.git
```

Create a virtual environment

```bash
python -m venv .venv
```

Activate it

```bash
pip install -r requirements.txt
```

Run the application

```bash
python app.py
```

Or run using Docker

```bash
docker build -t medical-agent .
docker run -p 5000:5000 medical-agent
```

---

# 🎯 Future Improvements

- Multi-modal LLM Support
- Voice-based Medical Assistant
- Medical Report Generation
- Clinical Decision Support
- Drug Interaction Detection
- FHIR Integration
- Hospital Information System Integration

---

# 👨‍💻 Author

**Md. Meherab Hossain Talukder**

- GitHub: https://github.com/meherabmehu
- LinkedIn: https://www.linkedin.com/in/meherab-talukder-5046a141b/
- Kaggle: https://www.kaggle.com/mdmeherabhossain

---

# 📄 License

This project is licensed under the Apache 2.0 License.
