# Agenstella — Multi-Agent AI Platform

A full-stack microservices multi-agent AI platform built with React, Node.js, Express, LangGraph, Redis, MongoDB, Qdrant, Firebase Auth, AWS S3, and Razorpay.

## Architecture

- **`frontend/`**: React + Vite + Tailwind CSS + Redux Toolkit web application with Monaco Editor, Markdown/syntax highlighting, Firebase Google Auth, and Razorpay checkout.
- **`backend/gateway/`**: API Gateway proxying `/api/auth`, `/api/chat`, `/api/agent`, and `/api/billing` with authentication middleware.
- **`backend/services/auth/`**: Authentication & user/credit management service backed by Firebase Admin and MongoDB.
- **`backend/services/chat/`**: Conversation and message persistence service backed by MongoDB and Redis.
- **`backend/services/agent/`**: Multi-agent orchestration service (LangGraph) supporting chat, web search (Tavily), code generation, PDF RAG (Qdrant), vision/image generation, and PDF/PPTX export (AWS S3).
- **`backend/services/billing/`**: Subscription and payment verification service using Razorpay.

## Getting Started

### 1. Clone & Prerequisites

```bash
git clone https://github.com/Napzilla1/Agenstella.git
cd Agenstella
```

- Node.js 20+
- MongoDB
- Redis (`backend/docker-compose.yml` provides a local Redis container)
- Qdrant (for PDF RAG)
- Firebase project (Web app config + `serviceAccountKey.json` in `backend/services/auth/`)
- API keys for Groq, Google Gemini, OpenRouter, Tavily, AWS S3, and Razorpay

### 2. Configure Environment Variables

Copy each `.env.example` to `.env` and fill in your own credentials:

- `frontend/.env.example` -> `frontend/.env`
- `backend/gateway/.env.example` -> `backend/gateway/.env`
- `backend/services/auth/.env.example` -> `backend/services/auth/.env` (also place your Firebase `serviceAccountKey.json` in `backend/services/auth/`)
- `backend/services/chat/.env.example` -> `backend/services/chat/.env`
- `backend/services/agent/.env.example` -> `backend/services/agent/.env`
- `backend/services/billing/.env.example` -> `backend/services/billing/.env`

### 3. Run Locally

Start Redis:

```bash
cd backend
docker compose up -d
```

Install dependencies and start each backend service (`gateway`, `auth`, `chat`, `agent`, `billing`):

```bash
npm install
npm run dev
```

Start the frontend:

```bash
cd frontend
npm install
npm run dev
```

## License

MIT — [Napzilla1](https://github.com/Napzilla1)
