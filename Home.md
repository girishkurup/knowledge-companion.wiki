# Knowledge Companion

> **Your Digital Twin Expert — conducting structured interviews so human experts don't have to.**

An AI-powered interview platform that deploys a domain-expert AI agent to conduct structured knowledge assessments via chat. The AI interviews people, extracts a dynamic knowledge graph from their responses, and generates professional PDF reports — all without a human interviewer in the room.

---

## The Problem It Solves

Every organisation relies on human experts to interview people — candidates, consultants, architects, project teams. These interviews are expensive, time-consuming, hard to schedule, and produce no structured output. A senior consultant's or CXO's time is finite. Knowledge shared in meetings evaporates.

**Knowledge Companion replaces the human interviewer with a domain-expert AI agent** that asks the right questions, adapts in real time, never forgets an answer, and delivers structured reports the moment the session ends.

---

## Why It Beats Traditional Interviews

| | Traditional Interview | Knowledge Companion |
|---|---|---|
| Scheduling | Requires matching calendars | Interviewee picks their own time |
| Scale | 1 interviewer × 1 person | 1 admin × unlimited concurrent sessions |
| Consistency | Varies by interviewer | Same rigorous questions every time |
| Output | Notes, if you're lucky | Structured knowledge graph + PDF report |
| Expert time cost | High | Zero — the AI is the expert |
| Interviewee comfort | Pressure of live observation | Relaxed async chat environment |
| Knowledge retention | Lost after the meeting | Persisted in graph, searchable forever |

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [Use Cases](Use-Cases) | All the situations where Knowledge Companion replaces a human interviewer |
| [Getting Started](Getting-Started) | Installation, environment setup, and first run |
| [Architecture](Architecture) | System design, request flow, and AI agents |
| [Admin Guide](Admin-Guide) | Managing sessions, knowledge graphs, and reports |
| [Interview Flow](Interview-Flow) | How the interviewee experience works |
| [AI Agents](AI-Agents) | Details on all 4 Claude-powered agents |
| [Knowledge Graph](Knowledge-Graph) | How concepts are extracted and stored |
| [Deployment](Deployment) | Exposing the app to the internet with ngrok or Vercel |
| [Environment Variables](Environment-Variables) | Full reference for all `.env.local` variables |

---

## Quick Start

```bash
git clone https://github.com/girishkurup/knowledge-companion.git
cd knowledge-companion
npm install
cp .env.example .env.local   # fill in your keys
npm run dev                  # http://localhost:3000
```
