# MYZ Restaurant — AI-Powered Telegram Ordering & Support Bot

An n8n workflow that powers a Telegram bot for restaurant customer support and order management, using LLM-based intent routing and a RAG pipeline for menu/FAQ questions.

## How it works

1. **Telegram Trigger** — listens for incoming customer messages.
2. **Intent Router (LLM Chain, Groq)** — classifies each message into one of three experts:
   - **Questions Expert** — menu, prices, ingredients, hours, delivery, offers
   - **Orders Expert** — placing, modifying, cancelling, or checking orders
   - **Generalist** — greetings, thanks, casual conversation
3. **Questions Expert (RAG)** — a Supabase vector store (with Mistral embeddings) retrieves relevant menu/FAQ content to answer customer questions.
4. **Orders Expert (AI Agent)** — a LangChain agent with conversational memory that reads, writes, and cancels orders via Google Sheets tools.
5. **Knowledge base ingestion** — a Google Drive trigger automatically downloads, splits, and indexes new menu/FAQ documents into the vector store.
6. **Send a text message** — delivers the response back to the customer on Telegram.

## Tech stack

- **n8n** — workflow orchestration
- **LangChain** (n8n LangChain nodes) — agent, chains, memory, document loading/splitting
- **Groq** — LLM used for intent classification
- **Mistral AI** — chat model and embeddings
- **Supabase** — vector store for RAG
- **Telegram Bot API** — customer-facing chat interface
- **Google Sheets API** — order read/write/cancel tools
- **Google Drive API** — automatic ingestion of new knowledge-base documents

## Setup

1. Import `MYZ_Restaurant.json` into your n8n instance.
2. Reconfigure the following credentials (redacted in this export):
   - Telegram Bot API
   - Groq API
   - Mistral Cloud API
   - Supabase
   - Google Sheets / Google Drive OAuth
3. Point the Google Sheets tools at your own orders spreadsheet, and the Google Drive trigger at your own menu/FAQ folder.
4. Activate the workflow.

## Notes

All credential IDs and names have been redacted from the exported workflow JSON in this repository. You'll need to reconnect your own credentials in n8n after import.
