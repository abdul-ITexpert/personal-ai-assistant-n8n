# 🤖 Personal AI Assistant (n8n)

A powerful **AI-powered Personal Assistant** built using **n8n** that integrates multiple tools like Gmail, Google Calendar, Google Sheets, Google Docs, and task management.

---

## 🚀 Features

* 📧 Gmail Integration

  * Read emails
  * Send emails
  * Fetch multiple messages

* 📅 Google Calendar

  * Create events
  * View upcoming events

* 📝 Google Docs

  * Create documents
  * Update documents
  * Retrieve documents

* 📊 Google Sheets (Expense Tracking)

  * Append data
  * Read data

* ✅ Task Management

  * Create tasks
  * Get tasks
  * Delete tasks

* 🌐 Web Search (SerpAPI)

* 🧠 AI Agent with Memory

  * Chat-based interaction
  * Context awareness

---

## 🖼️ Workflow Preview

![Workflow Screenshot](./screenshots/workflow.png)

---

## ⚙️ Tech Stack

* n8n (Workflow Automation)
* OpenAI / LLM Agent
* Google APIs
* SerpAPI

---

## 📦 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/abdul-ITexpert/personal-ai-assistant-n8n.git 
cd personal-ai-assistant-n8n
```

---

### 2. Setup n8n

You can run n8n using Docker:

```bash
docker run -it --rm \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

---

### 3. Import Workflow

1. Open n8n UI
2. Go to **Workflows → Import**
3. Upload:

```
workflow/personal_assistant.json
```

---

### 4. Configure Credentials

You must connect:

* Google Account (Gmail, Calendar, Docs, Sheets)
* OpenAI API Key
* SerpAPI Key

---

## 🔐 Environment Variables

Create a `.env` file:

```
OPENAI_API_KEY=your_key_here
SERPAPI_API_KEY=your_key_here
```

---

## ▶️ Usage

1. Trigger via Webhook
2. Send a request (chat/message)
3. AI Agent processes request
4. Executes tools dynamically

---

## 🧠 Architecture

* Webhook → AI Agent
* AI Agent → Tools (Gmail, Calendar, Sheets, Docs, Tasks)
* Memory Module for context
* External APIs for search

---

## 📌 Use Cases

* Personal productivity assistant
* Email automation
* Smart scheduling
* Expense tracking
* AI-powered task manager

---

## 🤝 Contributing

Pull requests are welcome. For major changes, open an issue first.

---

## 📜 License

MIT License
