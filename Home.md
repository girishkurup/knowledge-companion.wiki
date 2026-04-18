# Knowledge Companion

An AI-powered interview platform that conducts structured knowledge assessments, builds a dynamic knowledge graph from responses, and generates professional PDF reports.

## Wiki Pages

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation, environment setup, and first run |
| [Architecture](Architecture) | System design, request flow, and AI agents |
| [Admin Guide](Admin-Guide) | Managing sessions, knowledge graphs, and reports |
| [Interview Flow](Interview-Flow) | How the interviewee experience works |
| [AI Agents](AI-Agents) | Details on all 4 Claude-powered agents |
| [Knowledge Graph](Knowledge-Graph) | How concepts are extracted and stored |
| [Deployment](Deployment) | Exposing the app to the internet with ngrok or Vercel |
| [Environment Variables](Environment-Variables) | Full reference for all `.env.local` variables |

## Quick Start

```bash
git clone https://github.com/girishkurup/knowledge-companion.git
cd knowledge-companion
npm install
cp .env.example .env.local   # fill in your keys
npm run dev                  # http://localhost:3000
```
