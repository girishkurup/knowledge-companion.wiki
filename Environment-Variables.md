# Environment Variables

All variables go in `.env.local` in the project root.

## Reference

| Variable | Required | Description |
|----------|----------|-------------|
| `ANTHROPIC_API_KEY` | Yes | Anthropic API key from [console.anthropic.com](https://console.anthropic.com/) |
| `ADMIN_EMAIL` | Yes | Admin portal login email |
| `ADMIN_PASSWORD` | Yes | Admin portal login password |
| `JWT_SECRET` | Yes | Random secret for signing tokens. Generate: `node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"` |
| `APP_URL` | Yes | Public base URL (e.g. `http://localhost:3000` or ngrok URL). Used in email invitation links. |
| `SMTP_HOST` | Yes | SMTP hostname (e.g. `smtp.gmail.com`) |
| `SMTP_PORT` | Yes | SMTP port (`587` for Gmail TLS) |
| `SMTP_USER` | Yes | SMTP username / Gmail address |
| `SMTP_PASS` | Yes | App password — **remove all spaces** when copying from Google |
| `EMAIL_FROM` | Yes | Sender display name (e.g. `Knowledge Companion`) |

## Gmail App Password

1. Enable 2-Factor Authentication on your Google account
2. Go to [Google Account → Security → App Passwords](https://myaccount.google.com/apppasswords)
3. Create an app password for "Mail"
4. Copy the 16-character password and **remove all spaces** before pasting

## Notes

- Never commit `.env.local` — it is in `.gitignore`
- `lib/config.ts` reads `.env.local` directly from disk as a runtime fallback for Next.js/Turbopack compatibility
- Restart the dev server after changing any variable
