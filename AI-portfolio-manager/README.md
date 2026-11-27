# 📈 AI Portfolio Manager

An AI-powered portfolio management assistant built using **n8n**, **OpenRouter**, **Google Sheets**, and **Marketstack API**.

This workflow demonstrates how Large Language Models (LLMs) can orchestrate multiple tools to automate real-world financial tasks. The assistant reads stock holdings from Google Sheets, retrieves the latest market prices from Marketstack, updates the portfolio automatically, and returns the updated portfolio in a clean markdown table.

---

## 🚀 Features

- 🤖 AI Agent powered by OpenRouter
- 📊 Fetch latest End-of-Day stock prices
- 📄 Read portfolio from Google Sheets
- ✏️ Automatically update stock prices
- 📋 Display updated portfolio
- ⚡ End-to-end workflow automation
- 🧠 LLM Tool Calling
- 💬 Natural language interaction

---

## 🛠 Tech Stack

| Technology | Purpose |
|------------|---------|
| n8n | Workflow Automation |
| OpenRouter | LLM Provider |
| Qwen3-30B-A3B-Instruct | Language Model |
| Google Sheets API | Portfolio Storage |
| Marketstack API | Stock Market Data |

---

## 🏗 Workflow Architecture

```
             User
               │
               ▼
        AI Portfolio Agent
               │
      ┌────────┴────────┐
      │                 │
      ▼                 ▼
 Google Sheets     Marketstack API
(Read Portfolio)  (Latest Prices)
      │                 │
      └────────┬────────┘
               ▼
 Update Portfolio Sheet
               │
               ▼
   Return Updated Portfolio
```

---

## ⚙️ Workflow Steps

1. User asks to update portfolio prices.
2. AI Agent reads portfolio from Google Sheets.
3. Extracts all ticker symbols.
4. Fetches latest End-of-Day prices using Marketstack.
5. Updates matching rows in Google Sheets.
6. Returns the updated portfolio.

---

## 💬 Example Conversation

### User

```
Update my portfolio with the latest stock prices.
```

### Assistant

```
✔ Reading portfolio...

✔ Fetching latest market prices...

✔ Updating Google Sheets...

✔ Portfolio updated successfully.
```

| Ticker | Quantity | Price |
|---------|---------:|-------:|
| GOOGL | 3 | 354.30 |
| AAPL | 2 | 185.50 |
| TSLA | 3 | 328.58 |

---

## 📷 Workflow Screenshot

<img src="Portfolio-Assistant-workflow.png" width="900"/>

---


## 🧠 AI Workflow

The AI Agent coordinates three tools:

- **Google Sheets Tool**
  - Read portfolio data
  - Retrieve ticker symbols

- **Marketstack Tool**
  - Fetch latest End-of-Day stock prices

- **Google Sheets Update Tool**
  - Update matching rows with new prices

The LLM decides which tool to call based on the user's request, enabling dynamic tool orchestration without hardcoded logic.

---



## 🎯 Learning Outcomes

This project demonstrates:

- AI Agent Development
- Prompt Engineering
- LLM Tool Calling
- Workflow Automation
- Google Sheets Integration
- REST API Integration
- Financial Data Automation
