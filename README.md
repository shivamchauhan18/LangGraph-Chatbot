# 🧠 Personal Chatbot with LangGraph + Ollama + Streamlit

This project is a **personal AI chatbot** built using:

- [LangGraph](https://python.langchain.com/docs/langgraph) for managing stateful chat flows  
- [LangChain](https://www.langchain.com/) for message handling  
- [Ollama](https://ollama.ai) as the local LLM backend (running `gemma3:4b`)  
- [Streamlit](https://streamlit.io) for an interactive chat UI with multi-threaded conversations  

---

## 🚀 Features
- **Local LLM (Ollama)** → No API calls or internet required once models are installed.  
- **LangGraph state management** → Preserves conversation flow across threads.  
- **Multiple conversations** → Create, switch, and reload chat threads.  
- **Persistent UI** → Sidebar lists previous chats, and each has its own history.  
- **Streaming responses** → Assistant replies stream live in the UI.  

---

## 📂 Project Structure
```
.
├── backend.py     # LangGraph + Ollama backend logic
├── frontend.py    # Streamlit-based chat UI
├── .env           # Environment variables (optional)
└── README.md      # Documentation
```

---

## ⚙️ Installation

1. **Clone repo & navigate**
   ```bash
   git clone https://github.com/yourusername/personal-chatbot.git
   cd personal-chatbot
   ```

2. **Set up environment**  
   Create and activate a virtual environment:
   ```bash
   conda create -n chatbot python=3.11 -y
   conda activate chatbot
   ```

3. **Install dependencies**
   ```bash
   pip install streamlit langchain langgraph python-dotenv
   ```

4. **Install and run Ollama**
   - Download Ollama → [https://ollama.ai](https://ollama.ai)  
   - Pull required model:
     ```bash
     ollama pull gemma3:4b
     ```

---

## ▶️ Running the App

1. **Start Ollama** (if not running already):
   ```bash
   ollama serve
   ```

2. **Run the Streamlit frontend**:
   ```bash
   streamlit run frontend.py
   ```

3. Open browser → [http://localhost:8501](http://localhost:8501)  

---

## 💡 Usage
- Use the **chat input box** to talk with your AI.  
- Click **"New Chat"** in the sidebar to start a fresh conversation thread.  
- Select from **"My Conversations"** in the sidebar to revisit earlier chats.  

---

## 🛠️ Configuration
- Model can be swapped in `backend.py`:
  ```python
  llm = ChatOllama(model="gemma3:4b", stream=True)
  ```
  Replace with another Ollama model (e.g., `mistral`, `llama3`, etc.).

- `.env` file can hold API keys or other configs if needed.

---

## 📌 Example
![screenshot](docs/demo.png)

---

## 🔮 Roadmap
- [ ] Add persistent storage (SQLite/Postgres) instead of in-memory state.  
- [ ] Support for multiple Ollama models via dropdown in UI.  
- [ ] Export chat history to Markdown/JSON.  

---

## 🤝 Contributing
PRs and suggestions are welcome! Please open an issue for discussions.  

---

## 📜 License
MIT License © 2025 Your Name  
