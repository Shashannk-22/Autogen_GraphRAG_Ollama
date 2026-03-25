# Local Multi-Agent RAG Superbot

Welcome to the **Local Multi-Agent RAG Superbot**! This project showcases a powerful, fully-local AI assistant built using cutting-edge open-source tools. 

## What does it do?
This application combines the deep knowledge retrieval of **GraphRAG** with the reasoning power of **AutoGen agents**. The best part? It runs completely offline using local language models via **Ollama**.

Key features include:
- **Agentic-RAG**: The AI assistant actively searches through knowledge graphs to find precise answers.
- **100% Free & Offline**: Uses locally hosted models (like Llama 3) for both embeddings and responses—no API keys required!
- **Interactive UI**: A sleek, user-friendly chat interface powered by **Chainlit**.

## Getting Started

### Prerequisites
1. Download and install [Ollama](https://ollama.com/).
2. Pull the required models:
   ```bash
   ollama pull mistral
   ollama pull nomic-embed-text
   ollama pull llama3
   ollama serve
   ```

### Setup & Run
1. **Clone the repository:**
   ```bash
   git clone https://github.com/Shashannk-22/Autogen_GraphRAG_Ollama.git
   cd Autogen_GraphRAG_Ollama
   ```
2. **Install dependencies:**
   *(We recommend using a conda or Python virtual environment)*
   ```bash
   pip install -r requirements.txt
   ```
3. **Initialize Knowledge Graph:**
   ```bash
   mkdir -p ./input
   python -m graphrag.index --init --root .
   ```
   *Note: On Windows, use `mkdir input` and copy the settings.yaml directly.*
4. **Create Embeddings:**
   ```bash
   python -m graphrag.index --root .
   ```
5. **Start the App:**
   Open a new terminal to start the LiteLLM proxy:
   ```bash
   litellm --model ollama_chat/llama3
   ```
   Then start the Chainlit UI:
   ```bash
   chainlit run appUI.py
   ```
