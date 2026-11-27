# Retainer — project instructions for Claude Code

## What this is

Retainer is a client portal + invoicing app for a solo freelance web developer (me). It has two jobs, equally important:

1. A tool I really use for my direct (non-Upwork) clients: clients, projects, time, invoices, a client portal where clients pay.
2. A portfolio piece for interviews and client pitches: clean code, tests, CI, a public repo, a live demo.

Upwork clients are tracked for time/projects only — never invoiced or paid through Retainer (Upwork terms).

## Accounts and data (important)

* Exactly two accounts: owner (me, real data) and demo (seeded sample data, public "Try the demo" button, reset nightly by a Vercel cron job).
* Public sign-up is disabled.
* Every table that holds user data has an `ownerId` column, and every query is scoped by the logged-in user's id. Never write a query that could return another owner's rows. A test must prove the demo account cannot read owner data.
* Stripe: owner uses my own Stripe account (test mode first, live later). Demo is always test mode.

## Stack

* Next.js 16 (App Router, `src/`), React 19, TypeScript (strict, no `any`)
* Tailwind CSS v4 with design tokens in `@theme` (CSS variables), dark mode via variables
* Postgres on Neon + Drizzle ORM and drizzle-kit migrations
* Better Auth (owner + demo only)
* React Hook Form + Zod (Zod schemas shared between client and server)
* Stripe (Checkout + webhooks), Resend (email), react-pdf (invoice PDFs)
* Vercel AI SDK + AI Gateway, Upstash Redis (rate limiting)
* TanStack Table, Recharts, Motion (`motion` package) for animation
* Vitest (unit), Playwright (e2e), GitHub Actions (CI), Vercel (hosting + previews)

Do not add a library that is not on this list without asking me first.

## Design system (from the approved mockup)

* Mood: calm, trustworthy, quietly premium. App is light and calm; marketing pages are dark and cinematic.
* Fonts: Geist (UI), Geist Mono (money, IDs, invoice numbers — use tabular numbers), Instrument Serif italic (marketing headline accents only). Load with `next/font`.
* Colors:
   * ink `#0E1311`, marketing background `#0B0F0E`, app background `#F6F5F0`, surface `#FFFFFF`, border `#E4E2D9`, muted text `#55615C`
   * brand sage `#2F5D50`, sage dark (sidebar rail) `#24493F`, sage light `#3B6F60`
   * action accent orange `#E8692F` — buttons use DARK text (`#0B0F0E`) on orange for contrast
   * status pills (bg / text): Paid `#E3F1EA`/`#1F6B52`, Sent `#E6EEFB`/`#1E4FA3`, Overdue `#FBE9DF`/`#9A3412`, Draft `#EEEDE6`/`#3F4A46`
* Layout: two-tier sage sidebar (icon rail + labelled panel), content max-width `80rem`, compact tables with right-aligned tabular money columns, bento cards with `1rem`–`1.5rem` radius.
* Motion: every animation explains something (counting up, status changing, progress filling). Always respect `prefers-reduced-motion`.

## Code standards

* Use rem/em for sizing; px only where it makes sense (1px borders, hairlines, SVG viewBox).
* Server Components by default; `"use client"` only when needed. Server Actions for mutations.
* Validate every input at the boundary with Zod. Money stored as integer cents; format only in the UI.
* Accessibility: real `<button>`/`<a>`/`<label>`, visible focus states, `aria-label` on icon-only buttons, 4.5:1 text contrast.
* Every screen designs its empty, loading and error states.
* Secrets only in env vars (`.env.local`, Vercel). Never commit secrets. Keep `.env.example` up to date.
* When unsure how to do something, look up current best practices (official docs first) before writing code.
* Keep files short and focused; split a file only when it genuinely needs it, not preemptively.
* Write clean, readable code: clear names, small functions, no dead code or needless abstraction.

## AI features (Step 8)

1. Draft invoice line items from time entries — structured output validated by a Zod schema; totals always computed in code.
2. Follow-up email writer for overdue invoices — streamed, editable, sent only when I click Send.
3. "Ask Retainer" ⌘K bar — tool calling with READ-ONLY tools scoped by `ownerId`; the model never writes SQL. Guardrails: Upstash rate limits (stricter for demo), a human approves anything that leaves the app, every feature works without AI if the AI call fails.

## Workflow rules (always follow)

* One step at a time. Start each task in plan mode, show the plan, wait for my ok. When the step is done, stop and summarize. Never start the next step on your own.
* Git: after the initial scaffold, never commit to `main`. One feature branch per step (`feat/…`, `fix/…`, `chore/…`, `test/…`, `docs/…`).
* Conventional Commits for every commit.
* Before committing: `npm run lint`, `npx tsc --noEmit`, and tests (once they exist) must pass.
* Open PRs with `gh pr create`: a short summary, a "How to test" checklist, and screenshots where relevant. I check the Vercel preview, review, and squash merge myself — never merge for me.
* Keep explanations short: what you changed and why, in plain words.

## Learning rules (I write these parts myself)

For these, explain the approach and review my code — do NOT write the full implementation unless I ask:

* the Drizzle schema and the `ownerId` scoping helpers
* the Stripe webhook handler
* the invoice status state machine (draft → sent → viewed → paid / overdue)

## Roadmap

1. [ ] Scaffold, repo, Vercel
2. [ ] Design tokens, fonts, app shell
3. [ ] Database (Neon + Drizzle) and schema
4. [ ] Owner login, demo account, nightly demo reset
5. [ ] Clients, projects, time entries
6. [ ] Invoice editor, live preview, PDF
7. [ ] Client portal and Stripe
8. [ ] AI: draft invoice → follow-up writer → Ask Retainer
9. [ ] Dashboard and charts
10. [ ] Tests, CI, landing/case-study page, README

Tick off a step in this file in the same PR that completes it.
