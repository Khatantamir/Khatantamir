# Hi, I'm Khatantamir 👋

**AI Engineer** at Stairway LLC (Ulaanbaatar, Mongolia) · **M.S. Computer Science (Machine Learning)** student at Georgia Tech

I build AI systems that run in production for real users: retrieval-augmented assistants, speech-to-notes pipelines, and the automation and data plumbing around them. I design them end to end, from architecture and auth to deployment, monitoring and failure handling, and I'm the sole engineer on everything below.

---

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
- **AI / ML:** RAG, embeddings, LLM agents, prompt design, scikit-learn, pandas, NumPy
- **Backend & data:** Python, Flask, FastAPI, SQL (SQLite / Turso / PostgreSQL), ETL
- **Automation & integration:** n8n, Power Automate, Power Apps, Microsoft Graph, Azure AD (certificate auth), REST APIs
- **Infra:** Docker, Linux, Oracle Cloud, Render, GitHub
- **Languages:** Python, TypeScript / JavaScript, SQL, PowerShell

## 🎓 Education
- **Georgia Institute of Technology** — M.S. Computer Science (OMSCS), Machine Learning specialization *(in progress)*
- **University of Massachusetts Global** — B.S. Information Technology (2026). Capstone: scalable cloud infrastructure design (load balancing, PostgreSQL + data warehouse, RBAC, MFA)

## 🎯 Looking for
AI / ML Engineer roles where models have to work in production, not just in a notebook.
