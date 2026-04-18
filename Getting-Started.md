# Getting Started

## Prerequisites

- Node.js v18 or higher
- npm
- An [Anthropic API key](https://console.anthropic.com/)
- A Gmail account with [App Password](https://support.google.com/accounts/answer/185833) enabled

## Installation

```bash
git clone https://github.com/girishkurup/knowledge-companion.git
cd knowledge-companion
npm install
```

## Environment Setup

```bash
cp .env.example .env.local
```

Fill in all values. See [Environment Variables](Environment-Variables) for the full reference.

## Running the App

```bash
npm run dev
```

App starts at `http://localhost:3000`.

## First Login

1. Go to `http://localhost:3000`
2. Sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD` from `.env.local`
3. You land on the Admin Dashboard

## Registering Your First Interviewee

1. Click **Register Interviewee**
2. Fill in name, email, topic, depth level, and duration
3. Click **Send Invitation** — the interviewee receives an email with a unique interview link

## Verifying the Setup

Visit `/api/test-env` in your browser. It should return:
```json
{ "configKey": "SET (sk-ant-api03-...)" }
```
If it shows `MISSING`, check `ANTHROPIC_API_KEY` in `.env.local`.
