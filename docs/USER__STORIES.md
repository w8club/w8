# W8 User Stories (MVP)
_Last updated: 2025-09-04_

---

## Organizer Stories

### Ticket Creation & Sales
**Story:**  
As an **organizer**, I want to create tickets with customizable tiers, so that I can sell them directly to attendees.  

**Acceptance Criteria:**  
- Organizer can set ticket name, price, quantity, and sales window.  
- System generates purchasable tickets tied to the event.  

---

### Event Management
**Story:**  
As an **organizer**, I want to manage all my events in one dashboard, so that I can track sales, attendees, and merch in real time.  

**Acceptance Criteria:**  
- Organizer can view event list with status (draft/live/ended).  
- Sales snapshot and attendee lists available.  

---

### Merch Integration
**Story:**  
As an **organizer**, I want to offer merch tied to events, so that I can generate additional revenue streams.  

**Acceptance Criteria:**  
- Merch can be attached to event.  
- Displayed during attendee purchase flow.  
- Linked to order history.  

---

### Ticket Validation
**Story:**  
As an **organizer**, I want to scan attendee tickets at the event, so that I can confirm entry securely.  

**Acceptance Criteria:**  
- QR/barcode scanner validates ticket as valid/used/invalid.  
- Entry logged in system.  

---

## Attendee Stories

### Ticket Purchase & Storage
**Story:**  
As an **attendee**, I want to buy tickets in the app, so that I can easily store and access them later.  

**Acceptance Criteria:**  
- Purchase flow completes via Stripe.  
- Ticket appears in app wallet immediately.  

---

### Event Reminders
**Story:**  
As an **attendee**, I want to receive reminders about events I bought tickets for, so that I don’t miss them.  

**Acceptance Criteria:**  
- Push/email/SMS reminder sent 24h and 2h before event.  

---

### Community Interaction
**Story:**  
As an **attendee**, I want to see who else is attending an event, so that I feel more connected to the community.  

**Acceptance Criteria:**  
- App displays “I’m Going” list (privacy-controlled).  
- Attendee can opt in/out.  

---

### Merch Preorder
**Story:**  
As an **attendee**, I want to preorder merch when buying tickets, so that I can secure limited items.  

**Acceptance Criteria:**  
- Merch appears as add-on during purchase.  
- Order tied to attendee profile.  

---

### Waitlist (Secondary)
**Story:**  
As an **attendee**, I want to join a waitlist when tickets are sold out, so that I still have a chance to attend.  

**Acceptance Criteria:**  
- Attendee joins waitlist and sees position.  
- Notification sent if tickets released.  
- Claim window enforced before passing to next person.  

---

## Admin Stories

### Platform Oversight
**Story:**  
As an **admin**, I want to monitor events and ticket sales, so that I can ensure compliance and prevent fraud.  

**Acceptance Criteria:**  
- Admin dashboard shows active events, transactions, and flagged activity.  
- Admin can freeze events, block suspicious accounts, or trigger refunds.  

---

### Role Management
**Story:**  
As an **admin**, I want to assign roles and permissions, so that collaborators only access what they need.  

**Acceptance Criteria:**  
- Admin can set roles (Organizer, Collaborator, Attendee).  
- Role permissions enforced on backend.  

---

## Moderator Stories

### Report Handling
**Story:**  
As a **moderator**, I want to process attendee reports, so that I can keep the community safe.  

**Acceptance Criteria:**  
- Reports visible in queue by severity and type.  
- Moderator can warn, mute, suspend, or escalate.  

---

### Community Moderation
**Story:**  
As a **moderator**, I want to monitor event chats and feeds, so that I can remove inappropriate content.  

**Acceptance Criteria:**  
- Moderator can delete posts or comments.  
- Moderator can remove disruptive users from event chats.  

---

## Summary
- **Organizers = supply** (create/sell/manage events).  
- **Attendees = demand** (buy/join/engage).  
- **Admins = oversight** (compliance, fraud, roles).  
- **Moderators = community trust & safety**.  

This document captures MVP-level user stories with acceptance criteria, providing the base for GitHub issues and sprint planning.

---
