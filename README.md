# SolChat 🤖💸

SolChat is a **non-custodial, AI-powered payment and commerce assistant** built on Telegram, designed for conversational interactions around wallets, payments, and AI-driven workflows.

---

## Overview

SolChat combines **conversational AI**, **asynchronous message processing**, and **crypto-native payments** to create a scalable, chat-first financial assistant.

---

## Key Features

- 🤖 AI agent–driven conversations  
- 💬 Telegram bot as the primary interface  
- ⚡ Asynchronous processing using Redis queues  
- 🔁 Multi-worker support for horizontal scaling  
- 🔐 Fully non-custodial wallet design  
- 🌐 Solana-based wallet and payment ecosystem  

---

## Architecture (High-Level)

- **API Entry (FastAPI)**  
  Acts as the backend gateway, receiving requests and enqueueing messages.

- **Redis Queue**  
  Enables decoupled, asynchronous processing.

- **Bot Layer**  
  Handles Telegram interactions and forwards events into the system.

- **AI Agent (SimpleBot)**  
  Manages conversational intent and AI-powered responses.

- **Wallet Layer**  
  Abstracts wallet interactions while ensuring users retain full control of funds.

---

## Multi-Worker Design

ChatPay supports running **multiple bot workers** using a `WORKER_ID`, enabling:
- Parallel message processing  
- Horizontal scalability  
- Improved reliability and fault isolation  

---

## Environment Variables

Create a `.env` file with the following values:

```env
OPENAI_API_KEY=
EMBEDDING_MODEL=

MONGODB_URI=
MONGODB_DB=

REDIS_HOST=localhost
REDIS_PORT=6379

TELEGRAM_BOT_TOKEN=

MAINNET_RPC_URL=
USDC_MINT_ADDRESS=
PAYER_ADDRESS=
WALLET_ID=

PRIVY_ID=
PRIVY_SECRET=
PRIVY_WALLET_URL=
```
---

## Running the Project
```
python api_entry/main.py
```
## Run multiple bot workers
```
WORKER_ID=worker-1 python bot/main.py
WORKER_ID=worker-2 python bot/main.py
```

