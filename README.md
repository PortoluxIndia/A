# Portolux India — Corporate Website

Lead-generation site with contact form email delivery and a floating WhatsApp button. The original HTML design is preserved unchanged.

## Structure

- **frontend/** — Next.js (serves your HTML + proxies API)
- **backend/** — FastAPI (sends contact form emails)

## Quick start

### 1. Backend (FastAPI)

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
# Edit .env with your SMTP credentials
uvicorn main:app --reload --port 8000
```

### 2. Frontend (Next.js)

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) — your site loads at `/portoluxindia-v2.html`.

## Email setup (.env)

Copy `backend/.env.example` to `backend/.env` and configure:

| Variable | Description |
|----------|-------------|
| `SMTP_HOST` | e.g. `smtp.gmail.com` |
| `SMTP_PORT` | Usually `587` |
| `SMTP_USER` | Your SMTP login |
| `SMTP_PASSWORD` | App password (Gmail) or SMTP password |
| `SMTP_FROM` | Sender address |
| `CONTACT_RECIPIENT` | `info@portoluxindia.com` (default) |

For Gmail, use an [App Password](https://support.google.com/accounts/answer/185833).

## Features added

- **Contact form** — POST `/api/contact` → email to `info@portoluxindia.com`
- **WhatsApp button** — Fixed bottom-right, `+91 9037190445`, pre-filled message, opens in new tab

## Production

Set `BACKEND_URL` for the Next.js rewrite (e.g. your FastAPI host). Run both services behind your domain/reverse proxy.
