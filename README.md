# AetherOS — Futuristic AI Personal Operating System

AetherOS is an original, cinematic, full-stack AI assistant platform designed to become a unified operating layer across personal life and professional workflows.

## 1) What is implemented in this scaffold

This repository now includes:

- A production-oriented monorepo folder structure.
- Frontend (Next.js + TypeScript + Tailwind) architectural blueprint with core UI modules.
- Backend (Node.js + Fastify + TypeScript) modular API and orchestration architecture.
- PostgreSQL schema (Prisma) for users, memory, tasks, events, reminders, integrations, activity logs, automations, and files.
- Tool-calling architecture design (action confirmation + audit log).
- Real-time + sync architecture plan (WebSockets + background jobs).
- Security and privacy baseline.
- Environment variable templates.
- Local setup and deployment instructions.
- Phased roadmap from MVP to native apps + smartwatch.

> Note: This is an implementation-ready foundation and reference architecture. Third-party integrations (Google, Microsoft, Slack, etc.) require API keys/OAuth app setup.

---

## 2) Product Identity (Original)

- **Product Name:** AetherOS
- **Assistant Persona Name:** Aether Core
- **Design Language:** Mythic-futuristic command center
- **Visual Motifs:** Orb-core AI nucleus, glass panels, neon cyan/violet/gold accents, dynamic starfield gradients

No Marvel/Jarvis/Stark branding or assets are used.

---

## 3) High-Level Architecture

```txt
┌───────────────────────────────────────────────────────────────┐
│                       Client Surfaces                         │
│  Web App (Next.js/PWA) | Mobile apps (future) | Watches      │
└───────────────┬───────────────────────────────────────────────┘
                │ HTTPS/WebSocket
┌───────────────▼───────────────────────────────────────────────┐
│                      API Gateway Layer                        │
│        Fastify REST + WebSocket + Auth middleware             │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│                   Domain Application Services                 │
│ Tasks | Calendar | Reminders | Memory | Files | Integrations  │
│ Automations | Notifications | Activity Log | Developer Tools  │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│                    AI Orchestration Engine                    │
│  Planner | Tool Router | Policy Guard | Confirmation Layer    │
│  Context/Memory Composer | Streaming Response Adapter         │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│                      Data + Integrations                      │
│ PostgreSQL | Redis | Object Storage | OAuth Providers         │
│ Gmail/Calendar/Notion/GitHub adapters | Queue workers         │
└───────────────────────────────────────────────────────────────┘
```

---

## 4) Repository Structure

```txt
.
├─ apps/
│  ├─ web/                      # Next.js frontend (dashboard, chat, voice UI)
│  └─ api/                      # Fastify backend API + orchestration
├─ packages/
│  ├─ ui/                       # Shared futuristic component library
│  ├─ config/                   # Shared lint/ts/tailwind configs
│  ├─ types/                    # Shared domain and API types
│  └─ sdk/                      # Typed API client for web/mobile
├─ infra/
│  ├─ docker/
│  ├─ terraform/
│  └─ k8s/
├─ docs/
│  ├─ architecture.md
│  ├─ api-spec.md
│  ├─ security.md
│  └─ roadmap.md
├─ prisma/
│  └─ schema.prisma
├─ .env.example
└─ README.md
```

---

## 5) Frontend Implementation (Next.js)

### App sections

- Home Dashboard
- AI Chat
- Voice Command Center
- Calendar
- Tasks
- Reminders
- Emails
- Notes
- Memory
- Files
- Trackers
- Automations
- Notifications
- Daily Summaries
- Activity Log
- Integrations
- Connected Devices
- Workspaces
- Development Tools
- Settings

### UI system

- **Theme:** dark-first, glassmorphism panels, neon accents
- **Core components:**
  - `AICoreOrb`
  - `GlassPanel`
  - `CommandInput`
  - `VoiceWaveform`
  - `MetricWidget`
  - `TimelineFeed`
  - `IntegrationCard`
  - `AutomationBuilder`

### Responsive system

- Desktop: multi-panel command center
- Tablet: stacked dashboard and quick actions
- Mobile: voice-first + condensed actionable feed

### PWA support (Phase 4)

- Installable app shell
- Service worker caching
- Offline queue for command intents

---

## 6) Backend Implementation (Node.js/Fastify)

### Core modules

- `auth`
- `users`
- `tasks`
- `calendar`
- `reminders`
- `emails`
- `memory`
- `files`
- `trackers`
- `automations`
- `notifications`
- `activity-log`
- `integrations`
- `ai-orchestrator`
- `developer-tools`

### Suggested API route map

- `POST /auth/login`
- `POST /auth/oauth/:provider/callback`
- `GET /dashboard/summary`
- `GET /tasks` / `POST /tasks` / `PATCH /tasks/:id`
- `GET /calendar/events` / `POST /calendar/events`
- `POST /emails/summarize`
- `POST /assistant/chat`
- `POST /assistant/voice/session`
- `POST /automations`
- `POST /integrations/:provider/connect`
- `GET /activity-log`

