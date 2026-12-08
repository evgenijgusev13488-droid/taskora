# TASKORA backend — MVP starter

This repository is a **development prototype**, not a live marketplace or financial service.

## Included
- FastAPI REST API
- SQLite storage
- Account registration and login with salted scrypt password hashes
- Opaque bearer sessions (7-day expiry)
- Task catalogue and category filtering
- Applications: pending → accepted → submitted → completed (demo)
- 8% example platform commission calculation
- Demo-only ledger summary
- Basic age and guardian-consent gates for accounts under 18

## Explicitly not included
- Real payments, bank accounts, card collection, deposits or withdrawals
- Escrow, custody of customer funds or payment splitting
- Real-money trading, betting, crypto or speculative assets
- File uploads, chat, identity-document collection, ratings moderation
- Production-grade abuse prevention, audit logging or parental consent verification

The virtual exchange in the front-end prototype should remain client-side/demo-only and must never connect to real money.

## Run locally

Requires Python 3.11+.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Set `TASKORA_SECRET` to a unique random value of at least 32 characters.
Then run:

```bash
uvicorn app.main:app --reload
```

Open:
- API health: http://127.0.0.1:8000/health
- Interactive API docs: http://127.0.0.1:8000/docs

The SQLite database is created automatically at `taskora.sqlite3`.

## Basic API flow

1. `POST /auth/register`
2. `POST /auth/login` — copy `access_token`
3. In `/docs`, click **Authorize** and enter `Bearer YOUR_TOKEN`
4. `GET /tasks`
5. A worker account can `POST /tasks/{id}/apply`
6. A client account can accept the application
7. Worker submits; client calls `/confirm-demo`
8. `GET /business/demo-summary` shows simulated commission totals

Example registration body:

```json
{
  "email": "worker@example.test",
  "display_name": "Demo Worker",
  "password": "a-long-demo-password",
  "age": 19,
  "role": "both",
  "guardian_consent": false
}
```

For users aged 14–17, the API blocks applying to tasks and publishing client tasks unless the guardian-consent flag is true. **This flag is only a placeholder, not proof of verified parental consent.**

## Before any public launch in Poland

Do not deploy this as-is or accept real users/payments. The operator must first arrange:
- A Polish legal review of youth work, civil contracts, age limits and parental authority.
- GDPR review and a privacy-by-design data map, retention/deletion process, security review and appropriate notices for minors.
- A real, documented parental-consent process where legally required; a checkbox is not enough.
- Moderation, reporting, safeguarding, scam prevention, customer support and dispute handling.
- A regulated payment provider's review and written confirmation of its rules for minors and marketplace payouts. Do not store card or bank details yourself.
- Tax/accounting advice and clear terms, fee disclosure and refund rules.
- Production infrastructure, HTTPS, secret management, backups, rate limiting, monitoring and security testing.

A parent/guardian and qualified Polish professionals should supervise any real-world launch. Start with adults-only closed testing or a non-payment demo until these requirements are resolved.
