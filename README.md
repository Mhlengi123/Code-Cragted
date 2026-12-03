# Code-Cragted

Code-Cragted is a React and TypeScript web prototype with an Express development server. The checked server source exposes a health endpoint and a placeholder payment-initiation route; it does not connect to a real payment processor.

## Technology

- React 19
- TypeScript
- Vite
- Express
- Tailwind CSS
- Google Gemini SDK dependency
- Helmet and CORS middleware
- SQLite dependency

## Current server endpoints

| Method | Route | Current behaviour |
|---|---|---|
| GET | `/api/health` | Returns a basic service health response |
| POST | `/api/payment/initiate` | Returns a generated placeholder transaction reference |

**Important:** the payment endpoint is a demonstration stub. It does not initiate a bank transfer, charge a payment method or verify a transaction.

## Prerequisites

- Node.js (current LTS recommended)
- npm

## Run locally

```bash
npm install
cp .env.example .env
npm run dev
```

Configure real values for secrets in your local `.env` file. Never commit API keys, JWT secrets, session secrets or production credentials. The provided example values are placeholders and must not be used in production.

The development server starts on port 3000 by default (or the configured `PORT`).

## Available scripts

```bash
npm run dev
npm run build
npm run preview
npm run lint
```

## Security considerations

- Replace permissive CORS with an explicit allow-list of trusted origins.
- Enable and configure a production Content Security Policy.
- Do not log sensitive payment or personal data.
- Add authentication, authorization, request validation and rate limiting to sensitive endpoints.
- Replace the placeholder payment route with a real provider integration and server-side verification before describing payment functionality as complete.
- Use strong, unique secrets from a secret manager.

## Project status

This repository is a prototype/starter implementation. Build and test status should be verified locally before release; no production payment processing or compliance claim is made here.
