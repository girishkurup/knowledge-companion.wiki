# Knowledge Graph

## What It Is

A structured representation of what an interviewee knows about a topic, built automatically during the interview after each exchange.

## Structure

```typescript
{
  nodes: KnowledgeNode[]   // concepts demonstrated
  edges: KnowledgeEdge[]   // relationships between concepts
  gaps: KnowledgeGap[]     // topics not covered or poorly understood
}
```

### Node fields

| Field | Type | Description |
|-------|------|-------------|
| `concept` | string | Short concept name (2-4 words) |
| `confidence` | 0–1 | How clearly the candidate understands it |
| `frequency` | number | Times mentioned across exchanges |
| `category` | string | Concept category label |
| `sessionIds` | number[] | Sessions that contributed to this node |

## Update Process

1. After each exchange, Knowledge Graph Agent sends Q&A to Claude
2. Claude returns new nodes, edges, gaps, and a markdown summary
3. Merge logic runs in TypeScript:
   - Existing concept → confidence averaged upward, frequency incremented
   - New concept → added as new node
   - Resolved gap (confidence > 0.6) → removed from gaps list
4. Entire graph saved as JSON blob in SQLite atomically

## Storage

One row per topic in `knowledge_graphs` table:
- `graph_data` — full JSON blob
- `markup` — accumulated Markdown with timestamped session entries

Multiple sessions on the same topic share and contribute to the same graph.

## Update Cadence

- Graph updated after **every exchange** (except the first greeting)
- Question queue refreshed every **5 questions asked**
- Both run as background async after the SSE stream closes
