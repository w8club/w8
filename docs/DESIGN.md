# W8 Design Specification (MVP)
_Last updated: 2025-09-04_

---

## 0) Principles
- **Ticket sales first.** Fast purchase, reliable storage, flawless entry.  
- **Opt-in social.** Community features enhance conversions/retention but remain secondary.  
- **Mobile-first.** Expo RN targets iOS/Android; web builds stay lightweight.  
- **Clarity > cleverness.** Fewer steps, plain language, obvious actions.  

---

## 1) Information Architecture

### Mobile App (Expo RN)
**Tabs (bottom):**  
- Home (Hub — pinned tickets + quick actions)  
- My Tickets (Wallet)  
- Community (Attendees list, waves, event chat)  
- Organizer (if role) — Dashboard, Check-in  
- Profile (Settings, Payment methods, Notifications)  

**Stacks:**  
- Home → Ticket Detail → QR  
- My Tickets → Ticket Details → QR (full-screen)  
- Community → Event Chat / Connections  
- Organizer → Events → Create/Edit → Sales → Check-in  
- Profile → Account / Payouts (organizer) / Support  

### Web (Expo Web, lightweight)
- Landing → Event Details → Purchase → Confirmation  
- Wallet view (signed-in) for ticket retrieval/printing  
- Admin/Moderator dashboards via protected routes  

---

## 2) Key Screens & Requirements

### 2.1 Home (Hub)
**Goal:** Quick ticket access + core actions when event volume is low.  

**Layout (top → bottom):**  
- **Pinned Ticket Widget**  
  - Next upcoming ticket (event name, date/time, venue).  
  - CTAs: Show QR, Add to Wallet, Get Directions.  
  - Swipeable if multiple tickets.  
- **Quick Actions (2×2 grid)**  
  - My Tickets, Find Events, Claim Invite/Code, Scan (organizers only).  
- **Recent Activity**  
  - Last order, waitlist position, last message/mention.  
- **Empty/Low Data Modules**  
  - “Got an event link?” paste box.  
  - “No tickets yet” empty state.  
  - “Turn on notifications” card.  
- **Optional Featured Event Teaser**  

**Behavior:**  
- Always shows pinned ticket if one exists.  
- Empty state promotes Claim Invite and Find Events.  
- Organizer role → always shows Scan.  
- Community features remain in **Community tab**.  

**Analytics:**  
- `home_view (has_ticket)`  
- `home_show_qr_click`  
- `home_claim_code_open / submit`  
- `home_find_events_click`  
- `home_scanner_open (organizer)`  

---

### 2.2 Event Details
- Cover, title, date/time, venue (map).  
- Ticket tiers, merch add-ons, about section.  
- “Who’s going” (opt-in).  
- CTA: **Buy Tickets** or **Join Waitlist** (if sold out).  
- Refund policy + secure payment badge.  

### 2.3 Checkout
- One-screen flow (tickets, merch, contact info, Stripe pay).  
- Order summary with fees/tax.  
- Success → Wallet.  
- Retry gracefully on errors.  

### 2.4 Confirmation
- Order ID, ticket count, Add to Wallet, Share, View in Wallet.  

### 2.5 My Tickets (Wallet)
- Upcoming/Past filters.  
- Ticket cards → QR full-screen.  
- High-contrast QR (with brightness boost).  
- Works offline once cached.  

### 2.6 Community
- Attendees list (opt-in).  
- Connections (waves/messages).  
- Event chat (ticket-holders only, pinned notices).  
- Safety: report/block.  

### 2.7 Organizer Dashboard
- Sales snapshot (today, total, sold).  
- Event list w/ Draft/Live/Ended chips.  
- Quick actions: Edit, Sales, Check-in.  

### 2.8 Create/Edit Event
- Basics: name, dates, venue.  
- Ticket types: price, qty, window.  
- Merch items optional.  
- Publish gated by required fields.  

### 2.9 Check-in
- Full-screen QR scanner, torch toggle.  
- Result cards: Valid (green), Used (amber), Invalid (red).  
- Entry counters realtime.  

### 2.10 Admin Dashboard
- KPIs: sales, active events, DAU/MAU.  
- Tables: Events, Transactions, Fraud flags.  
- Actions: Freeze event, refund (via Stripe).  

### 2.11 Moderator Dashboard
- Report queue (severity, type, actions).  
- Event chat mod tools.  
- User history view.  
- Actions: warn, mute, suspend.  

