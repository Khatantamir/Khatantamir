# Hi, I'm Khatantamir 

**AI Engineer at Stairway**

I build AI systems that run in production for real users: retrieval-augmented assistants, speech-to-notes pipelines, and the automation and data plumbing around them. I design them end to end, from architecture and auth to deployment, monitoring and failure handling, and I'm the sole engineer on everything below.

---

## 📈 Featured open-source projects

### [Demand forecasting → inventory decisions](https://github.com/Khatantamir/inventory-demand-forecasting)
Weekly demand forecasts for 500 real retail SKUs, judged by the stock each method needs to hit a service level, not just by forecast error.
- Walk-forward backtest (26 weekly origins, leakage tests) of a global LightGBM model against naive, seasonal naive, moving average and Croston-SBA
- Lost-sales (R, S) inventory simulation: at a 95% fill rate, LightGBM needs **20% less stock** than a 13-week moving average and **26% less** than last week's sales
- Finding: the lowest-error model was not the cheapest to run the warehouse on. Bias matters more than WAPE
- `Python` `LightGBM` `pandas` `Time series` `Inventory optimization` `pytest` `GitHub Actions`

### [Mongolian speech → meeting notes, measured](https://github.com/Khatantamir/mongolian-speech-notes)
An open version of my production meeting-notes pipeline, where every stage is benchmarked instead of assumed.
- Benchmarked **11 Whisper models** on Google FLEURS Mongolian with bootstrap CIs. Stock OpenAI `large-v3` gets **87.5% WER**, while a 244M-parameter Mongolian fine-tune gets **32% WER and runs 5× faster** on CPU
- **Caught likely test-set contamination** in the two best-scoring community models with a train/test gap check
- Schema-validated LLM extraction of action items, evidence-grounding check against hallucinated tasks, and map-reduce for long meetings. Benchmarked fully offline with local LLMs (Gemma, Qwen via Ollama)
- Finding: missing speaker labels hurt action-item F1 more than 28% transcription error, so diarisation is the next thing to build
- `Whisper` `faster-whisper` `LLM evaluation` `Pydantic` `Ollama` `pytest` `GitHub Actions`

## 🔧 What I've shipped

### Enterprise RAG assistant in Microsoft Teams
Employees ask questions in Teams and get answers grounded in company documents.
- Hourly ingestion of SharePoint PDFs and **every sheet of every Excel file** via Microsoft Graph → chunking → embeddings → vector store → LLM agent with retrieval tool and conversation memory
- Bot Framework integration with **certificate-signed JWT auth** (no client secrets), single-tenant, published org-wide
- Self-hosted n8n on Oracle Cloud (Docker + Caddy/HTTPS) at zero infrastructure cost
- `RAG` `Embeddings` `Gemini` `n8n` `Microsoft Graph` `Azure AD` `Docker`

### Mongolian meeting-notes pipeline (~30 meetings/month, zero manual work)
Teams meetings become structured Mongolian notes and action items, emailed to attendees automatically.
- Scheduler sets `recordAutomatically` on all upcoming Teams meetings through Graph; a collector gathers recordings from every organizer
- Speech-to-text for Mongolian → LLM summarization with a domain glossary → SharePoint + email to internal attendees only
- Built for failure: per-recording state table, capped retries, idempotent processing, heartbeat file watched by a separate watchdog
- Lesson learned the hard way: one bad recording retried every 30 min drained an API budget → fixed by marking work *in progress* before processing
- `Speech-to-text` `LLM` `n8n` `Power Automate` `Microsoft Graph`

### Order → packing list → inventory system
Replaced an email-and-Excel sales process with one automated flow.
- Power Apps ordering app → approval flow → TypeScript Office Scripts write order lines to SharePoint → packing list generated as Excel + PDF and emailed → stock updated across **12 locations**
- Partial deliveries, auto-assigned item codes for new products, 509-item warehouse import
- `Power Platform` `TypeScript` `SharePoint` `Exchange Online PowerShell`

### University research-performance platform (prior role)
Full-stack platform tracking research output of **97 faculty members**, used by ~190 accounts.
- Excel → SQLite ETL, Turso cloud DB, role-based access, PDF annual reports, Excel export, OpenAlex citation lookup
- Fixed an N+1 query pattern (**151 → 4 queries** per page) and batched a 250k-row restore (**435 MB → 75 MB** memory)
- Regression analysis of research output across universities, used in management policy reports
- `Python` `Flask` `SQL` `Turso` `Chart.js` `Render`

### Real-time energy & IoT platform
Flask + Claude API platform with AI chat, document analysis and live building telemetry.
- ETL polling a vendor energy API every 60 s, Tuya IoT integration for 31 devices, token-expiry alerts
- `Flask` `Claude API` `ETL` `IoT`

> Most of this code belongs to my employers and is private. Happy to walk through architecture and design decisions in an interview.

---

## 🧠 Stack
- **AI / ML:** RAG, embeddings, LLM agents and evaluation, speech recognition (Whisper), LightGBM, scikit-learn, pandas, NumPy
- **Backend & data:** Python, Flask, FastAPI, SQL (SQLite / Turso / PostgreSQL), ETL
- **Automation & integration:** n8n, Power Automate, Power Apps, Microsoft Graph, Azure AD (certificate auth), REST APIs
- **Infra:** Docker, Linux, Oracle Cloud, Render, GitHub
- **Languages:** Python, TypeScript / JavaScript, SQL, PowerShell

## 🎯 Looking for
AI / ML Engineer roles where models have to work in production, not just in a notebook.
