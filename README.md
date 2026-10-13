# 🧾 SmartExpenseTracker (Ledger)

> An automated, serverless, AI-powered personal expense tracking engine hosted on **Render (Free Tier)**. Seamlessly captures transactions via iOS Bank SMS Automations, Apple Shortcuts, home-screen Widgy widgets, and a custom PWA UI—powered by **Google Gemini Flash** AI parsing, **Supabase PostgreSQL**, **Looker Studio**, and **Google Sheets**.

---

## 🏗️ End-to-End System Architecture

The diagram below showcases how transactions flow automatically from payment notifications to real-time analytics, automated conflict review queues, and external BI tools:

```mermaid
flowchart TD
    subgraph Ingestion ["📲 Transaction Ingestion & User Touchpoints"]
        A1["📱 Bank SMS Notification"] -->|iOS Automation| B1["⚡ Apple Shortcut"]
        A2["📲 Widgy Mobile Widget"] -->|REST API Request| B2["🌐 Mobile PWA WebApp"]
        A3["💬 Voice / Text Input"] -->|Manual Form| B2
        B1 -->|POST /parse-expense| C1
        B2 -->|POST /add-expense| C1
    end

    subgraph Compute ["☁️ Core Backend (Render Web Service)"]
        C1["🚀 FastAPI Engine (Python 3.11 / Uvicorn)"]
        C1 -->|Sync Timezone| C2["⏰ Asia/Kolkata (IST)"]
        
        C1 -->|Raw Text / SMS| D1["🤖 Google Gemini Flash AI"]
        D1 -->|Return Structured JSON| C1
        
        C1 -->|Confidence & Rules Check| C3{"⚠️ Needs Review?"}
    end

    subgraph Storage ["🗄️ Persistence & Database Layer (Supabase Postgres)"]
        C3 -->|Approved| E1[("📊 expenses table")]
        C3 -->|Flagged| E1
        
        E2[("🏷️ categories table")] <--> E1
        E3[("📅 standing_instructions")] -->|Monthly Auto Generator| E1
    end

    subgraph Notification ["🔔 Alerting & Workflow"]
        C3 -->|"Flagged (Low confidence, Others, obscure UPI)"| F1["📋 Google Tasks / Resend"]
        F1 -->|Automated Task / Alert| F2["✅ Google Tasks / Inbox"]
        F2 -->|Click Review Link| G1["⚠️ Conflicts Queue (conflicts.html)"]
        G1 -->|Approve / Edit / Deny| C1
    end

    subgraph Analytics ["📈 Analytics, Reporting & AI Insights"]
        E1 -->|PostgreSQL Connector| H1["📊 Looker Studio (Data Studio)"]
        E1 -->|SQL Reporting Views| H2["📑 Google Sheets Export & Sync"]
        E1 -->|MCP Connection| H4["💬 ChatGPT (AI Queries & Insights)"]
        
        H2 -->|Automated Data Sync| H3["📈 Financial Dashboards & Trends"]
        E1 -->|Aggregated Endpoints| B2
    end

    style C1 fill:#4285F4,stroke:#333,stroke-width:2px,color:#fff
    style D1 fill:#34A853,stroke:#333,stroke-width:2px,color:#fff
    style E1 fill:#3ECF8E,stroke:#333,stroke-width:2px,color:#fff
    style H1 fill:#EA4335,stroke:#333,stroke-width:2px,color:#fff
    style H2 fill:#FBBC05,stroke:#333,stroke-width:2px,color:#fff
    style H4 fill:#10A37F,stroke:#333,stroke-width:2px,color:#fff
```

---

## ✨ System Showcase & Key Engineering Highlights

### ☁️ Render Web Service Architecture
- **Hosted on Render (Free Tier)**: Deployed as a lightweight Python microservice with Uvicorn.
- **Automatic Health Checks & Zero Operating Cost**: Runs on Render's free tier with automated health checks (`/health`).
- **Native IST Timezone Alignment**: Configured with `TZ="Asia/Kolkata"` environment variable, ensuring all transaction timestamps, daily totals, and standing instructions accurately align with Indian Standard Time (IST).

---

