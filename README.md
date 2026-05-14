# Pyonair Scheduler

**Your AI-Powered Scheduling Platform. Branded for You.**

Pyonair Scheduler is a full-featured scheduling and appointment booking platform, part of the Pyonair AI Team product suite. Built for SMBs across all verticals — insurance consultations, legal meetings, healthcare appointments, staffing interviews, real estate showings, and more.

## Features

- Appointment booking with customizable availability
- Calendar sync (Google Calendar, Outlook, Apple Calendar)
- Booking pages with your brand
- Automated reminders and notifications
- Webhooks for integration with other Pyonair tools
- Self-hosted — your data stays with you

## Tech Stack

- **Frontend**: Next.js, React, Tailwind CSS
- **Backend**: tRPC, Prisma
- **Database**: PostgreSQL
- **Cache**: Redis

## Quick Start (Docker)

```bash
cp .env.example .env
# Edit .env with your database and app settings
docker compose up -d
```

The app will be available at `http://localhost:3000`.

## Deployment

Supports Docker Compose, Railway, Vercel, Render, and manual Node.js deployment.

## License

MIT License — see [LICENSE](LICENSE) for details.

## Part of the Pyonair Suite

- **Pyonair Scheduler** — Appointment booking (this repo)
- **Pyonair Support** — Omni-channel customer communication
- **Pyonair Automations** — Workflow automation
- **Pyonair 3D Suite** — Interactive 3D product visualization
- **Pyonair Portal** — AI team management dashboard

---

*Forked from [cal.diy](https://github.com/calcom/cal.diy) (MIT License)*
*Maintained by the Pyonair AI Team*
