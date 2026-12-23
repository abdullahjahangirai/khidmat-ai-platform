<div align="center">

  <img src="khidmat-ai/frontend/khidmatai-logo.png" alt="KHIDMAT AI Logo" width="180" />

  # KHIDMAT AI
  ### *Source-First Multi-Agent AI Social Welfare Navigation Platform*

  <p align="center">
    Connecting underserved citizens in Pakistan with verified NGOs, healthcare, scholarships, and aid programs — powered by <b>FastAPI</b>, <b>LangGraph</b>, <b>SQLite</b>, <b>OpenStreetMap</b>, and a resilient <b>Multi-LLM Fallback Chain</b>.
  </p>

  <p align="center">
    <a href="https://khidmatai-hackathon-project.onrender.com/"><img src="https://img.shields.io/badge/Live_Demo-Render-087b5a?style=for-the-badge&logo=render&logoColor=white" alt="Live Demo" /></a>
    <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
    <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
    <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
    <img src="https://img.shields.io/badge/Alibaba_Cloud-Qwen-FF6A00?style=for-the-badge&logo=alibabacloud&logoColor=white" alt="Qwen" />
  </p>

  <p align="center">
    <a href="#-overview">Overview</a> •
    <a href="#-key-features">Features</a> •
    <a href="#-architecture">Architecture</a> •
    <a href="#-api-reference">API Reference</a> •
    <a href="#-getting-started">Getting Started</a> •
    <a href="#-team">Team</a>
  </p>

</div>

---

## 🌟 Overview

Navigating social welfare programs, scholarships, free healthcare, and emergency relief in Pakistan is fragmented and confusing. Citizens often miss out on vital support simply because they don't know which organization qualifies them or what documents to bring.

**KHIDMAT AI** solves this with a **source-first, agentic AI platform**. Built for the **Alibaba Cloud AI Hackathon Pakistan 2026** (pitched live at NASTP Karachi), it combines a verified SQLite knowledge base, real-time web grounding via **Tavily**, geospatial facility mapping via **OpenStreetMap (Overpass API)**, and a multi-model LLM fallback chain (**Qwen → Groq → Deterministic Verified Mode**).

> **Design Philosophy:** *Zero hallucinations, zero jargon.* Every AI response is grounded in official records, concise, bulleted, and linked to an **Official Source**.

---

## ✨ Key Features

| Module | Route | Description |
| :--- | :--- | :--- |
| **Public Landing Page** | `/` | Unified **Manrope / Green (`#087b5a`)** design system with persistent dark/light theme (`khidmat-theme`), hero showcase, services, impact bar, and login-aware CTAs. |
| **Real Authentication** | `/login`, `/register` | API-backed individual registration (bcrypt password hashing) and **Organization Registration** with admin-approval workflow. |
| **User Dashboard** | `/dashboard` | Auth-guarded portal with live stats, program directory with search/filters, **Eligibility Checker**, **4-step Application Wizard**, saved programs, and emergency helplines. |
| **AI Assistant (Chat)** | `/chat` | Auth-guarded ChatGPT-style interface powered by **LangGraph**. Features clean program cards, *Official Source* links, **Voice Input (STT)**, and **Voice Replies (TTS)**. |
| **Nearby Help Map** | `/dashboard` | Interactive **Leaflet** map merging curated welfare facilities with live geo-verified locations from **OpenStreetMap (Overpass API)**. |
| **Admin Dashboard** | `/admin` | Token-protected control panel for full **Program CRUD**, **Organization Approvals** (`pending`/`approved`/`rejected`), hero sliders, ticker announcements, and geo-scraper triggers. |

---

## 🏗 Architecture

### 1. System & Agentic Workflow

```mermaid
flowchart TD
    U[User Browser / Mobile] -->|HTTP / REST| F[FastAPI Backend]
    F --> A[Auth & RBAC<br/>bcrypt + Admin Key]
    F --> G[LangGraph StateGraph]

    subgraph Agent Pipeline
        G --> R[1. retrieve_db<br/>SQLite Knowledge Base]
        R --> S[2. search_web<br/>Tavily Live Search if < 2 strong matches]
        S --> M[3. synthesize<br/>Multi-LLM Fallback Chain]
    end

    subgraph Multi-LLM Fallback Chain
        M --> Q1[1. qwen3.7-plus]
        Q1 -.->|on error| Q2[2. qwen3.6-plus]
        Q2 -.->|on error| Q3[3. qwen3.6-flash]
        Q3 -.->|on error| GR[4. Groq llama-3.3-70b-versatile]
        GR -.->|on error| DM[5. Deterministic Verified Mode]
    end

    F --> GEO[OpenStreetMap Overpass API<br/>Nearby Facilities]
    DM --> OUT[Source-Grounded JSON Response<br/>Summary + Documents + Next Steps + Official Sources]
    Q1 --> OUT
