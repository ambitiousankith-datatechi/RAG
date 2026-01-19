# 🤖 Agentic RAG System

> A professional, modern, and production-ready Retrieval-Augmented Generation (RAG) system powered by LangGraph, LangChain, and OpenAI.

[![FastAPI](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)](https://streamlit.io)
[![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://langchain.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-000000?style=for-the-badge&logo=langgraph&logoColor=white)](https://langchain-ai.github.io/langgraph/)
[![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com)

---

## 🚀 Overview

This repository implements a modular **Agentic RAG System** designed to provide intelligent answers by processing web-based documentation and utilizing a sophisticated reasoning loop via **LangGraph**. Whether you prefer a sleek web interface or a fast terminal experience, this system has you covered.

### ✨ Key Features

- **🧠 Agentic Reasoning**: Uses LangGraph to build complex, state-aware reasoning loops for more accurate retrieval and generation.
- **🌐 Web Document Ingestion**: Seamlessly processes content from URLs into searchable vector representations.
- **🖥️ Dual Interface**: 
  - **Streamlit UI**: A beautiful, interactive web dashboard for real-time querying.
  - **CLI Mode**: A lightweight, interactive terminal interface for power users.
- **🔍 Vector-Based Search**: Powered by **FAISS** for lightning-fast and relevant document retrieval.
- **🛠️ Modular Architecture**: Clean separation of concerns between ingestion, configuration, state management, and graph building.

---

## 🛠️ Tech Stack

- **Core Framework**: Python 3.10+, LangChain, LangGraph
- **LLM**: OpenAI GPT-4o (configurable)
- **Vector Database**: FAISS (In-memory)
- **UI Framework**: Streamlit
- **Document Processing**: BeautifulSoup4
- **Environment Management**: python-dotenv

---

## 🏁 Getting Started

### 📋 Prerequisites

- Python 3.10 or higher
- An OpenAI API Key

### ⚙️ Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd code
   ```

2. **Set up a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   # Windows
   .\venv\Scripts\activate
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure Environment Variables:**
   Create a `.env` file in the root directory and add your OpenAI API Key:
   ```env
   OPENAI_API_KEY=your_actual_api_key_here
   ```

---

## 🕹️ Usage

### 📊 Option 1: Streamlit Dashboard
Launch the interactive web interface:
```bash
streamlit run streamlit_app.py
```

### 💻 Option 2: CLI Interactive Mode
Run the command-line application:
```bash
python main.py
```
*Note: The script will run example questions first, then ask if you want to enter interactive mode.*

---

## 📂 Project Structure

```text
.
├── src/
│   ├── config/             # Configuration and LLM initialization
│   ├── document_ingestion/ # URL processing and text splitting
│   ├── graph_builder/      # LangGraph logic and node definitions
│   ├── node/              # Individual graph operation nodes
│   ├── state/             # Graph state definitions
│   └── vectorstore/       # FAISS vector store management
├── main.py                # CLI Entry point
├── streamlit_app.py       # Web UI Entry point
└── requirements.txt       # Project dependencies
```

---

## 🔧 Customization

You can modify the default behavior in `src/config/config.py`:
- **Change default URLs**: Update the `DEFAULT_URLS` list.
- **Modify Chunking**: Adjust `CHUNK_SIZE` and `CHUNK_OVERLAP`.
- **Switch Models**: Update `LLM_MODEL` to any supported LangChain model.

---


