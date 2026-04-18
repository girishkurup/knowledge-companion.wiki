# Interview Flow

## Interviewee Steps

1. Receive email with unique invitation link
2. Click link → interview page opens
3. Confirmation screen shows name, topic, depth, duration → click **Start Interview**
4. Chat with AI Companion — answers questions naturally
5. Timer counts down in the top bar
6. Session ends automatically when time expires

## Per-Message Flow

```
User sends message → POST /api/interview/chat
        ↓
JWT verified, session checked
        ↓
User message saved to DB
        ↓
Companion Agent streams response → SSE chunks to browser
        ↓
Stream closes → assistant message saved
        ↓
Background (non-blocking):
  → Knowledge Graph Agent extracts concepts
  → (every 5 questions) Question Bank generates gap questions
```

## SSE Format

```
data: {"text":"Hello..."}\n\n
data: {"text":" Let's begin..."}\n\n
data: [DONE]\n\n
```

On completion:
```
data: {"sessionComplete": true}\n\n
data: [DONE]\n\n
```

## Race Condition Protection

A `useRef` guard prevents sending a new message while a response is streaming. The send button is disabled until the stream completes.

## Token Expiry

Interview JWT tokens are valid for **7 days**. After expiry, the admin must register a new session.