---

## 7) AI Orchestration + Tool Calling

### Execution pipeline

1. User message (text/voice transcript)
2. Intent + policy classification
3. Context assembly (memory + recent activities + relevant objects)
4. Tool plan proposal
5. **Confirmation gate for sensitive actions**
6. Tool execution
7. Activity log write
8. Streaming response + suggested next actions

### Tool contracts (examples)

- `createTask(input)`
- `updateTask(input)`
- `createEvent(input)`
- `summarizeEmails(input)`
- `draftEmail(input)`
- `createReminder(input)`
- `searchFiles(input)`
- `createTracker(input)`
- `updateTracker(input)`
- `runAutomation(input)`
- `analyzeCode(input)`
- `generateDocumentation(input)`
- `reviewPullRequest(input)`

### Safety rules

- No outbound external actions without explicit confirmation when impact is material (email send, delete, money workflows, access revocation).
- Log all tool calls and state transitions.

---

## 8) Database Schema (PostgreSQL)

See `prisma/schema.prisma` for concrete schema.

Primary entities:

- `User`
- `ConnectedAccount`
- `Task`
- `Reminder`
- `CalendarEvent`
- `Note`
- `MemoryEntry`
- `FileObject`
- `Tracker`
- `TrackerItem`
- `Automation`
- `AutomationRun`
- `Notification`
- `ActivityLog`
- `Conversation`
- `Message`

---

## 9) Integrations Architecture

Use provider adapters:

- `providers/google/*`
- `providers/microsoft/*`
- `providers/github/*`
- `providers/slack/*`

Each adapter includes:

- OAuth flow
- token refresh + revocation
- permissions capability map
- normalized domain mapping (raw provider → internal model)

---

## 10) Device Sync Architecture

- WebSocket channels per user session
- Redis pub/sub for horizontal fan-out
- Change-data events emitted from services
- Local cache + optimistic UI updates
- Conflict handling using version fields/timestamps

---

## 11) Authentication & Authorization

- OAuth + email/passkey optional
- JWT short-lived access tokens + rotating refresh tokens
- Provider tokens encrypted at rest
- Scope-aware permissions
- Action confirmation policies for sensitive operations

---

## 12) Security Baseline

- TLS everywhere
- Input validation (Zod)
- Rate limiting and abuse guard
- Secrets in vault/secret manager
- Field-level encryption for sensitive artifacts
- Immutable audit trail for assistant actions
- User-controlled memory visibility/edit/delete toggles

---

## 13) Environment Variables

See `.env.example`.

Categories:
- Core app
- Database/cache
- AI provider keys
- OAuth credentials
- Storage/CDN
- Notifications
- Observability

---

## 14) Local Setup

1. Install dependencies (pnpm recommended)
2. Create `.env` from `.env.example`
3. Start PostgreSQL + Redis
4. Run migrations
5. Start API + Web

```bash
pnpm install
cp .env.example .env
pnpm prisma migrate dev
pnpm dev
```

---

## 15) Deployment

- Frontend: Vercel/Cloudflare Pages or containerized Next.js
- API: containerized Fastify on Kubernetes/Fly/Render/AWS
- DB: managed PostgreSQL
- Cache/queue: managed Redis
- Storage: S3-compatible object storage

Recommended production setup:
- Blue/green deploys
- DB backups + PITR
- Queue dead-letter handling
- Centralized logs/metrics/traces

---

## 16) Browser Limitations & Native App Improvements

### Browser limitations

- Always-on wake word is limited by browser background audio constraints.
- Persistent low-latency microphone capture is restricted by tab focus/power policies.
- Push notifications vary by browser and OS restrictions.

### Native app advantages (future)

- Reliable wake-word daemon
- Better background execution
- richer notification actions
- deeper device integrations (contacts, files, sensors, wearables)

---

## 17) What requires API keys / third-party setup

Requires setup:

- AI model API key(s)
- Google OAuth (Gmail/Calendar/Drive)
- Microsoft OAuth (Outlook/Calendar/OneDrive)
- GitHub/GitLab apps
- Slack/Discord/Notion apps
- Push notification provider credentials

Works without external integrations:

- Core dashboard shell
- local task/reminder/note/memory flows
- local orchestration/testing stubs

---

## 18) Roadmap (Phased)

### Phase 1
- Auth, dashboard, AI chat, tasks, basic reminders, futuristic UI

### Phase 2
- Google Calendar + Gmail, robust tool calling, activity logs

### Phase 3
- Voice assistant, files/docs, trackers, automations

### Phase 4
- PWA offline sync + notifications + mobile-first optimization

### Phase 5
- Native iOS/Android/watch apps, wake-word, advanced proactive agents

---

## 19) Recommended immediate next sprint

1. Scaffold monorepo with Turbo + pnpm workspaces
2. Implement auth + user + task + reminder modules end-to-end
3. Add AI chat with constrained tool-calling for task/reminder routes
4. Build dashboard + chat + command input + orb core UI
5. Add activity log and confirmation dialog framework

