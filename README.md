<div align="center">

# **VoltexBazar**

### *The AI Agent Marketplace for the Modern Operator*

[![License: MIT](https://img.shields.io/badge/License-MIT-gold.svg?style=flat-square)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js&style=flat-square)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript&style=flat-square)](https://typescriptlang.org)
[![Status](https://img.shields.io/badge/Status-Preview-orange.svg?style=flat-square)]()
[![Part of](https://img.shields.io/badge/Voltex%20Network-FCRI-purple.svg?style=flat-square)](https://fcri.science)

**Try plug-and-play agent workflows without becoming an infrastructure engineer.**

> **Preview only. Do not send funds.** Workflows are demos. Paid checkout, automatic subscription activation, and hosted agent provisioning are not live.

[Architecture](#architecture) · [Payment Flow](#payment-architecture) · [Quick Start](#quick-start) · [Stack](#stack)

</div>

---

## What is VoltexBazar?

VoltexBazar is the AI agent marketplace inside the Voltex Network — built for non-technical operators, service businesses, and modern commerce teams that want deployable AI agents without becoming infrastructure engineers.

**Primary launch market: UAE**

## Architecture

```
Operator                     VoltexBazar Platform
  |                                |
  ├── Browse agents ──────────────▶ Marketplace
  ├── Try a workflow ─────────────▶ Template demo
  └── Review the result ──────────▶ Preview workspace
```

### Frontend (`/src`)
```
src/app/
├── page.tsx          Landing page
├── marketplace/      Agent browsing and discovery
├── agent/[id]/       Individual agent pages
├── dashboard/        Operator dashboard
├── wallet/           Crypto wallet management
├── pricing/          Plans and pricing
└── auth/             Authentication
```

### Backend (`/server`)
```
server/src/
├── index.js          Express entry point
├── routes/           API route handlers
├── middleware/        Auth, rate limiting, logging
├── lib/              Utilities and helpers
└── prisma/           Database schema and migrations
```

## Payment Architecture

Payments and subscription activation are not available in the preview. The repository contains experimental stablecoin payment scaffolding, not a live checkout or a deposit destination. Do not use any address from example configuration or Git history. See [production blockers](PRODUCTION_BLOCKERS.md) for the remaining work.

## Stack

**Frontend:** Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Framer Motion · Socket.io

**Backend:** Node.js · Express · Prisma ORM · PostgreSQL · JWT auth

**Infra:** Docker Compose · Nginx · PM2 · systemd

## Quick Start

```bash
# Frontend
npm install
npm run dev          # http://localhost:3000

# Backend
cd server
npm install
npx prisma generate
npx prisma migrate deploy
npm run dev          # http://localhost:4000

# Full stack (Docker)
docker-compose up
```

## Environment Variables

```env
# Frontend (.env.local)
NEXT_PUBLIC_API_URL=http://localhost:4000

# Backend (server/.env)
DATABASE_URL=postgresql://user:pass@localhost:5432/voltexbazar
JWT_SECRET=your-secret-min-32-chars
PORT=4000
WEBHOOK_SECRET=your-webhook-secret
```

## Ecosystem

VoltexBazar is part of the **Voltex Network** — operated by the [Fusion Civilization Research Institute (FCRI)](https://fcri.science).

---

*VoltexBazar — AI agents for the modern operator.*
