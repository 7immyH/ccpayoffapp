# Credit Card Payoff App — Project Brief

## Project Goal
A web app that lets users compare different credit card payoff strategies (avalanche, snowball, etc.) across different timelines. Long-term goal: monetize via freemium SaaS.

---

## Agreed Tech Stack

| Layer | Choice | Notes |
|---|---|---|
| Framework | **Next.js** | App Router, API routes replace a separate backend |
| Styling | **Tailwind CSS** | Utility-first, pairs naturally with React components |
| UI Components | **shadcn/ui** | Free component library built on Tailwind |
| Database + Auth | **Supabase** | Postgres, auth, storage — single data layer |
| Payments | **Stripe** | Subscriptions + one-time payments |
| Deployment | **Vercel** | Native Next.js support, free tier to start |
| Rate Limiting | **Upstash** | Add later only if needed (Redis-speed limiting) |

---

## Key Architecture Notes

- **No separate backend** — Next.js API routes handle server-side logic
- **Supabase handles auth and user data** — card details, payoff plans, saved scenarios
- **Stripe handles payments only** — link via `stripe_customer_id` stored on Supabase user record
- **Do not store payment data in Supabase** — Stripe owns that
- **Upstash deferred** — only introduce if high-frequency API abuse becomes an issue

---

## Core Features (MVP)

### Free Tier
- Add 1–2 credit cards
- Compare avalanche vs. snowball payoff strategies
- View payoff timeline and total interest paid

### Paid Tier ($5–10/mo via Stripe Subscriptions)
- Unlimited cards
- Save and name multiple payoff scenarios
- Export results to PDF
- Extended projections and what-if analysis

---

## Payoff Strategies to Implement
- **Avalanche** — pay highest interest rate first (minimizes total interest)
- **Snowball** — pay smallest balance first (psychological wins)
- **Custom** — user-defined payment order or fixed extra payment amounts

---

## Data Model (Supabase)

```
users
  id, email, stripe_customer_id, plan (free | pro), created_at

cards
  id, user_id, name, balance, apr, minimum_payment, created_at

scenarios
  id, user_id, name, strategy (avalanche | snowball | custom), extra_payment, created_at

payoff_results (optional cache)
  id, scenario_id, month, remaining_balance, interest_paid, created_at
```

---

## Monetization Path
- Freemium model — free tier drives signups, paid tier gates advanced features
- Use Stripe Subscriptions (monthly/annual)
- Gate features in Next.js middleware based on `plan` field from Supabase user record

---

## Dev Notes (Learning Context)
- Developer is intermediate Python, learning Next.js coming from React basics
- Explain Next.js concepts building on React foundations (server components, API routes, middleware)
- Previous experience: IBM full stack / data engineering, Kafka, Kubernetes
- Pursuing CompTIA Network+ and Security+ — consider auth and security best practices as learning opportunities
