# SplitSpace

A runnable shared living platform with a responsive web client and an authenticated Node.js REST API.

## Run locally

Requires Node.js 20 or newer. No package installation is needed for the included local demo.

PowerShell:

```powershell
$env:PORT = "3000"
$env:JWT_SECRET = "use-a-long-random-value"
node server.js
```

Open [http://localhost:3000](http://localhost:3000).

Demo accounts:

- Member: `demo@splitspace.local` / `splitspace-demo`
- Admin: `admin@splitspace.local` / `admin-demo`
- Sample roommate profiles use `password123`

The local API persists demo state in `data/store.json`. Delete that file while the server is stopped to reset the local demo. Do not put real identity or financial documents in this demo.

## Included workflows

- Public landing page, signup, login, logout and lifestyle profile onboarding
- Signed expiring JWT sessions; scrypt password hashes with per-account salts for new accounts
- Lifestyle matching scored from budget, locality, cleanliness, sleep schedule and household habits
- Verified listing discovery, transparent cost details, owner listing submission and admin approval
- Mutual interest gated persistent chats, visit requests, household workspace and roommate agreements
- Household expense history with equal, percentage and itemized splits, receipt metadata and settlement records
- Monthly rent cycles, due/overdue reminders, payment recording and separate acknowledgement status
- Identity review queue, listing reports, admin role management, pricing and demo subscription records
- PostgreSQL Prisma schema in `prisma-schema.prisma`

## Provider configuration for production

This workspace is the self-contained local implementation. It currently uses Node's built-in HTTP server and a JSON file store so the demo runs without external packages or services. `prisma-schema.prisma` describes the PostgreSQL production data model but is not yet connected to the running API. Set up PostgreSQL and a Prisma repository/adapter before deploying with persistent multi-user data.

Payment collection and processor-confirmed rent status, email/SMS/push delivery, cloud document/receipt storage, external identity checks and legally binding e-signatures require provider accounts and configuration. Those actions are intentionally not represented as successful when no provider is connected. Document and receipt uploads currently save metadata only. Agreement PDF export uses the browser print-to-PDF flow and acceptance is a clearly labeled demo record.

## API outline

All routes are served under `/api`. Authenticated routes require `Authorization: Bearer <token>`.

- `POST /auth/register`, `POST /auth/login`, `GET /me`, `PATCH /profile`
- `GET /listings`, `POST /listings`, `GET /matches`, `POST /interests`
- `GET/POST /chat`, `GET/POST /visits`, `GET/POST /household`
- `POST /expenses`, `PATCH/DELETE /expenses/:id`, `POST /settlements`
- `POST /rent`, `POST /rent/:id/ack`, `GET/POST /agreements`, `POST /agreements/accept`
- `POST /verify`, `GET /notifications`, `POST /subscription`
- Admin-only routes under `/api/admin/*`

## Quick checks

After starting the server:

```powershell
node --check server.js
node --check public/app.js
Invoke-RestMethod http://localhost:3000/api/health
```

Sign in with the demo member to inspect the household flows. Sign out and use the admin account to inspect property, identity, report and role review.
