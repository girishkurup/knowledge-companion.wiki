# Admin Guide

## Signing In

Go to the app root URL and sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD` from `.env.local`. Session is stored as an httpOnly cookie valid for 24 hours.

---

## Registering an Interviewee

1. Click **Register Interviewee**
2. Fill in the form:

| Field | Description |
|-------|-------------|
| Name | Interviewee's full name |
| Email | Where the invitation link is sent |
| Topic | Subject of the interview |
| Depth | `beginner` / `intermediate` / `advanced` / `expert` |
| Duration | Interview length in minutes |

3. Click **Send Invitation** — JWT-signed link emailed immediately

---

## Session Statuses

| Status | Meaning |
|--------|---------|
| `pending` | Registered, not yet started |
| `active` | Interview in progress |
| `completed` | Interview finished |
| `expired` | Token expired before completion |

---

## Knowledge Graph Tab

Shows aggregated graph per topic across all sessions:
- **Nodes** — concepts with confidence scores
- **Gaps** — missing or unclear topics with importance ratings
- **Markup** — prose summary from session entries

One graph per topic — all sessions on the same topic contribute to it.

---

## Generating Reports

1. Go to **Reports** tab
2. Select topic and report type (Assessment / Knowledge / Gap Analysis)
3. Click **Generate Report** — takes ~30–60 seconds
4. Download as PDF

Reports are saved and can be re-downloaded without regenerating.