### 🤖 Gemini Flash AI Engine for Unstructured SMS & Text
- **Automated Text Extraction**: Raw transaction alerts (e.g. *"Paid Rs 450 to Zomato via UPI Ref 42938..."*) are parsed using `gemini-flash-latest` into structured JSON parameters: `amount`, `payee/merchant`, `payment_type` (`debit`/`credit`), and `category`.
- **Merchant Normalization**: Strips out noise like raw UPI handles, transaction reference numbers, and VPA strings to produce clean, categorized expense records.

---

### ⚠️ Automated Conflict Detection & Google Tasks / Review Workflow
- **Safety Net**: To prevent incorrect category tagging or ambiguous entries, transactions are automatically assigned `status = 'pending_review'` if:
  - Gemini confidence score is below 80% (`ai_confidence < 0.80`).
  - Categorized under generic `"Others"`.
  - Payee handle is obscure (e.g. raw vendor IDs like `SRI SAI DREAM C`).
- **Instant Google Tasks / Email Alerts**: Dispatches a new task directly into Google Tasks with the amount, merchant, flag reason, and direct review link (or fallback to Resend email).
- **Dedicated Review Web UI**: Users can review pending items on `conflicts.html`, performing one-click **Approve**, **Edit & Approve**, or **Deny/Delete** actions.

---

### 📲 Apple Ecosystem, iOS Scriptable Widget & PWA Front-End
- **Zero-Touch iOS Automation**: Incoming bank SMS notifications trigger background Apple Shortcuts that forward raw text directly to the Cloud Run `/parse-expense` endpoint.
- **iOS Scriptable Widget**: Minimalist OLED dark-themed home screen widget (`scripts/expense_ledger_widget.js`) querying `/summary/entry-page` to present today's spend, daily burn average, and month-to-date total with offline caching.
- **Widgy Home-Screen Widget**: Custom iOS Widgy widget queries Cloud Run APIs to present daily budget burn rates, monthly totals, and recent transaction tapes on the iPhone home screen.
- **Custom Mobile PWA**: Built with Vanilla HTML5/CSS3/JS featuring a custom receipt-styled UI, native iOS safe-area notch support, standalone app mode, and dark mode aesthetics.

---

### 📅 Automated Standing Instructions Engine
- **Fixed Monthly Expenses**: Manages recurring bills, SIP investments, rent, and subscriptions.
- **Smart Generator**: Evaluates active instructions per billing cycle and inserts recurring transactions automatically with status `approved`, ensuring no fixed bill is missed.

---

### 📊 BI Dashboards & Conversational AI: Looker Studio, Google Sheets & ChatGPT MCP
- **Google Looker Studio (Data Studio)**: Connected directly to Supabase PostgreSQL using pre-built SQL analytical views:
  - `monthly_category_summary`: Categorical spend breakdown.
  - `monthly_fixed_vs_variable`: Fixed vs. variable expense ratios.
  - `expenses_flat`: Formatted transaction log optimized for Looker charts.
- **Google Sheets Automated Export**: Syncs raw transaction logs and summary metrics directly into Google Sheets for custom formulas, scenario planning, and offline record keeping.
- **ChatGPT MCP Integration**: Connected Supabase PostgreSQL directly to ChatGPT via Model Context Protocol (MCP), enabling interactive natural language queries, ad-hoc financial insights, and conversational expense analysis.

---

## 🛠️ Tech Stack Overview

- **Cloud Infrastructure**: Render (Web Service Free Tier)
- **Containerization**: Docker (Python 3.11 slim image, Uvicorn)
- **Backend API**: FastAPI (Python), Async HTTPX
- **AI / LLM Engine**: Google GenAI SDK (`gemini-flash-latest`)
- **Database**: Supabase PostgreSQL (SQL triggers, RLS, analytical views)
- **Notifications & Workflow**: Google Tasks Webhook, Resend Email API
- **Mobile Integration**: Apple Shortcuts, Widgy Widget (iOS)
- **Frontend WebApp**: Mobile-first PWA (HTML5, Vanilla CSS Design System, JavaScript)
- **Analytics & BI**: Google Looker Studio, Google Sheets Export Pipeline, ChatGPT (MCP Integration)
