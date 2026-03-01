# 🏥 Health Query Chatbot

A safe, friendly health information chatbot powered by OpenRouter API with prompt engineering and safety filtering.

---

## 📁 Project Structure

```
health_chatbot/
├── main.py                  # Entry point — run this to start the chatbot
├── demo.py                  # Demo safety filters without live API
├── requirements.txt
├── .env.example             # Copy to .env and add your API key
├── .gitignore
│
├── config/
│   ├── __init__.py
│   └── settings.py          # API keys, model name, generation params
│
├── src/
│   ├── __init__.py
│   ├── prompts.py           # System prompt + safety disclaimers (prompt engineering)
│   ├── safety.py            # Input/output safety filter
│   ├── api_client.py        # OpenRouter API wrapper
│   ├── chatbot.py           # Core chatbot logic (orchestrator)
│   └── logger.py            # Session logging to /logs
│
├── tests/
│   ├── __init__.py
│   └── test_safety.py       # Unit tests for safety filter
│
└── logs/                    # Auto-created; one log file per session
```

---

## 🚀 Quick Start

### 1. Clone / download the project

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Set up your API key

```bash
cp .env.example .env
```

Edit `.env` and add your **OpenRouter API key**:
```
OPENROUTER_API_KEY=sk-or-xxxxxxxxxxxxxxxx
```

Get a free key at: **https://openrouter.ai/keys**

### 4. Run the chatbot

```bash
python main.py
```

### 5. (Optional) Run the demo without an API key

```bash
python demo.py
```

### 6. (Optional) Run tests

```bash
python -m pytest tests/ -v
# or without pytest:
python tests/test_safety.py
```

---

## 🤖 Free Models Available on OpenRouter

| Model | String |
|-------|--------|
| Mistral 7B (default) | `mistralai/mistral-7b-instruct:free` |
| LLaMA 3 8B | `meta-llama/llama-3-8b-instruct:free` |
| Gemma 7B | `google/gemma-7b-it:free` |

Change the model in `.env`:
```
MODEL=meta-llama/llama-3-8b-instruct:free
```

---

## 🛡️ Safety Features

| Feature | Description |
|---------|-------------|
| Emergency detection | Detects crisis keywords → redirects to emergency services |
| Out-of-scope blocking | Refuses diagnosis/prescription requests |
| Sensitive topic flagging | Adds extra disclaimers for mental health, cancer, etc. |
| Medical disclaimer | Auto-appended when medications or treatments are mentioned |
| Prompt engineering | System prompt enforces safe, friendly, non-diagnostic responses |
| Conversation logging | All chats saved to `/logs` for review |

---

## 💬 Example Queries

- "What causes a sore throat?"
- "Is paracetamol safe for children?"
- "How does the immune system work?"
- "What are common symptoms of the flu?"
- "How much sleep do adults need?"

---

## ⚠️ Disclaimer

This chatbot is for **general educational purposes only**. It is **not a substitute for professional medical advice**. Always consult a qualified healthcare provider for personal medical concerns.
