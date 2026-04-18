# AI Agents

All 4 agents call `claude-sonnet-4-6` via the Anthropic SDK. Each is stateless — context is rebuilt from the database on every invocation.

---

## 1. Companion Agent

**File:** `lib/agents/companionAgent.ts`
**Invocation:** Every chat POST, streaming via SSE

Conducts the interview in real time. Receives full conversation history, time remaining, next suggested question, and a knowledge summary. Adapts tone and depth based on the configured level. Warns the candidate at ≤5 and ≤2 minutes remaining.

---

## 2. Question Bank Agent

**File:** `lib/agents/questionBankAgent.ts`
**Invocation:** At session start + every 5 questions asked

- `generateInitialQuestions(topic, depth, duration)` — generates a prioritized question set before the interview starts (1 question per 3 min, max 20)
- `generateGapQuestions(...)` — reviews knowledge graph gaps and generates 5 targeted questions, avoiding duplicates

Questions have `priority` (1–10) and `rationale` fields.

---

## 3. Knowledge Graph Agent

**File:** `lib/agents/knowledgeGraphAgent.ts`
**Invocation:** After every exchange (background, fire-and-forget)

Receives the Q&A pair and current graph, returns:

```json
{
  "newNodes": [{ "concept": "...", "confidence": 0.8, "category": "...", "description": "..." }],
  "newEdges": [{ "fromConcept": "...", "toConcept": "...", "relationship": "...", "strength": 0.7 }],
  "gaps": [{ "topic": "...", "description": "...", "importance": "high|medium|low" }],
  "markupAddition": "One-line markdown summary."
}
```

TypeScript merge logic upserts nodes (averaging confidence), deduplicates edges, and removes gaps resolved by high-confidence nodes.

---

## 4. Report Agent

**File:** `lib/agents/reportAgent.ts`
**Invocation:** On demand from admin reports page

| Report Type | Content |
|-------------|---------|
| `assessment` | Scores each interviewee 1–10, compares performance |
| `knowledge` | Documents collective knowledge by category |
| `gap_analysis` | Prioritizes gaps, suggests training resources |

Output is Markdown converted to a styled PDF via PDFKit with branded cover page and footer.
