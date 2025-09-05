# W8 Architecture Specification (MVP)
_Last updated: 2025-09-04_

## Scope
Defines the MVP architecture for W8 using a single **Expo + React Native** codebase and a **Supabase-backed** serverless stack (**Auth, Postgres, Storage, Realtime, Edge Functions**). **Stripe** handles payments. The design prioritizes speed-to-market with a clean path to an optional future **Node/TypeScript** service.

**Design note:**  
- **Mobile app:** attendee-first, **lean Home hub** (pinned ticket + quick actions) for fast ticket access.  
- **Web:** **sales-focused homepage** (Seatfun-inspired) to drive organizer signup and attendee purchases.

---

## 1) System Context & Components

### Client (Single codebase: Expo RN → iOS / Android / Web)
- **Mobile App (attendee-first):**
  - Home hub (pinned next ticket, quick actions: My Tickets / Find Events / Claim Code / Scan if organizer)
  - Wallet (QR), Event details & checkout, Community (opt-in)
  - Organizer: dashboard, sales snapshot, check-in (QR scanner)
- **Web (sales-focused):**
  - Conversion-first homepage (hero + CTAs: Organizer Signup / Find Events)
  - Event page → Checkout optimized for purchases
  - Community features are app-exclusive (keeps web clean and conversion-oriented)

### Platform Services
- **Supabase Auth** — email/OAuth; JWT with role claims (attendee/organizer/collab/mod/admin)
- **Postgres (Supabase)** — SoT for users, events, tickets, orders, admissions, merch, waitlist, messages, reports
- **Row Level Security (RLS)** — least-privilege, deny-by-default
- **Edge Functions (Supabase)** — server-side logic (orders, issue tickets, validate tickets, waitlist claim)
- **Stripe** — payments (PaymentIntents, webhooks), refunds, payouts
- **Notifications** — adapter pattern (Email: Resend/SendGrid; Push: Expo; SMS: Twilio)
- **Realtime** — sales counters, check-in dashboards, event chats (ticket-holders only)
- **Storage/CDN** — Supabase Storage for event images, QR assets, merch photos

### Context Diagram (reference)
```mermaid
flowchart LR
  subgraph Client[Expo App (iOS/Android/Web)]
    H[Home Hub] --- W[Wallet/QR]
    O[Organizer Tools] --- C[Community (opt-in)]
  end

  Client -->|supabase-js| Auth[(Supabase Auth)]
  Client -->|supabase-js| DB[(Postgres + RLS)]
  Client -->|HTTP| Edge[Supabase Edge Functions]
  Edge --> DB
  Edge --> Stripe[(Stripe)]
  Stripe -->|Webhook| Edge
  Client -->|WS| RT[Supabase Realtime]
  Client --> Storage[(Supabase Storage)]
  Edge --> Notify[Notifications Adapter]
  Notify --> Email[Resend/SendGrid]
  Notify --> Push[Expo/FCM]
  Notify --> SMS[Twilio]
