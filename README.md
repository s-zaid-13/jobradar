# JobRadar

### AI-Powered Job Fit Scoring & WhatsApp Alert Pipeline

*Stop scrolling job boards. Let AI find the roles worth applying to — and text you when one's a real match.*

[![n8n](https://img.shields.io/badge/built%20with-n8n-EA4B71?style=flat-square&logo=n8n)](https://n8n.io)
[![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?style=flat-square&logo=google)](https://ai.google.dev)
[![Groq](https://img.shields.io/badge/fallback-Groq%20Llama%203.3-F55036?style=flat-square)](https://groq.com)
[![WhatsApp](https://img.shields.io/badge/alerts-WhatsApp-25D366?style=flat-square&logo=whatsapp)](https://business.whatsapp.com)

---

## 🎥 Demo

https://github.com/user-attachments/assets/cad56a42-6f17-4e91-ab24-eade1a4522c0

---

## 💡 Why This Exists

Every day, dozens of new AI/ML roles get posted across LinkedIn, Indeed, and Glassdoor — and every day, most of them get missed because manually checking job boards doesn't scale.

**JobRadar automates the entire discovery-to-decision loop:**

```text
    Fetch new listings
        ↓
     AI scores job fit
        ↓
     Logs qualified jobs to Google Sheets
        ↓
     Sends WhatsApp alerts for top matches
```

No more checking multiple job boards manually. No more re-reading the same listing twice. Just a daily WhatsApp notification when something is actually worth applying to.

---

## 🖼️ How It Looks

### n8n Workflow Canvas

<img src="assets/workflow-screenshot.png" alt="n8n workflow canvas" width="100%">

### Google Sheet Output

<img src="assets/sheet-screenshot.png" alt="Google Sheet with scored jobs" width="100%">

### WhatsApp Alert

<p align="center">
  <img src="assets/whatsapp-alert-screenshot.png" alt="WhatsApp alert example" width="40%">
</p>

<p align="center">
  <em>Real alert — 95/100 fit score, delivered directly to WhatsApp.</em>
</p>

---

## ⚙️ Architecture

```mermaid
graph TD
    A[Daily Schedule Trigger] --> B[Fetch Jobs - JSearch API]
    B --> C[Parse Job Listings]
    C --> D[Read Existing Jobs - Google Sheets]
    D --> E{Already Seen?}
    E -->|No| F[AI Agent - Score Job Fit]
    E -->|Yes| Z[Skip]
    F --> F1[Gemini - Primary]
    F --> F2[Groq Llama 3.3 - Fallback]
    F --> F3[Structured Output Parser]
    F --> G[Merge Score + Job Data]
    G --> H{Fit Score >= 70?}
    H -->|Yes| I[Append to Google Sheet]
    H -->|No| Z
    I --> J{Fit Score >= 85?}
    J -->|Yes| K[WhatsApp Alert]
    J -->|No| END[Logged - No Alert]
```

---

## 🧠 Engineering Highlights

| Design Choice | Why It Matters |
|---|---|
| **Primary + fallback LLM** | Gemini scores first; if it fails or rate-limits, Groq with Llama 3.3 70B takes over without breaking the workflow. |
| **Structured output enforcement** | A dedicated Output Parser validates the AI response and ensures consistent structured data. |
| **Stateful deduplication** | Each run checks Google Sheets first and skips jobs that have already been processed. |
| **Two-tier alerting** | Jobs scoring ≥70 are logged for review, while jobs scoring ≥85 trigger an immediate WhatsApp alert. |

---

## 🛠️ Tech Stack

| Layer | Tool |
|---|---|
| Orchestration | [n8n](https://n8n.io) — Self-hosted |
| Job Data | [JSearch API](https://rapidapi.com/letscrape-6bRBa3QguO5/api/jsearch) |
| Primary AI | Google Gemini 2.0 Flash |
| Fallback AI | Groq — Llama 3.3 70B |
| Storage | Google Sheets |
| Alerts | WhatsApp Business Cloud API |

---

## 🚀 Setup

### 1. Clone the Repository

```bash
git clone https://github.com/s-zaid-13/jobradar.git
cd job-radar
```

### 2. Import the Workflow

Import `workflow.json` into your n8n instance:

```text
n8n Canvas → Menu (⋮) → Import from File
```

### 3. Configure Credentials

Add the following credentials in n8n:

- RapidAPI — Header Auth using `x-rapidapi-key`
- Google Sheets — OAuth2
- Google Gemini — API Key
- Groq — API Key
- WhatsApp Business Cloud — Meta Developer App

### 4. Create the Google Sheet

Create a Google Sheet with the following columns:

```text
Date | Title | Company | City | Link | Fit Score | Reasoning | Cover Letter Opener
```

### 5. Configure the AI Agent

Update the **System Message** in the AI Agent node with:

- Your resume summary
- Your technical skills
- Your target roles
- Your preferred locations
- Any other job preferences

### 6. Configure Job Search

Update the `query` parameter in the JSearch node according to your target role and location.

### 7. Activate the Workflow

Activate the n8n workflow and let JobRadar handle the job discovery and filtering automatically.

---

## 📈 Sample Output

| Fit Score | Title | Company | Reasoning |
|:---:|---|---|---|
| **95** | AI/ML Engineer | Neural Surge AI | Candidate's experience with LangChain, RAG, agentic AI, and production deployment tools closely matches the technical requirements of the role. |

---

## 🔭 Roadmap

- [ ] Multi-query support — loop over multiple role/location combinations per run
- [ ] Weekly digest email alongside real-time WhatsApp alerts
- [ ] Embedding-based semantic matching instead of pure prompt scoring
- [ ] Auto-draft full cover letters for top-tier matches

---

## 👤 Author

**Samama Zaid** 
---

