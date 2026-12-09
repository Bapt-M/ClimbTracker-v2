# ClimbTracker

Web and mobile app for climbing gyms. Route setters document the routes they open; climbers log their sends, compare their progress, and get AI help reading a route or reviewing their movement on video.

Built as a production-shaped TypeScript monorepo: typed API, shared packages, payments, notifications, end-to-end tests and a native mobile build from the same codebase.

## Features

**Routes** — catalogue with pagination, multi-criteria filters (grade, colour, sector, status, date) and full-text search · route creation and editing for setters · interactive gym layout with sectors · hold-colour picker on a photo · photo upload

**Sends & progress** — quick send logging with optimistic updates, attempt counts, flash tracking, projects and favourites · per-route send history · personal statistics with a radar chart

**Social** — user profiles, friend requests, comments per route, global leaderboard with period filters

**AI** — hold detection on route photos, and video movement analysis producing per-move feedback (Claude and Gemini APIs, MediaPipe pose tracking in the browser)

**Admin** — route approval workflow, status management, gym layout configuration

**Platform** — role-based access (user, setter, admin), Stripe subscriptions, email and push notifications (web push + FCM), native iOS/Android builds

## Architecture

```
apps/
├── api/           Hono REST API — routes, validations, comments, friendships,
│                  leaderboard, hold detection, video analysis, Stripe, webhooks
└── web/           React 18 + Vite SPA, also packaged natively via Capacitor
packages/
├── database/      Drizzle ORM schema and migrations (PostgreSQL)
├── auth/          Better Auth — sessions and roles
├── payments/      Stripe integration
├── notifications/ Email (SendGrid) · web push (VAPID) · FCM
├── analytics/     Event tracking
└── ui/            Shared component library
e2e/               Selenium test suites (Python / pytest)
```

## Stack

**Frontend** — React 18 · TypeScript · Vite · Tailwind CSS · Radix UI · TanStack Query · React Hook Form + Zod · MediaPipe Tasks Vision · Capacitor (iOS/Android)

**Backend** — Hono · Node.js · Drizzle ORM · PostgreSQL · Zod · Better Auth · Stripe · Cloudinary

**AI** — Anthropic Claude API · Google Gemini API

**Tooling** — pnpm workspaces · Turborepo · Vitest · Selenium WebDriver · GitHub Actions · Docker

## Getting started

```bash
pnpm install
cp .env.example .env            # Postgres, auth, Stripe, notification keys
pnpm --filter @climbtracker/database db:push
pnpm dev                        # API + web
```

See [`DEVELOPMENT_PLAN.md`](docs/DEVELOPMENT_PLAN.md) for the feature breakdown and [`LAUNCH_PLAN.md`](docs/LAUNCH_PLAN.md) for the notification and native-app setup.
