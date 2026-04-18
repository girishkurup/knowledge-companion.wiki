# Architecture

## Request Flow

```
Admin registers interviewee (POST /api/admin/register)
        ↓
Question Bank Agent generates initial questions
        ↓
JWT-signed email link sent to interviewee
        ↓
Interviewee visits /interview/[token]
        ↓
GET /api/interview/start — verifies JWT, activates session
        ↓
Each chat turn: POST /api/interview/chat
  → Companion Agent streams response (SSE)
  → Stream closes
  → Background: Knowledge Graph Agent updates graph
  → Background (every 5 questions): Question Bank refreshes queue
        ↓
Admin views Knowledge Graph + generates PDF reports
```

## Two-Token System

| Token | Where stored | Purpose |
|-------|-------------|---------|
| `interview_sessions.token` | SQLite DB | Internal UUID reference |
| JWT in email URL | Email link | Contains `{ sessionId, email }`, verified on each request |

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript |
| Styling | TailwindCSS |
| AI | Anthropic Claude (claude-sonnet-4-6) |
| Database | SQLite via better-sqlite3 |
| Auth | JWT (jsonwebtoken) |
| Email | Nodemailer + Gmail SMTP |
| PDF | PDFKit |
| Streaming | Server-Sent Events (SSE) |

## Key Files

```
app/
  page.tsx                    # Admin login
  admin/page.tsx              # Admin dashboard
  interview/[token]/page.tsx  # Interviewee chat UI
  api/interview/chat/route.ts # SSE streaming endpoint

lib/
  db.ts                       # SQLite singleton + all DB functions
  auth.ts                     # JWT sign/verify
  config.ts                   # Env var loader (reads .env.local directly)
  agents/
    companionAgent.ts
    questionBankAgent.ts
    knowledgeGraphAgent.ts
    reportAgent.ts
```

## Database Tables

| Table | Purpose |
|-------|---------|
| `interview_sessions` | Session metadata, status, timing |
| `messages` | All chat messages per session |
| `knowledge_graphs` | JSON blob graph + markdown per topic |
| `question_cache` | Pre-generated question queue per session |
| `reports` | Generated report metadata |
