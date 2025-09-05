# W8 Product Requirements Document (PRD)
_Last updated: 2025-09-04_

---

## 1. Overview
**Product Name:** W8

---

## 2. Purpose & Background
**What problem does this product solve?**

W8 is a **ticketing-first platform** that streamlines how events are sold, distributed, and experienced.  
Our foundation is ticket sales, with waitlist/RSVP and community features integrated to maximize engagement and reduce lost revenue.  

- **For organizers/venues:** W8 offers a frictionless way to sell tickets, manage demand with waitlist tools, and open new revenue streams through in-platform merch and product sales tied directly to events.  
- **For attendees:** W8 acts as a companion app where tickets are stored digitally, RSVPs are tracked, and updates are delivered. Users can also buy or preorder merch and products directly from artists or organizers, creating a one-stop ecosystem around the event experience.  

By centering ticket sales and layering on demand capture, community, and commerce, W8 removes fragmentation between ticketing, fan engagement, and merch fulfillment.

---

## 3. Target Users
### Organizers / Hosts / Venues
- Independent creators, promoters, and event hosts who need a streamlined way to sell tickets and monetize events.  
- Small- to mid-sized venues and collectives looking for a modern ticketing system.  
- Larger organizers who want waitlist, merch, and preorder tools layered on top of ticketing.  

### Attendees / Fans
- Eventgoers who want a seamless experience: buying tickets, joining waitlists, and storing passes in one place.  
- Fans who want to preorder or buy exclusive merch/products tied to events.  
- Users who value lightweight community interaction before, during, and after events.  

### Collaborators (Secondary Users)
- Team members or partners who help organizers manage events (co-hosts, marketers, merch managers).  

### Admin (Platform Staff)
- Internal W8 staff for platform configuration, compliance, fraud prevention, and escalations.  

---

## 4. Goals & Non-Goals

### Primary Goals
- **Ticketing-first platform** – Reliable, frictionless system for selling, storing, and validating tickets.  
- **Integrated waitlist/RSVP** – Manage oversubscription, capture demand, release tickets fairly.  
- **Companion app** – Digital wallet for tickets, notifications, community touchpoints.  
- **Merch & product sales** – Preorder/buy merch tied directly to events.  
- **Organizer management tools** – Dashboard for events, ticket tiers, merch, waitlists.  
- **Community engagement** – Opt-in features (badges, chat, reminders) to support ticket sales.  

### Secondary Goals
- Upsell flows (VIP upgrades, bundles, timed discounts).  
- Merch & product preorders alongside tickets.  
- Organizer analytics & insights.  
- Team collaboration with role-based access.  
- Integrations: Stripe, Apple/Google Wallet, Zapier, marketing tools.  

### Non-Goals (Out of Scope)
- Replacing Instagram/Discord/TikTok.  
- RSVP/waitlist-only platform (always secondary).  
- Full venue management (payroll, POS, staffing).  
- Standalone merch platform.  
- General-purpose e-commerce.  
- Banking/fintech beyond ticketing transactions.  
- Live streaming or hybrid event features (MVP).  

---

## 5. User Roles
- **Attendee / Fan:** Buy/store tickets, RSVP, merch, notifications, community opt-in.  
- **Organizer / Host:** Create events, sell tickets, manage merch, analytics, communications.  
- **Collaborator / Team Member:** Invited role with limited permissions (promoter, merch manager).  
- **Admin (Platform):** Fraud prevention, compliance, support.  
- **Moderator (Community):** Handle reports, monitor chats, enforce safety.  

---

## 6. Features & Requirements

### MVP Features
**Ticket Sales Core**
- Organizers create/manage tickets.  
- Attendee app for buying, storing, validating tickets.  
- Organizer dashboard for events, tiers, merch.  
- Integrated payments (Stripe).  
- QR/barcode scanning.  

**Community Layer**
- “I’m Going” badges, see who’s attending (opt-in).  
- Event chat/threads.  
- Friend/follow system.  
- Notifications/reminders (push/email/SMS).  

**Merch & Add-ons**
- Merch/product preorder tied to events.  
- Profiles store ticket/merch history.  

**Waitlist/RSVP (Secondary)**
- Activates when events sell out.  
- Supports claim windows.  

**Role Management**
- Role-based permissions for Organizer, Collaborator, Admin.  

### Future Features
- Advanced analytics.  
- Referral/reward system.  
- Tiered VIP/waitlist perks.  
- Offline mode for check-in.  
- Discovery feed (recommended events).  
- Dynamic pricing, bundles.  

### Non-Functional Requirements
- **Performance:** Ticket purchase & confirmation <3s.  
- **Scalability:** Handle thousands of concurrent sales.  
- **Availability:** 99.9% uptime target.  
- **Security:** PCI compliance, encrypted PII, JWT auth, fraud prevention.  
- **Portability:** iOS/Android/Web.  
- **Maintainability:** Modular, extensible.  

