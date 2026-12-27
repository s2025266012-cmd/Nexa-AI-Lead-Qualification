# Nexa AI — Automated Lead Qualification & Outreach Engine (n8n)

An end-to-end automated lead qualification and email routing pipeline built with **n8n**, **Google Sheets**, **AI (LLM)**, and **Gmail**.

---

## Overview

Sales teams lose high-intent prospects when leads sit in spreadsheets waiting for manual review. **Nexa AI** eliminates that bottleneck by automatically ingesting new leads, evaluating intent with AI, routing them through conditional logic, sending personalized outreach, and keeping records synced in real time.

## Workflow Architecture

1. **Real-Time Ingestion (`Google Sheets Trigger`)**  
   Detects every new lead row automatically as soon as a form is submitted.
2. **AI Qualification (`Message a model`)**  
   Analyzes prospect details using an LLM prompt to evaluate intent, fit, and priority.
3. **Data Normalization (`Edit Fields`)**  
   Structures and prepares the AI output for clean downstream routing.
4. **Smart Conditional Routing (`If` / `If1`)**  
   Separates high-priority qualified leads from standard inquiries for tailored handling.
5. **Automated Outreach (`Gmail`)**  
   Sends personalized emails to qualified prospects instantly.
6. **CRM Sync (`Update row in sheet`)**  
   Updates lead status back in Google Sheets to maintain a single source of truth.

## Tech Stack

- **Automation:** n8n
- **AI / LLM:** Google Gemini / LLM node
- **Database / CRM:** Google Sheets
- **Outreach:** Gmail

## How to Import & Use

1. Download `nexa-ai-lead-qualification.json` from this repository.
2. Open your **n8n** instance and create a new workflow.
3. Click **`...` (Menu) → Import from File** and select the downloaded `.json` file.
4. Reconnect your credentials for:
   - **Google Sheets** (Trigger & Update nodes)
   - **AI Model** node
   - **Gmail** node
5. Map your own Google Sheet columns and click **Publish**.

## Repository Contents

- `nexa-ai-lead-qualification.json` — Exported n8n workflow file
- `README.md` — Project documentation and setup guide

---

Built by **Syeda Ayesha Maqsood**
