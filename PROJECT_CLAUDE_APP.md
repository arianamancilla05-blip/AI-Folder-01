# CLAUDE.md — Application Project Configuration

> **Where this file lives:** Root of your app project folder (`./CLAUDE.md`)
>
> Use this template when Claude is helping you **BUILD** software — a web app, SaaS,
> API, mobile app, or any traditional development project.
>
> This file inherits from your Global `~/.claude/CLAUDE.md` automatically.
> Only add project-specific details here — don't duplicate your global rules.
>
> **Delete this instruction block after filling in your details.**

---

## Project: [Project Name]
[One-sentence description — what this does and who it's for.]

---

## Tech Stack
- **Frontend**: [React / Next.js / Vue / Astro / etc.]
- **Styling**: [Tailwind CSS / shadcn/ui / CSS Modules / etc.]
- **Backend**: [Supabase / Express / Firebase / etc.]
- **Database**: [Supabase Postgres / MongoDB / SQLite / etc.]
- **Auth**: [Supabase Auth / Clerk / NextAuth / etc.]
- **Deployment**: [Vercel / Netlify / Railway / Hostinger VPS / etc.]
- **AI**: [Anthropic Claude API / OpenAI / etc. — if applicable]

---

## Key Commands
```bash
npm run dev       # Dev server (port 5173)
npm run build     # Production build
npm run test      # Run tests
npm run lint      # Lint check
npx supabase gen types typescript --local > src/types/database.ts  # Regen DB types
```

---

## File Structure
```
src/
├── components/    — Reusable UI components
├── features/      — Feature-specific modules
├── hooks/         — Custom React hooks
├── lib/           — Utility functions and helpers
├── pages/         — Route-level page components
├── types/         — TypeScript type definitions
└── styles/        — Global styles and theme config
supabase/
├── migrations/    — Database migration files
└── functions/     — Edge functions
```

---

## Architecture Notes
- [Key design decisions — e.g., "All automation logic lives in `src/features/automations/`"]
- [Known constraints — e.g., "Supabase RLS policies require auth on all tables"]
- [Integrations — e.g., "GHL webhook hits `/api/webhook`, signed with `GHL_WEBHOOK_SECRET`"]
- [Data model — e.g., "Users → Workspaces → Projects (nested ownership)"]
- [Gotchas — e.g., "Vite uses `import.meta.env`, not `process.env`"]

---

## Environment Variables
- All vars live in `.env` (never committed — listed in `.gitignore`)
- See `.env.example` for required variable names and placeholder values
- If `.env.example` doesn't exist, create it before adding any secrets
- Confirm `.env` is in `.gitignore` before first commit: `git status`

### Required Variables (no real values here — reference `.env.example`)
```
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
ANTHROPIC_API_KEY=
[add others]
```

---

## Project Security
- **NEVER** hardcode Supabase URLs, anon keys, Stripe keys, or any service credentials in source code
- All credentials come from `.env` via `import.meta.env` (Vite) or `process.env` (Node)
- [Project-specific rules — e.g., "RLS enabled on all tables" / "Stripe webhook signature required" / "Admin routes require role check"]
- If a secret is exposed: rotate it immediately — deleting the line is not enough

---

## Brand / Design Rules
- **Primary color**: [hex]
- **Secondary color**: [hex]
- **Accent**: [hex]
- **Font**: [font family]
- **Design system**: [e.g., "Use shadcn/ui — never raw HTML inputs or buttons"]
- [Any visual consistency rules — e.g., "Cards: white, medium roundness, soft shadow, no border"]

---

## Reference Files (Point — Don't Dump)
- Brand voice → `./docs/brand-voice.md`
- API integration details → `./docs/api-reference.md`
- Database schema → `./supabase/migrations/`

---

## Current Status
- **Built**: [What's complete — e.g., "Auth flow, dashboard layout, onboarding sequence"]
- **In Progress**: [What's active — e.g., "Results page, email trigger logic"]
- **Known Bugs**: [e.g., "Mobile nav doesn't close on route change"]
- **Next Up**: [Immediate priority — e.g., "Wire up Stripe webhook, test end-to-end"]

---

## Error Handling Protocol
If something fails in this project:
1. Read the full error — don't skip the stack trace
2. Check if the issue is in the frontend, backend, or a third-party service
3. If it involves a paid API call (Anthropic, Stripe, etc.), **ask before retrying**
4. Fix, verify, then document any quirks you discovered
5. Run tests/typecheck after the fix before saying "done"
