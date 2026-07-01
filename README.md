# Her Aviation Era — Architecture & Engineering Deep Dive

> **Live product:** [heraviationera.com](https://heraviationera.com) · ~150 active users · Solo-built and operated
>
> The product source is private (it's a commercial SaaS), so this repo documents **how it's built** — the architecture, release engineering, security posture, and the AI-augmented workflow behind it — for anyone who wants to evaluate the engineering rather than take my word for it.

**Who am I?** Ravi Kumar — [GitHub](https://github.com/ravikr-mca) · [LinkedIn](https://www.linkedin.com/in/ravi-kumar-7834a480) · Founder & sole engineer on this product since January 2026, after 8+ years as a senior frontend engineer at tiket.com, Paytm, and Paytm Payments Bank.

---

## What the product is

A full-stack SaaS platform coaching aspiring cabin crew end to end:

- **Interview prep bank** — 150+ curated airline interview questions with model answers, taxonomy-tagged, freemium-gated
- **Study hub & aspirant toolkit** — study modules plus 6 self-serve tools (eligibility checker, BMI, grooming, salary, aptitude, self-intro builder)
- **Paid coaching bookings** — admin-managed availability slots, calendar integration, paid session checkout
- **CV template store** and downloadable materials
- **Member dashboard** — freemium tier gating across 15+ product surfaces
- **Founder admin console** — user management, revenue KPIs (INR/USD split), purchase/booking insights, feedback outreach

Real product, real paying members, real production traffic — not a portfolio demo.

## Stack at a glance

| Layer | Choice | Why |
|---|---|---|
| Framework | **Next.js 16 (App Router) + React 19 + TypeScript** | One codebase for marketing site, member app, and admin; server components keep the data layer server-side |
| Database & Auth | **Supabase (PostgreSQL + RLS + Auth)** | Postgres with Row-Level Security as the *primary* authorization layer, not an afterthought |
| Hosting & CI/CD | **Vercel + GitHub Actions** | Preview deployments per branch; gated production migration job |
| Payments | **Razorpay (INR) + PayPal + Stripe (USD)** | Multi-gateway, multi-currency billing with webhook-driven entitlements |
| Email | **Resend (SMTP for auth + transactional)** + Turnstile CAPTCHA & email validation to protect deliverability |
| Analytics | **PostHog + Microsoft Clarity** behind a cookie-consent banner |
| AI workflow | **Claude Code (Anthropic)** as an engineering partner across the entire SDLC — see below |

## Architecture

```mermaid
flowchart LR
    U[Users] --> V[Vercel Edge / Next.js App Router]
    V -->|server components + route handlers| S[(Supabase Postgres\nRLS + Auth)]
    V --> P1[Razorpay]
    V --> P2[PayPal]
    V --> P3[Stripe]
    P1 & P2 & P3 -->|webhooks| V
    V --> R[Resend SMTP]
    V --> A[PostHog / Clarity]
    GH[GitHub Actions] -->|gated migration job| S
    GH -->|nightly encrypted dumps| B[(Cloudflare R2\n3-2-1 backups)]
```

### Environment & release topology

Two fully separate Supabase projects — **staging** and **production** — with a promotion pipeline that never lets untested code or schema near prod:

```
feat/<slug> branch ──► Vercel preview (STAGING db)      ← checkpoint 1
      │
      ▼
staging branch    ──► staging deployment (STAGING db)   ← checkpoint 2
      │
      ▼  PR + CI (lint · type-check · build · migration-check · RLS guard)
main              ──► production (PROD db)
```

- Local dev and **all** preview deployments point at staging — production credentials never sit in a laptop `.env`
- Production DB migrations run only through a **manually-confirmed GitHub Actions job** that takes a pre-migration backup first
- Schema changes follow **expand/contract**: add nullable columns first, drop old ones in a later release — zero-downtime by construction
- Every release is tagged (SemVer), changelogged, and mirrored to an in-app "What's New" feed

### Security posture

- **Row-Level Security on every table** — a CI "RLS guard" job fails the build if a table is created without policies
- Freemium entitlements enforced in the database (RLS policies), not just hidden in the UI
- GDPR-aligned **account deletion** (user-initiated and admin), cascading through auth + app data
- **3-2-1 backup / disaster-recovery**: nightly encrypted `pg_dump`s to Cloudflare R2 via GitHub Actions, plus provider-side backups
- Payment webhooks verified by signature; race conditions between checkout and entitlement handled idempotently

### Payments & monetization

- Freemium model with tier gating across 15+ surfaces (content truncation, locked previews, upgrade prompts)
- Three gateways, two currencies: Razorpay (INR), Stripe + PayPal (USD), each with webhook-driven fulfillment
- Admin KPI dashboard reports revenue split by currency/gateway with GST-relevant timestamps

## The AI-augmented workflow

This entire product is built in **pair-engineering with Claude Code** — and that's a deliberate engineering discipline, not autocomplete:

- Claude drives the full loop under my direction: branch → implement → migrate staging → verify on preview → PR → CI → in-chat approval → squash-merge → gated prod migration → tag + release
- Every merge and every production DB change still requires **my explicit approval** — the human stays the gate
- The workflow itself is codified in the repo (`CLAUDE.md` + governance docs), so the AI follows the same release rules a human teammate would
- Net effect: one person ships at the cadence of a small team — nearly 40 squash-merged PRs, 8 versioned releases, and 23 schema migrations in the first ~6 months — without giving up CI gates, staged rollouts, or backups

I believe this is what senior engineering looks like now: the leverage of AI with the judgment and guardrails of an experienced engineer.

## Selected engineering highlights

- **Booking system** — admin-managed availability slots as the source of truth, calendar integration for meeting creation, timezone-safe slot rendering, paid checkout
- **Auth onboarding** — auto-login signup, email verification flow, edge-middleware auth redirects, and a payment/signup race-condition fix
- **Email deliverability** — moved auth email to dedicated SMTP (Resend), added CAPTCHA + address validation after a bounce-rate warning; deliverability restored
- **Analytics funnel** — PostHog + Clarity behind cookie consent, with conversion instrumentation feeding feature decisions
- **Custom domain cutover** — apex-canonical DNS, auto-TLS, CAA records, zero-downtime switch

---

### Want to verify any of this?

The product is live at [heraviationera.com](https://heraviationera.com). I'm happy to walk through the private codebase, the CI pipelines, or the Supabase setup live on a call — that's usually more convincing than a README.

📫 **ravichoudhary1722@gmail.com**
