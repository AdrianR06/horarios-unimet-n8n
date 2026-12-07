# Horarios Unimet — AI-Powered PDF-to-Schedule Automation (n8n + Gemini + Telegram)

An end-to-end **self-hosted n8n automation pipeline** running on **Docker** that transforms cluttered university course-registration PDFs (Sirius / UNIMET format) into clean, dark-mode, branded **A4 landscape visual schedules** delivered automatically via **Telegram Bot** or **Web Form**.

> Built by **Adrián Rondón** — Final-year Systems Engineering student at Universidad Metropolitana (UNIMET) | Python, JavaScript, Docker & AI Workflow Automation.

---

## Architecture Overview

```mermaid
flowchart LR
    TG["Telegram Trigger<br/>(PDF Upload)"] --> EXT_TG["Extract PDF<br/>(Telegram)"] --> TAG_TG["Tag Channel &<br/>Chat ID"]
    WF["Web Form Trigger<br/>(PDF Upload)"] --> EXT_WF["Extract PDF<br/>(Web Form)"] --> TAG_WF["Tag Channel<br/>(web_form)"]

    TAG_TG --> JS["Normalize Lines<br/>(JavaScript Code Node)"]
    TAG_WF --> JS

    JS --> LLM1["Stage 1: Parse Schedule JSON<br/>(Gemini + Draft 2020-12 JSON Schema)"]
    LLM1 --> TPL["Inject Responsive A4<br/>HTML/CSS Template"]
    TPL --> LLM2["Stage 2: Generate Branded HTML<br/>(Gemini + Structured Output Parser)"]

    LLM2 --> PDFCO["Render HTML to A4 PDF<br/>(PDF.co Community Node)"]
    PDFCO --> DL["Download Binary PDF<br/>(HTTP Request)"]
    DL --> ROUTE{"Source Channel<br/>== Telegram?"}

    ROUTE -- Yes --> SEND_TG["Send PDF via Telegram"]
    ROUTE -- No --> SAVE["Save PDF to Disk"]
```

---

## Key Engineering Highlights

- **Multi-Channel Ingestion with Source Routing:** Supports both a **Telegram Bot** (`Telegram Trigger`) and a standalone **Web Form** (`Form Trigger`), normalizing inputs into a shared pipeline and routing final delivery back to the exact originating channel without runtime crashes.
- **Deterministic 2-Stage LLM Chaining:** Instead of asking an LLM to parse messy PDF text *and* generate complex HTML in a single fragile prompt, the pipeline separates concerns:
  1. **Extraction Stage:** Normalizes raw PDF text in JavaScript and enforces a strict **JSON Schema (Draft 2020-12)** ([schemas/schedule-schema.json](schemas/schedule-schema.json)) with regex time validation (`^\d{2}:\d{2}$`), grouping multi-day sessions per course and cleanly handling virtual/sports classes with `null` rooms or instructors.
  2. **Rendering Stage:** Injects a reusable dark-mode A4 landscape template ([templates/schedule-template.html](templates/schedule-template.html)) and binds the structured schedule JSON.
- **Dynamic Auto-Fit Typography (`fitText`):** The A4 HTML template includes a custom JavaScript overflow-detection algorithm that dynamically scales course titles down to fit fixed grid cells without breaking the single-page A4 print layout, plus an optional dynamic `Virtuales` column.
- **Production Error Handling:** Includes a companion [error-handler-workflow.json](workflows/error-handler-workflow.json) using n8n's `Error Trigger` to send instant Telegram alerts on failed executions so workflows never fail silently.
- **Privacy & Security First:** Zero credentials, API keys, chat IDs, or real student/faculty PII are stored in this repository. All prompt examples use synthetic placeholder data.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Orchestration | Self-hosted **n8n** (Docker Compose) |
| LLM & Structured Outputs | **Google Gemini API** (`gemini-flash-lite-latest`) + JSON Schema Draft 2020-12 *(also tested with local Ollama)* |
| Custom Logic & Layout | **JavaScript** (n8n Code Node + client-side `fitText()` auto-scaler), **HTML5 / CSS3** |
| Channels & APIs | **Telegram Bot API**, n8n **Web Form Trigger**, **PDF.co** community node (`n8n-nodes-pdfco`), REST `HTTP Request` |
| State / Persistence | **Docker**, **PostgreSQL** (optional chat memory / state store) |

---

## Repository Structure

```text
horarios-unimet-n8n/
├── workflows/
│   ├── horarios-unimet-workflow.json   # Main multi-channel AI automation workflow (importable in n8n)
│   └── error-handler-workflow.json     # Companion Error Trigger -> Telegram admin alert workflow
├── templates/
│   └── schedule-template.html          # Standalone dark-mode A4 HTML/CSS template + JS fitText()
├── schemas/
│   └── schedule-schema.json            # Strict JSON Schema (Draft 2020-12) for parsed schedules
├── docker-compose.yml                  # Reproducible self-hosted n8n + PostgreSQL stack
├── .env.example                        # Environment variable template (no real secrets)
└── .gitignore                          # Blocks secrets, SQLite runtime DB, logs, and private PDFs
```

---

## Quickstart (Self-Hosted with Docker)

1. **Clone the repository and configure environment variables:**
   ```bash
   git clone https://github.com/AdrianR06/horarios-unimet-n8n.git
   cd horarios-unimet-n8n
   cp .env.example .env
   ```
   Edit `.env` to set `N8N_ENCRYPTION_KEY`, `POSTGRES_PASSWORD`, and (for live Telegram webhooks) your HTTPS `WEBHOOK_URL`.

2. **Start n8n + PostgreSQL:**
   ```bash
   docker compose up -d
   ```
   Open `http://localhost:5678`.

3. **Install the PDF.co community node:**
   In n8n go to **Settings → Community Nodes → Install** and install:
   ```text
   n8n-nodes-pdfco
   ```
   *(Alternative: you can replace the PDF.co node with a self-hosted Chromium/Gotenberg container for zero per-conversion API costs.)*

4. **Import workflows & attach credentials:**
   - Import `workflows/horarios-unimet-workflow.json` and `workflows/error-handler-workflow.json`.
   - Attach your own credentials for **Google Gemini API**, **Telegram Bot API**, and **PDF.co API**.
   - In the main workflow's **Settings → Error Workflow**, select `Horarios Unimet — Error Notification Handler`.

5. **Preview the HTML template standalone:**
   Open [templates/schedule-template.html](templates/schedule-template.html) directly in any browser to inspect the A4 dark-mode grid and live `fitText()` typography scaling.

---

## Demo Preview

> *Tip: Open `templates/schedule-template.html` in your browser and take a screenshot (plus a screenshot of your imported n8n workflow canvas) and save them under `docs/` to showcase the visual output right here.*

---

## Author

- **Adrián Rondón** — Systems Engineering (UNIMET)
- LinkedIn: [linkedin.com/in/adrián-rondón](https://www.linkedin.com/in/adri%C3%A1n-rond%C3%B3n)
- GitHub: [github.com/AdrianR06](https://github.com/AdrianR06)
- Portfolio (Design): [behance.net/adrinrondn](https://www.behance.net/adrinrondn)
