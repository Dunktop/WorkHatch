# WorkHatch: Northern Ireland Planner for Short-Term Tradespeople (Plan v0.2)

## Purpose
A mobile planner for self-employed and short-term tradespeople in Northern Ireland (electricians, labourers and similar). It keeps their schedule, bookings and job records in one place, and is used on site on a phone. An employer marketplace comes later.

## Who it's for
- Version one: workers only, on iPhone and Android.
- Later: employers who post contracts and match with workers.

## Platforms
- **Worker app:** React Native with Expo, one codebase for iPhone and Android.
- **Native pieces:** an iPhone share extension and an Android share target, so a worker can share an email or message straight into WorkHatch.
- **Web:** not in v1. Possible later for employers.
- **Store accounts:** Apple Developer (annual fee) and Google Play Developer (one-off fee). Pilot builds go out through TestFlight and Google Play internal testing.

## Version one scope
Build only what proves workers will keep their schedule in the app.

1. **Calendar:** weekly view by default. Availability, time off and blocked days, plus bookings on top. Overlapping confirmed bookings are blocked.
2. **Self-entered bookings:** the worker adds a job by hand, by share, or by paste. There is no accept step, because no employer is on the app yet.
3. **Job capture:** share from email, or paste or screenshot a WhatsApp message. An LLM extracts date, location, rate and employer into a draft. The worker reviews the extracted fields next to the original text, then confirms. Nothing books automatically.
4. **Recurring jobs:** each occurrence is stored as its own booking, linked by a series ID, so one occurrence or the whole series can be edited.
5. **Offline use:** the calendar and existing bookings work with no signal, then sync when the phone reconnects.
6. **Job records:** each job keeps a rate, a payment status and a note. Cash is marked as paid by the worker, with a "self-reported" flag.

Deferred to v2 or later: Stripe Connect payments, invoices, CIS tracking, employer offers and acceptance, employer accounts, and the connected inbox.

## Booking model
- Timestamps stored as `timestamptz` and shown in Europe/London, including the daylight saving changes.
- Overlap rule: a Postgres exclusion constraint applies only to confirmed bookings, so requested or cancelled jobs don't block the calendar:
  `EXCLUDE USING gist (worker_id WITH =, tstzrange(start_at, end_at) WITH &&) WHERE (status = 'confirmed')`
  This needs the `btree_gist` extension.
- Availability model: weekly rules with date exceptions for time off and blocked days.
- Statuses in v1: `confirmed`, `cancelled`. `requested` is added with employer offers in v2.

## Input channels
- **Share (email):** open the email, share, pick WorkHatch. Works on iPhone through the share extension and on Android through the share target.
- **Paste or screenshot (WhatsApp):** WhatsApp has no official way to read personal chats automatically.
- **Connected inbox (later):** Gmail or Outlook with read access, once users trust the app. Needs OAuth and a privacy review.

## Architecture
- One Spring Boot backend (modular monolith, not microservices).
- PostgreSQL with the `btree_gist` extension.
- Mobile sync: the app stores bookings locally and syncs to the backend, with conflict handling for edits made offline.
- Extraction: an LLM call behind a single service, shared by all input channels. Only the text the worker shares is sent.
- Notifications: push notifications for new job drafts and schedule changes.

## Core entities
- Worker
- Availability rule and availability exception
- Booking (start, end, status, series ID)
- Job (captured draft, with source and extracted fields)
- Employer (v2)
- Payment record (v2; card or cash, self-reported flag)
- Invoice (v2)

## Compliance and data protection
- Forwarded emails and pasted messages are personal data. Before launch, sign a data processing agreement with the LLM provider, set a retention limit on raw captured text, and publish a privacy notice.
- CIS: track deductions and verification status in v2. Don't calculate deductions until an accountant has reviewed the rules for this app.
- Invoices (v2): check numbering and VAT threshold rules before building them.

## Open questions
- Confirm the Expo share extension approach on iPhone before committing to the milestone.
- Pricing and who pays: worker, employer or both.
- How much extracted data needs correction before workers trust the drafts.
- Name clearance: "WorkHatch" sits near WORKHAWK, a UK trademark application for tradespeople's software, and HATCH WORKS LTD, a registered company. Get a trade mark clearance before public launch.

## Suggested next steps
1. Set up the Expo project and the Spring Boot backend, with the booking table and exclusion constraint.
2. Build the weekly calendar, availability rules and manual booking entry, with offline storage.
3. Add the share extension and the paste flow, with the draft review screen.
4. Test with a small group of real tradespeople on iPhone and Android through TestFlight and Google Play internal testing.
5. Add Stripe Connect, invoices and CIS in v2, after the calendar is in regular use.
