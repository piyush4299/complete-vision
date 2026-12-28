# OutreachPilot — AI-Powered Multi-Channel Lead Outreach Platform

A full-stack outreach automation platform that helps businesses manage and automate lead engagement across Instagram, WhatsApp, Email, and LinkedIn — with AI-powered personalization, smart follow-up sequences, and real-time analytics.

## What It Does

OutreachPilot replaces manual lead outreach with an intelligent automation engine:

- **Multi-Channel Outreach** — Engage leads across Instagram, WhatsApp, Email, and LinkedIn from a single dashboard
- **AI-Powered Templates** — Dynamic message generation with smart placeholder injection based on lead data (name, business, category, city)
- **Smart Daily Plan Engine** — Automatically schedules and prioritizes outreach tasks, respecting per-channel rate limits and safety thresholds
- **Follow-Up Sequences** — Multi-step drip campaigns with configurable timing, channel fallback, and overdue detection
- **Lead Scoring & Hot Leads** — Identify and prioritize high-intent prospects based on engagement signals
- **Parallel Outreach Mode** — Run simultaneous outreach sessions with per-agent allocation overrides
- **Real-Time Analytics** — Track reply rates, conversion metrics, and channel performance

## Screenshots

<!-- Add screenshots by dragging images into the GitHub editor, or place them in a /screenshots folder -->

| Dashboard | Outreach Session | Analytics |
|---|---|---|
| ![Dashboard](screenshots/dashboard.png) | ![Outreach](screenshots/outreach.png) | ![Analytics](screenshots/analytics.png) |

| Follow-Ups | Hot Leads | CSV Upload |
|---|---|---|
| ![Follow-Ups](screenshots/followups.png) | ![Hot Leads](screenshots/hotleads.png) | ![Upload](screenshots/upload.png) |

## Key Features

### Outreach Engine
- Configurable outreach sessions (drip mode vs parallel mode)
- Per-channel daily/weekly caps with safety limits
- Pause, resume, and skip controls during active sessions
- Auto-categorization of leads (Photographer, Makeup Artist, Decorator, Caterer, Venue, DJ, Event Planner)
- City-based targeting across multiple regions

### Follow-Up Automation
- Multi-step follow-up sequences with smart scheduling
- Overdue task detection and prioritization
- Channel fallback — if a lead doesn't respond on Instagram, automatically try WhatsApp or Email
- Sequence progress tracking (step X of Y)

### Analytics Dashboard
- Channel-by-channel performance breakdown
- Daily/weekly outreach volume tracking
- Reply rate and conversion metrics
- Team member performance tracking (multi-user support)

### Data Management
- CSV upload with intelligent column detection (auto-maps Instagram handles, phone numbers, emails, names)
- Supabase-backed data storage with proper migrations
- Export and backup capabilities

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + TypeScript + Vite |
| UI | Tailwind CSS + shadcn/ui (Radix primitives) |
| Backend / DB | Supabase (PostgreSQL + Auth + Realtime) |
| State | React hooks + Context API |
| Deployment | Vercel / Lovable |

## Architecture

```
┌─────────────────────────────────────────────┐
│              React Frontend                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────────┐│
│  │ Outreach │ │ Follow-Up│ │  Analytics   ││
│  │  Engine  │ │  Engine  │ │  Dashboard   ││
│  └────┬─────┘ └────┬─────┘ └──────┬───────┘│
│       │             │              │         │
│  ┌────▼─────────────▼──────────────▼───────┐│
│  │        Daily Plan Engine                ││
│  │  (scheduling, rate limiting, priority)  ││
│  └────────────────┬────────────────────────┘│
│                   │                          │
│  ┌────────────────▼────────────────────────┐│
│  │         Supabase Client                 ││
│  │  (auth, realtime subscriptions, CRUD)   ││
│  └────────────────┬────────────────────────┘│
└───────────────────┼──────────────────────────┘
                    │
        ┌───────────▼───────────┐
        │      Supabase         │
        │  PostgreSQL + Auth    │
        │  + Realtime + Storage │
        └───────────────────────┘
```

## Pages

| Page | Description |
|---|---|
| `/outreach` | Main outreach workspace — run sessions, send messages, track progress |
| `/follow-ups` | Manage and execute follow-up sequences |
| `/hot-leads` | View and act on high-priority leads |
| `/calls` | Phone outreach tracking |
| `/analytics` | Performance dashboards and metrics |
| `/upload` | CSV data import with smart column detection |
| `/settings` | Channel configuration, templates, rate limits |
| `/today` | Daily plan view — prioritized task list for the day |

## Getting Started

```bash
# Clone the repository
git clone https://github.com/animeshkumar2/complete-vision.git
cd complete-vision

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Add your Supabase URL and anon key

# Start development server
npm run dev
```

## Environment Variables

```
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

## License

MIT
