# First-AGENTIC-AI
First agentic ai script done in notebook -tool- calculator

# 🧠 LangChain Agent with Custom Groq API Integration

This repository demonstrates how to build a **minimal agentic AI system** using [LangChain](https://www.langchain.com/) and a custom API call to the **Groq LLM API** (e.g., LLaMA 4, Mixtral, etc.).

Unlike the default LangChain `OpenAI`/`Groq` wrappers, this project shows how to use **your own API call logic** wrapped inside a custom LangChain-compatible class.

---

## 🚀 Features

- Uses **Groq API** to call powerful open-source models like `llama-4-scout-17b`
- Implements a **custom LangChain LLM wrapper**
- Adds a basic **Calculator tool**
- Enables **agentic decision making** using `initialize_agent()`
- Secure secret management (supports Kaggle, `.env`, or environment variables)

---

## 📁 File Structure

```bash
project/
├── agentic_groq.py        # Main code (agent + custom LLM)
├── .env                   # Optional: store GROQ_API_KEY here
├── requirements.txt
└── README.md              # This file
