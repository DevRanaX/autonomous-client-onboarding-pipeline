# 🚀 Autonomous Client Onboarding & Welcome Pipeline (n8n + LangChain)

An enterprise-grade **AI-powered Client Onboarding System** orchestrated entirely on **n8n**. By combining automated forms, structured data extraction, and dual **LangChain Agents running on Groq (GPT-OSS-120B)**, this workflow completely automates the welcome process for clients while instantly alerting internal teams with structured execution plans.

---

## 💡 Key Features

* **Instant Data Ingestion:** Captures client particulars (Name, Company, Required Services, Industry, Starting Date) using a secure **n8n Form Trigger**.
* **Structured Context Standardization:** Cleanses and structures input variables through an intermediate **Set Node (Edit Fields)** for downstream consumption.
* **Dual-Agent Execution (Groq LLM):** 
  * **Agent 1 (Client Facing):** Formulates a warm, highly customized corporate welcome email summarizing deliverables.
  * **Agent 2 (Internal Operations):** Generates structured diagnostic notes and immediate action items for the project management team.
* **Automated Multi-Channel Routing:** Dispatches polished automated responses to the client and high-priority onboarding summaries to the internal administrator's mailbox synchronously.

---

## 🛠️ System Architecture

```text
       [On Form Submission]
                │
         [Edit Fields (Set)]
         /               \
 [AI Agent 1]          [AI Agent 2]     <-- (Powered by Groq Chat Models)
      │                     │
[Client Gmail]         [Admin Gmail]    <-- (Auto-Dispatch Engine)
```
## 📦 How to Deploy

### 1. Prerequisites
* **A running n8n instance** (v1.0+ recommended).
* **A Groq API Key** with access to LLM inference models (e.g., `gpt-oss-120b` or equivalents)[cite: 2].
* **Gmail OAuth2 API credentials** configured in your n8n credentials vault[cite: 2].

### 2. Import Workflow
1. **Download** the `Client_Onboarding_System.json` file from this repository.
2. **Log into** your n8n workspace dashboard.
3. **Click on the top-right menu icon** and select **Import from File**.
4. **Upload** the JSON file.
5. **Connect** your saved **Groq** and **Gmail** credentials to the respective nodes[cite: 2].
6. **Toggle** the workflow to **Active**![cite: 2]

---

## 🧑‍💻 Built With

* **n8n** - Advanced Visual Workflow & Event-Driven Logic Automation[cite: 2].
* **LangChain Integration (n8n Ecosystem)** - Prompt-driven agent orchestration[cite: 2].
* **Groq Cloud API** - Ultra-fast LLM inference engine[cite: 2].
* **Gmail API** - OAuth2-authenticated mail dispatcher[cite: 2].
