# 🤖 Telegram Voice AI Bot with Google Sheets Integration

This repository contains an advanced automation workflow built on **n8n**. The bot allows users to send voice messages via Telegram, automatically transcribes the audio, passes the text to an AI Agent (Cohere), and dynamically fetches responses from a Google Sheet database before replying to the user in plain text.

---

## 🚀 Features
* **Telegram Trigger:** Real-time monitoring for incoming messages from users.
* **Smart Routing:** Uses a conditional Switch node to accurately filter and route voice/audio notes.
* **AI Transcription:** Transcribes incoming voice files seamlessly into text.
* **AI Agent (Cohere):** Uses system prompts to interact naturally, analyze the query, and provide accurate support.
* **Google Sheets Tool:** Directly connects to Google Sheets as a database tool for the AI Agent to pull customer or product data dynamically.
* **Clean Output:** Configured to return only formatted plain text without special characters or line breaks for better readability.

---

## 🛠️ Tech Stack & Nodes Used
* **Automation Platform:** [n8n](https://n8n.io/)
* **Trigger/Output:** Telegram Bot API
* **LLM Model:** Cohere Chat Model
* **Database/Context:** Google Sheets API
* **Custom Integrations:** ElevenLabs / Speech-to-Text Community Nodes
