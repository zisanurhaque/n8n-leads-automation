# 📈 Zisan's AI Lead Generation Tool (n8n)

This workflow automates **Lead Capture → AI Lead Generation → Data Formatting → Airtable CRM** using [n8n](https://n8n.io).  
It's designed to take user input (industry, region, type of leads, etc.), generate structured leads using **Google Gemini AI**, format them properly, and store them in **Airtable** for sales and outreach teams.

---

## 🚀 Features

- 📝 **Interactive lead request form** (Industry, Region, Lead Type, Quantity, Filters)
- 🤖 **AI-powered lead generation** using Google Gemini + LangChain Agent
- 🧹 **Automated data formatting** (JSON parsing and cleanup)
- 📊 **Store structured leads in Airtable** with fields like Name, Address, Phone, Website, Email, Rating, and Opening Hours
- ⚡ **Scalable workflow** with session handling and memory for multi-step queries

---

## 🔄 Workflow Overview

1. **Form Trigger (User Input Form)**  
   Captures lead request details (industry, location, type of lead, quantity, filters).

2. **Generate Session ID**  
   Creates a unique session ID for tracking each request.

3. **Google Gemini Chat Model (LLM)**  
   Provides AI capabilities for interpreting and processing lead requests.

4. **Simple Memory**  
   Maintains conversational context across the workflow.

5. **Lead Generation AI (LangChain Agent)**  
   Generates leads based on user input, formatted as a strict JSON array.

6. **Format Leads Data**  
   Cleans and parses AI output into structured JSON objects.

7. **Save Leads to Airtable**  
   Stores final leads in Airtable, ready for sales and CRM use.

---

## 📂 Files Included

- `n8n-lead-generation.json` → The sanitized n8n workflow export (safe for public sharing).
  - All sensitive IDs/tokens are replaced with placeholders.
  - Replace placeholders with your own credentials before running.

---

## 🔐 Security Notes

This example uses **placeholders** instead of real credentials:

- `<REDACTED_GOOGLE_PALM_CREDENTIAL_ID>` → Replace with your Google Gemini credential ID.
- `<REDACTED_WEBHOOK_ID_OR_CONFIGURE_IN_N8N>` → Replace with your Webhook ID.
- `<REDACTED_AIRTABLE_BASE_ID>` → Your Airtable Base ID.
- `<REDACTED_AIRTABLE_TABLE_ID>` → Your Airtable Table ID.
- `<REDACTED_AIRTABLE_CREDENTIAL_ID>` → Your Airtable API Key ID.

⚠️ Always:

- Keep API keys and credentials **private**.
- Restrict Airtable permissions to your team only.
- Use **n8n’s Credentials Manager** for safe storage.

---

## ⚙️ Setup Instructions

1. Import the `n8n-lead-generation.json` file into your **n8n instance**.
2. Replace placeholders with your actual values:
   - Google Gemini API Key
   - Airtable Base ID & Table ID
   - Airtable API Key
   - Webhook ID for the input form
3. Publish the form and share the webhook URL.
4. Test with different industries, locations, and lead types.
5. Review leads stored in Airtable.

---

## 🧪 Example Use Case

- A user submits a **Lead Request Form** for:

  - Industry: SaaS
  - Location: Germany
  - Lead Type: Startups
  - Quantity: 10

- Workflow runs:
  - AI generates **10 structured startup leads** in JSON format.
  - Leads are formatted and stored in **Airtable**.
  - Sales team can now use Airtable for outreach.

---

## 📖 Documentation & Resources

Helpful resources for extending this workflow:

### 📘 Setup Guide

- Configure Google Gemini API credentials in n8n.
- Set up Airtable base & table with columns matching:
  - Name, Address, Phone, Website, Email, Rating, Opening Hours.
- Deploy n8n webhook for user form input.

### 🔑 Integration Notes

- Google Gemini (via LangChain) requires **Palm API credentials**.
- Airtable requires an **API token** (stored in n8n).
- JSON parsing logic ensures AI responses are properly structured.

### 🌐 Resource Links

- [n8n Documentation](https://docs.n8n.io/)
- [Google AI Studio (Gemini)](https://aistudio.google.com/)
- [LangChain Documentation](https://js.langchain.com/docs/)
- [Airtable API Reference](https://airtable.com/developers/web/api/introduction)

---

## 📸 Case Study and Demo

[Detailed Case Study](https://zisanurhaque.vercel.app/case_studies/n8n-lead-generation-ai)

---

## 📜 License

This project is for **educational and portfolio purposes**.  
You are free to use, modify, and adapt it for your own projects.

---
