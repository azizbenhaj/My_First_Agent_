# 🤖 Pydantic AI Chat Agent

A simple async AI assistant built with **Pydantic AI**, **OpenRouter models**, and tool support.

---

## ✨ Features
- Chat loop with conversation memory  
- OpenRouter model support (Claude, GPT, etc.)  
- Tool calling (example: math function)  
- Observability setup  
- Async execution with `asyncio`  

---

## 🚀 Setup

### Install dependencies
```bash
pip install pydantic-ai python-dotenv openai
```

### Create .env file
```bash
MODEL=anthropic/claude-haiku-4.5
OPENROUTER_API_KEY=your_key_here
```

### ▶️ Run the App
```bash
python app.py
```

### 💬 Example Usage

You: Hello
Assistant: Hi! How can I help you?

You: What is 2 + 3?
Assistant: 5


### 📌 Notes
- Uses OpenRouter as LLM provider
- Supports tool calling via decorators
- Maintains conversation history
- Async loop powered by asyncio