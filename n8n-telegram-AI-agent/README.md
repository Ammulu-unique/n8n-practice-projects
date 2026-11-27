# 🤖 Telegram AI Agent using n8n

An AI-powered Telegram chatbot built with **n8n**, **OpenRouter**, and **Telegram Bot API**. The bot supports conversational memory and tool calling using the Date & Time node.

---

## 🚀 Features

- 💬 Telegram chatbot
- 🤖 AI Agent using n8n
- 🧠 Conversation memory
- 📅 Date & Time tool integration
- 🌐 OpenRouter LLM support
- 🔄 Session-based memory using Telegram Chat ID
- ⚡ Automated responses

---

## 🛠 Tech Stack

- n8n
- Telegram Bot API
- OpenRouter
- Google Gemma 4 26B
- AI Agent
- Simple Memory
- Date & Time Tool

---

## 📂 Workflow

```
Telegram Trigger
        │
        ▼
     AI Agent
   ├── OpenRouter Chat Model
   ├── Simple Memory
   └── Date & Time Tool
        │
        ▼
Telegram Response
```

---

## 📱 Demo

### User

```
My name is Ammulu
```

### Bot

```
Hi Ammulu! Nice to meet you.
```

---

### User

```
What's my name and today's date?
```

### Bot

```
Your name is Ammulu and today's date is Tuesday, August 12, 2026.
```

---
## 🧠 Memory

The chatbot stores conversation history separately for each Telegram user by using the Telegram Chat ID as the session key.

```
Session Key

={{ $('Telegram Trigger').item.json.message.chat.id }}
```

---
## 🎯 Learning Outcomes

This project demonstrates:

- AI Agents
- Tool Calling
- Memory Management
- Telegram Automation
- OpenRouter Integration
- n8n Workflow Design
- Prompt Engineering

---