---

## 7. User Stories

### Organizer
- **Ticket Creation:**  
  *As an organizer, I want to create tickets with customizable tiers so I can sell them directly.*  
  **Acceptance:** Name, price, qty, window → purchasable tickets.  

- **Event Management:**  
  *As an organizer, I want a dashboard for all events so I can track sales and attendees.*  

- **Merch Integration:**  
  *As an organizer, I want to sell merch tied to events so I can increase revenue.*  

- **Ticket Validation:**  
  *As an organizer, I want to scan tickets at entry so I can confirm attendance.*  

### Attendee
- **Purchase & Storage:**  
  *As an attendee, I want to buy tickets in-app so I can store and access them later.*  

- **Reminders:**  
  *As an attendee, I want event reminders so I don’t miss shows.*  

- **Community Interaction:**  
  *As an attendee, I want to see who’s going so I feel connected.*  

- **Merch Preorder:**  
  *As an attendee, I want to preorder merch when buying tickets so I don’t miss limited items.*  

- **Waitlist:**  
  *As an attendee, I want to join waitlists for sold-out events so I still have a chance to attend.*  

### Admin
- **Oversight:**  
  *As an admin, I want to monitor events & sales so I can ensure compliance.*  

- **Role Management:**  
  *As an admin, I want to assign roles so collaborators only access what they need.*  

---

## 8. User Flows

**Organizer**  
- Event Creation → Ticket Setup → Publish.  
- Check-in Flow → Scan QR → Admit attendee.  
- Sales Tracking → Dashboard (tickets, merch, revenue).  

**Attendee**  
- Purchase Ticket → Wallet → QR Entry.  
- Merch Preorder → Added to profile/order.  
- Community Flow → Opt-in → Attendees list → Waves → Chat.  
- Waitlist → Join → Claim → Purchase.  

**Admin**  
- Dashboard → Stats, flagged events, suspicious activity.  
- Permissions → Assign organizer/collaborator roles.  

**Moderator**  
- Reports → Queue → Warn/mute/ban.  
- Event chat moderation.  
- User history review.  

---

## 9. Success Metrics

### Primary (MVP)
- Gross Ticket Sales  
- Tickets Sold per Event  
- Time-to-Sellout  
- Conversion Rate  

### Secondary
- Merch & Product Sales  
- Waitlist Conversions  
- Repeat Purchase Rate  

### Community (Retention Support)
- Opt-in Rate (“I’m Going”)  
- Connection activity (waves, chats)  
- Event chat participation  

### Platform Health
- DAU/MAU  
- Organizer Retention  
- Uptime (99.9%)  

---

## 10. Assumptions & Dependencies

**Frontend**  
- Expo + React Native (iOS/Android/Web via react-native-web)  
- React Navigation, Zustand, React Query, React Hook Form  
- NativeWind (UI) + optional React Native Paper  
- Expo Barcode Scanner  
- Expo Notifications  

**Backend**  
- Node.js + TypeScript (Express or NestJS)  
- Prisma ORM  
- PostgreSQL (Supabase/Neon)  
- Supabase Auth (JWT/RBAC)  
- REST APIs (MVP); tRPC possible later  

**Integrations**  
- Stripe (payments, payouts, refunds)  
- Resend/SendGrid (email)  
- Twilio (SMS)  
- Expo/FCM (push)  
- Apple/Google Wallet (tickets)  

**Infra/DevOps**  
- Expo EAS (mobile)  
- Vercel/Netlify (web)  
- Render/Fly.io (backend)  
- Supabase Storage or S3/Cloudflare R2  
- GitHub Actions (CI/CD)  
- Sentry, Datadog/Logtail  

**Non-Functional Targets**  
- Purchase confirm <3s  
- 99.9% uptime  
- PCI compliance  
- Encrypted PII, idempotent orders, fraud checks  

---

## 11. Risks & Mitigations

**Technical**  
- High on-sale traffic → Load test, Supabase pooling, Stripe PaymentIntent.  
- Overselling tickets → Transactional DB ops, unique constraints, queues.  
- Payment failures/fraud → Stripe 3D Secure, fraud scoring, idempotency keys.  
- RN Web performance → Use Expo for mobile, keep web flows lightweight, plan future Next.js if needed.  

**Business**  
- Slow organizer adoption → Target niche communities, competitive fees.  
- User resistance to new app → Seamless web purchase, app optional-but-better.  
- Underused merch → Bundle with tickets, promote exclusives.  

**Community**  
- Toxic chat behavior → Moderator tools, block/report.  
- Privacy concerns → Opt-in social features only, defaults private.  

**Operational**  
- Small dev team bandwidth → Focus MVP on ticket sales + Stripe first.  
- App store delays → Web fallback for tickets/purchases.  

---
