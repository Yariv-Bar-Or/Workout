# 🏋️ LiftLog
> A mobile-first workout tracker with multi-device sync, offline support and a Hebrew RTL UI

[![Live App](https://img.shields.io/badge/Live%20App-Vercel-black?style=flat-square&logo=vercel)](https://hebrew-workout-tracker.vercel.app)
[![Built with Next.js](https://img.shields.io/badge/Next.js-14-black?style=flat-square&logo=next.js)](https://nextjs.org)
[![Supabase](https://img.shields.io/badge/Supabase-Backend-3ECF8E?style=flat-square&logo=supabase)](https://supabase.com)

---
## 📸 Screenshots

| | | | |
|---|---|---|---|
| ![Login](./screenshots/1.jpeg) | ![Home](./screenshots/2.jpeg) | ![Workout](./screenshots/3.jpeg) | ![Progress](./screenshots/4.jpeg) |

## ✨ Features

- **Multi-device sync** — workouts are stored in Supabase, so they are available on every device you sign in on
- **Offline support** — sets logged without a connection are queued in IndexedDB and synced automatically when the app comes back online or returns to the foreground
- **Installable PWA** — add to the home screen on iOS/Android, with a service worker and an offline fallback page
- **Rest timer with push notifications** — circular countdown between sets, plus a Web Push notification when rest is over (even if the app is in the background)
- **Voice logging** — say a set out loud in Hebrew (browser speech recognition, `he-IL`); the AI parses it into exercise, weight and reps for you to confirm
- **AI exercise suggestions** — see below
- **Stats dashboard** — total volume with time filters and a personal-records list
- **Peak weight trend line** — Recharts ComposedChart shows daily peaks as a trend line with per-set scatter dots on the same axis
- **Export & share** — export your history as CSV, or share a generated PNG summary card via the native share sheet
- **Hebrew RTL UI** — fully right-to-left layout with dark mode throughout
- **Auth** — originally SMS OTP with Twilio; migrated to Supabase password auth to reduce costs

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 (App Router), React 18, Recharts, lucide-react |
| Backend | Supabase (PostgreSQL, Row Level Security, atomic RPC functions) |
| Auth | Supabase Auth (password-based) via `@supabase/ssr` |
| AI | Groq API (`llama-3.3-70b-versatile`) — exercise tips and voice-log parsing |
| Notifications | Web Push (`web-push`, VAPID) |
| Offline | Service worker + IndexedDB queue |
| SMS OTP (prev.) | Twilio — migrated to password auth to reduce costs |
| Deployment | Vercel |

---
## 🤖 AI Exercise Suggestions

Each muscle group card has a 💡 button that opens a modal with an AI-generated exercise suggestion.

- **Provider**: Groq API (free, no credit card required) with `llama-3.3-70b-versatile`
- **Exercise pool**: 20 curated exercises per muscle group (chest, back, shoulders, biceps, triceps, legs)
- **How it works**: A random exercise is picked from the pool and sent to the AI, which returns a structured explanation in Hebrew including: exercise name, general overview, step-by-step instructions, and injury prevention tips
- **Environment variable**: `GROQ_API_KEY`

## 🗂 Architecture

```
/
├── src/
│   ├── app/
│   │   ├── page.jsx, layout.jsx   # App Router entry
│   │   ├── offline/               # Offline fallback page
│   │   └── api/                   # Server routes (all require a signed-in user, except cron)
│   │       ├── muscle-tips/       # AI exercise suggestions (Groq)
│   │       ├── parse-voice/       # AI parsing of voice-logged sets (Groq)
│   │       └── push/              # subscribe / send / cron (rest-timer push backstop)
│   ├── components/                # UI components (WorkoutTracker, StatsDashboard, RestTimer…)
│   ├── hooks/                     # useAuth, useSupabaseDB, useOfflineSync, useRestTimer, useVoiceInput…
│   ├── lib/                       # Supabase client, offline queue, web-push helper
│   └── middleware.js              # Refreshes the Supabase auth session on each request
├── public/
│   ├── sw.js                      # Service worker
│   ├── manifest.json              # PWA manifest
│   └── icons/
├── scripts/                       # Icon generation
└── supabase/
    └── schema.sql                 # Tables, RLS policies and RPC functions
```

## 🚀 Running Locally

```bash
git clone https://github.com/Yariv-Bar-Or/Workout
cd Workout
npm install
cp .env.local.example .env.local   # then fill in the values (see below)
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) or visit the [Live App](https://hebrew-workout-tracker.vercel.app).

To set up the database, run `supabase/schema.sql` in the Supabase SQL editor of a new project.

### Environment variables

| Variable | Required for | Where to get it |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Everything | Supabase → Project Settings → API |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Everything | Supabase → Project Settings → API Keys (publishable key, `sb_publishable_…`) |
| `GROQ_API_KEY` | AI tips, voice logging | [console.groq.com](https://console.groq.com) |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY` | Push notifications | `npx web-push generate-vapid-keys` |
| `VAPID_PRIVATE_KEY` | Push notifications | Same command as above — **server-only, never commit** |
| `VAPID_SUBJECT` | Push notifications | A contact URL, e.g. `mailto:you@example.com` |
| `SUPABASE_SERVICE_ROLE_KEY` | Push cron backstop | Supabase → Project Settings → API Keys — **server-only, bypasses RLS, never commit** |
| `CRON_SECRET` | Push cron backstop | Any long random string, e.g. `openssl rand -hex 32` |

Only the two Supabase variables are needed to run the app; without one of the other groups, just that feature won't work.

**Push cron backstop:** `GET /api/push/cron` sends the "rest is over" push for timers whose page was closed. It is called every minute by a `pg_cron` job inside Supabase (`push-timer-backstop`), which reads the secret from Supabase Vault (`cron_secret`) and sends `Authorization: Bearer <CRON_SECRET>`. (Vercel Cron isn't used because the Hobby plan only allows daily schedules.) The Vault value and `CRON_SECRET` in Vercel must match.

### Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint (`next/core-web-vitals`) |

---

## 🧠 What I Learned

The hardest part was making the Recharts `ComposedChart` show all sets as scatter dots on the same vertical axis while keeping the trend line connecting only daily peaks — without the line zigzagging between individual sets. Solving that required separating the data series into two arrays with different shapes and letting Recharts render them as independent layers on the same chart.
Building real-time sync with Supabase subscriptions taught me how to manage stale state: when a remote change arrives via WebSocket, React's local state might already be ahead of it, so the subscription handler needs to merge rather than replace. I also ran into a subtle RTL layout bug in CSS Flexbox where `row-reverse` and `direction: rtl` interact unexpectedly — the fix was to keep the DOM order consistent and rely on `direction` alone to mirror the layout.
Integrating the Groq API taught me how to manage prompt engineering for consistent output structure — getting the model to always respond in Hebrew with professional fitness terminology, keep exercise names in English, and never deviate from the four-section format required a combination of a strong system prompt and hardcoding the exercise name into the user prompt. I also learned that free-tier AI APIs have model deprecation cycles, which required switching models mid-development.

---

## 📄 License

MIT
