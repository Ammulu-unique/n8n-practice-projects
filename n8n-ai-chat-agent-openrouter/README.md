# 🤖 AI Chat Agent with n8n + OpenRouter

This project demonstrates how to build an AI Chat Agent using **n8n** with the **OpenRouter Chat Model (Gemma 4)**. The agent supports conversational memory and retrieves real-time stock market data using the Marketstack API.

## 🚀 Features

- AI Chat Agent
- OpenRouter (Gemma 4) Integration
- Conversational Memory
- Tool Calling
- Real-time Stock Market Data
- Built using n8n

## 🛠️ Tech Stack

- n8n
- OpenRouter
- Google Gemma 4
- Marketstack API

## 🔄 Workflow

![Workflow](AI-Stock-Assistant-workflow.png)

## 📥 Import Workflow

1. Download `workflow.json`.
2. Open **n8n**.
3. Click **Import from File**.
4. Select `workflow.json`.
5. Add your own OpenRouter and Marketstack credentials.
6. Execute the workflow.

## 💬 Features Demonstrated

### 🧠 Memory

The agent remembers information shared during the conversation.

Example:

```
User: My name is Ammulu.
AI: Nice to meet you, Ammulu!

User: What's my name?
AI: Your name is Ammulu.
```

### 📈 Tool Calling

The AI automatically calls the Marketstack API when asked for stock prices.

Example:

```
User: Tell me the latest Googl stock price.
```

The AI identifies the ticker (**GOOGL**) and fetches the latest market data.

## 📚 Learning Outcomes

- Building AI Agents in n8n
- Integrating OpenRouter models
- Using conversational memory
- Connecting external APIs as AI tools
- AI workflow automation