### 2.12 Profile & Settings
- Account info (name, avatar, contact).  
- Notifications toggles.  
- Organizer payouts (Stripe Connect).  
- Legal docs (TOS, Privacy, Guidelines).  

---

## 3) Component Inventory (NativeWind-first)

**Atoms**  
- Button (primary/secondary/ghost)  
- Input (label/help/error)  
- Stepper (qty control)  
- Badge/Chip (status)  
- Avatar (sizes)  
- Divider, Modal, Snackbar  

**Molecules**  
- TicketTierRow  
- MerchAddonRow  
- OrderSummary  
- EventCard  
- StatCard  
- QRDisplay  

**Organisms**  
- CheckoutForm  
- EventEditor  
- ScannerView  
- AttendeesList  
- EventChat  
- ReportsQueue  

---

## 4) States & UX Rules
- **Loading:** skeletons for cards/lists.  
- **Empty:** Home hub = Claim/Find CTAs.  
- **Error:** retry flows.  
- **Disabled:** gated by required fields.  
- **Waitlist:** Join → claim with countdown.  

---

## 5) Microcopy & CTAs
- **Buy Tickets** → **Pay $XX.XX**  
- Confirmation: “You’re in. We’ve added tickets to your Wallet.”  
- Empty Wallet: “No tickets yet. Got an event link?”  
- Waitlist: “Sold out? Join the waitlist.”  
- Scanner: “Admitted. Have a great night.”  

---

## 6) Accessibility & Localization
- Tap targets ≥ 44×44  
- WCAG AA contrast  
- Dynamic text  
- Screen reader labels  
- RTL-ready  
- Strings externalized for i18n  

---

## 7) Visual System (Colors & Typography)

**Colors**  
- Accent Purple: `#A347F5`  
- White: `#FFFFFF`  
- Black: `#000000`  
- Card Gray: `#121212`  
- Elevated: `#1E1E1E`  
- Text Primary: `#EAEAEA`  
- Text Secondary: `#A9A9A9`  
- Text Muted: `#6E6E6E`  
- Success: `#2DBE7E`  
- Warning: `#F5A524`  
- Danger: `#E25555`  

**Typography**  
- Headings: Inter Bold  
- Body: Inter Regular  
- Captions: Inter Medium  
- Numbers: Inter Mono (optional)  

**Components**  
- Buttons: Rounded-xl, purple bg + white text.  
- Cards: Dark gray w/ 16px corners, subtle shadows.  
- Inputs: Black bg, light border, white placeholder.  
- Nav: Active = purple, Inactive = gray.  

**Imagery**  
- High-contrast photos with dark overlays.  
- Purple → indigo gradients for CTAs.  

---

## 8) Forms & Validation
- Inline validation (blur + submit).  
- Phone/email required.  
- Payment errors inline w/ retry.  
- Event editor requires basics.  

---

## 9) Notifications Matrix
- Order paid → Email + Push receipt.  
- Event reminder → Push (24h, 2h).  
- Waitlist invite → Push + Email claim window.  
- Mention → Push (opt-in).  
- Report filed → Silent ack.  

---

## 10) Definition of Done
- **Event Details:** loads <1s cached, buy flow <3s.  
- **Checkout:** validates inputs, success → Wallet.  
- **Wallet:** QR works offline once cached.  
- **Scanner:** <400ms scans, realtime counters.  
- **Home Hub:** pinned ticket visible; QR opens <300ms.  

---

## 11) Analytics
- `home_view (has_ticket)`  
- `home_show_qr_click`  
- `home_claim_code_open / submit`  
- `home_find_events_click`  
- `home_scanner_open (organizer)`  
- `view_event`  
- `start_checkout`  
- `purchase_success`  
- `wallet_open`  
- `scan_success`  
- `waitlist_join / claim`  
- `community_opt_in / wave_sent / chat_post`  

---

## 12) Security & Privacy in UI
- Minimal PII shown; emails/phones masked.  
- “Who’s going” opt-in only, default private.  
- Report/block ≤2 taps.  

---

## 13) Roadmap Hooks (Post-MVP)
- Ticket transfers  
- Discovery feed  
- Referral codes  
- Offline check-in sync  
- Advanced analytics  

---

## 14) Platform Surface Differences

### Desktop Web (Sales-Driven)
- Homepage = conversion-first hero + CTAs  
- Event pages = ticket purchase focused  
- Auth: desktop → organizer onboarding  

### Mobile App (Community-Driven)
- Home hub = pinned ticket + quick actions  
- Wallet = tickets, QR, reminders  
- Organizer tools = dashboard, scanner, quick edits  

---
