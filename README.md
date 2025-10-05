# SoftLifeApp
Everything to have a soft life 
# Soft Life Frequency (Kitty edition)

Your app-style dashboard for a **soft life that funds itself** — night-owl friendly, Skinny Style aware, and ADHD-proof.

## ✨ Features
- App-like tabs: Today, Rituals, Meals, Money, Tasks, Freeze-Dry, Moon & Energy, Vibes, Concierge, Settings
- **Dark theme** (default), Light optional
- **Auto-check**: Flow steps tick relevant tasks/rituals
- **Smart playlist searches** (Spotify / YouTube / Apple) + Favorites
- **Inline AI Concierge** (free): copy prompts or open in ChatGPT/Perplexity
- **Money micro-task logger**: timestamps + weekly wins
- **Offline-safe**: no external icon CDN; guarded `localStorage`
- Built-in diagnostics (Settings → Diagnostics)

## 🧰 Tech
- Next.js 14+ (App Router), React 18
- TailwindCSS + shadcn/ui (Radix)
- framer-motion
- Vitest for unit tests

---

## 🚀 Quickstart

```bash
# 1) Create and enter the project
npx create-next-app@latest soft-life-frequency --ts --eslint --tailwind --src-dir=false --app
cd soft-life-frequency

# 2) Install deps
npm i framer-motion class-variance-authority clsx tailwind-merge lucide-react
# shadcn/ui CLI
npx shadcn@latest init -d

# 3) Add the shadcn/ui components used here
npx shadcn@latest add button card checkbox input textarea tabs badge progress select

# 4) Replace/add files with the ones in this repo (page.tsx, lib/utils.ts, configs, tests, etc.)

# 5) Dev
npm run dev

# 6) Test
npm run test
