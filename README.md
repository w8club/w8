# W8 — MVP Task List

This README serves as the **living backlog** for the W8 MVP.  
Each section can be broken into GitHub issues as needed.  

---

## Phase 0 — Project Setup
- [ ] Initialize monorepo (Expo RN + Supabase functions + shared types).
- [ ] Add **Expo (React Native)** project (iOS/Android/Web).
- [ ] Configure **NativeWind** (Tailwind for RN).
- [ ] Set up Supabase project (Auth, Postgres, Storage, Realtime).
- [ ] Install dependencies: Stripe SDK, Supabase client, React Navigation, Zustand, React Query.
- [ ] Configure GitHub Actions (lint/test/build) + Expo EAS.

---

## Phase 1 — Backend (Supabase + Edge Functions)
- [ ] Define DB schema (users, organizers, events, ticket_types, orders, order_items, admissions, merch_items, waitlist_entries, messages, reports, connections).
- [ ] Write RLS policies for Attendees, Organizers, Moderators, Admins.
- [ ] Implement Edge Functions:
  - [ ] `POST /orders/create` (inventory reserve + PaymentIntent).
  - [ ] `POST /orders/confirm` (Stripe webhook → issue admissions).
  - [ ] `POST /tickets/validate` (QR scan check-in).
  - [ ] `POST /waitlist/claim` (invite → purchase).
- [ ] Configure Stripe webhook + secrets in Supabase.
- [ ] Test transactional flows (oversell prevention, idempotency).

---

## Phase 2 — Frontend (Expo App)

### Home (Hub)
- [ ] Build simplified **Home hub**:
  - [ ] Pinned upcoming ticket (QR, Add to Wallet, Directions).
  - [ ] Quick actions grid (My Tickets, Find Events, Claim Invite/Code, Scan [organizers]).
  - [ ] Recent activity (last order, waitlist status, mentions).
  - [ ] Empty state: “No tickets yet. Paste an event link to claim.”
- [ ] Implement waitlist claim countdown chip if invite active.
- [ ] Offline: cached tickets + QR accessible without network.

### Core Flows
- [ ] **Auth screens** (login/sign-up, Supabase Auth).
- [ ] **Event details**: cover, tiers, merch, about, “who’s going.”
- [ ] **Checkout**: cart, order summary, Stripe pay.
- [ ] **Confirmation screen**: success, wallet link.
- [ ] **Wallet (My Tickets)**: upcoming/past, QR full-screen.
- [ ] **Scanner (Organizer)**: QR scan → entry status → counters.
- [ ] **Organizer dashboard**: events list, sales snapshot, create/edit event.
- [ ] **Profile/settings**: account info, notifications, payouts (Stripe Connect).

### Community Features (Opt-in)
- [ ] **Attendees list** (opt-in, mutuals, filters).
- [ ] **Connections** (waves, messages).
- [ ] **Event chat** (ticket-holders only, pinned organizer notices).
- [ ] **Report/block** flows.

---

## Phase 3 — Web (Expo Web)
- [ ] **Landing page** (sales-driven, “Sell tickets. Build community.”).
- [ ] **Organizer signup/login** funnel.
- [ ] **Event details + purchase flow** (ticket-first, no community).
- [ ] **Wallet view** for ticket retrieval.
- [ ] **Admin/Moderator dashboards** (basic tables).

---

## Phase 4 — Notifications
- [ ] Build notification adapter (notify(userId, type, payload)).
- [ ] Integrate **Email (Resend/SendGrid)**.
- [ ] Add **Push (Expo Notifications/FCM)**.
- [ ] Configure **Waitlist invite → claim timer** push/email.
- [ ] Event reminder (24h/2h before).

---

## Phase 5 — Analytics & Monitoring
- [ ] Add analytics events:
  - `home_view (has_ticket: bool)`
  - `home_show_qr_click`
  - `home_claim_code_open / submit`
  - `home_find_events_click`
  - `home_scanner_open (organizer)`
  - `view_event`
  - `start_checkout`
  - `purchase_success`
  - `wallet_open`
  - `scan_success`
  - `waitlist_join / waitlist_claim`
  - `community_opt_in / wave_sent / chat_post`
- [ ] Integrate Sentry (client + backend error monitoring).
- [ ] Create sales dashboard (Supabase SQL → charts).

---

## Phase 6 — QA & Hardening
- [ ] Test **load handling** for on-sale spikes (5k concurrent).
- [ ] Validate **RLS rules** prevent unauthorized access.
- [ ] Ensure **payment flows <3s confirm** under load.
- [ ] Offline test: wallet ticket availability + QR scanning sync.
- [ ] App Store / Play Store submission review checklist.

---

## Roadmap Hooks (Post-MVP)
- [ ] Ticket transfers.
- [ ] Discovery feed.
- [ ] Referral codes & rewards.
- [ ] Offline check-in sync.
- [ ] Advanced analytics (funnels, demographics, merch performance).

---
