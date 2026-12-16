# Trades Planner: Northern Ireland Contract Portal (Plan v0.1)

## Purpose
A planner for self-employed and short-term tradespeople in Northern Ireland (electricians, labourers and similar). It keeps their availability, bookings and pay in one place. An employer marketplace comes later.

## Who it's for
- Version one: workers only.
- Later: employers who post contracts and match with workers.

## Core features (version one)
1. **Calendar**: availability, time off and blocked days, plus confirmed bookings on top. Double booking is blocked.
2. **Booking flow**: employer offers a job, worker accepts or declines. Accepted jobs land on the calendar. Statuses: requested, confirmed, cancelled.
3. **Recurring jobs**: stored as separate bookings, so overlap checks stay simple.
4. **Job capture**: the worker forwards an email or shares/pastes a WhatsApp message. An LLM extracts date, location, rate and employer into a draft. The worker taps to confirm. Nothing books automatically.
5. **Payments**: card payments through Stripe Connect, so the app never holds money directly.
6. **Cash**: the worker or employer marks a job as paid in cash. Single-tap confirm, flagged as self-reported.
7. **Invoices and tax**: auto-generated invoices, with CIS deductions tracked for construction work.

## Input channels
- **Share sheet** (primary for email): open the email, tap share, pick the app. No address to remember.
- **Paste or screenshot** (primary for WhatsApp): WhatsApp has no official way to read personal chats automatically.
- **Connected inbox** (later): Gmail or Outlook with read access, once users trust the app. Needs OAuth and privacy review.

## Architecture
- One Spring Boot backend (modular monolith, not microservices).
- PostgreSQL. Booking overlap enforced with a database constraint (exclusion constraint on time ranges), not just application code.
- Front end: React Native or a web app.
- Extraction: an LLM call behind a single service, shared by all input channels.
- Payments: Stripe Connect.

## Core entities
- Worker
- Employer
- Job (offer)
- Booking (start, end, status, recurrence expanded into rows)
- Availability (includes time off and blocked days)
- Payment record (card or cash, self-reported flag)
- Invoice

## Open questions
- Confirm CIS rules for the first version (contractor deductions, verification).
- Pricing and who pays: worker, employer or both.
- How much of the draft extraction needs manual correction before we trust it.
- Data protection for forwarded emails and pasted messages (UK GDPR).

## Suggested next steps
1. Define the data model and the booking overlap constraint.
2. Build the calendar and manual job entry.
3. Add share and paste extraction with the confirm step.
4. Add Stripe Connect and invoices.
5. Test with a handful of real tradespeople before adding employers.
