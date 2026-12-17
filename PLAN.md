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
- Availability model: date-based. Each day is marked free, busy or off, with optional times. Booked days show as busy automatically, so the worker only marks the rest.
- Shortcuts on top of the date view: copy last week, or a repeating rota pattern (for example, early one week and late the next). Weekends are treated like any other day.
- Clock in and clock out can also fill in a day's times on the calendar.
- Statuses in v1: `offered`, `confirmed`, `cancelled`. Only `confirmed` blocks the calendar. The v2 employer request status is still to be named, so it doesn't clash with `offered`.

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
- Employer (worker-entered contact in v1; claimable account in v2)
- Assignment (job to worker, one row per worker per job: offer status, accepted date, rate, planned days and hours)
- Actual hours record (worker-entered, basis of the invoice; v2)
- Payment record (v2; card or cash, self-reported flag)
- Invoice (v2)

## Worker data model
Decided:
- A worker can hold more than one trade. Trades are their own list, and each worker links to as many as they like (for example, electrician and labourer).
- Pay rate belongs to the booking, not the worker profile, because rates differ between jobs. The employer or worker sets it when the job is assigned.
- Credentials (cards and tickets) can be uploaded to the worker's profile. They are private by default and are never visible without permission.
- Sharing is per employer, not per job. A worker shares specific documents with an employer once, and that covers all jobs with them.
- A worker can revoke an employer's access at any time.
- A sharing record links one worker, one employer and the specific documents, and stores consent.

Proposed, to confirm:
- Each credential has an expiry date, so the app can prompt the worker before a ticket runs out.
- Uploaded documents are encrypted at rest and covered by the privacy notice.
- A job holds the site address, a contact person and a notes field (for example, parking or what to bring).

## Booking and job entry
Decided:
- **Booking fields:** worker, start, end, status, rate, rate basis, source, series ID, and the original text where the job came from a message.
- **Status:** a dropdown with three values: offered, confirmed, cancelled. Only confirmed bookings block the calendar.
- **Rate:** a money field that accepts numbers only, with the £ sign shown. Stored as whole pence so there is no rounding error.
- **Rate basis:** a dropdown beside the rate with three options: per hour, per day, or fixed price for the whole job.
- **Source:** manual entry, pasted message, shared email. Employer offer is added in v2.
- **Original text:** the pasted or shared message stays attached to the booking underneath the fields, so the worker can always check what the app read.

Autofill from pasted or shared text:
- The app fills in whatever it can find: dates, times, address, contact and rate.
- Any field it is unsure about is highlighted for the worker to check.
- The worker fills the gaps, checks the original text, and confirms. Nothing books without that confirmation.

## Employers and assignments
Decided:
- **Workers don't need an employer.** Every record can be created by the worker alone: bookings, jobs, rates, and employer contacts. An employer is optional, and nothing in v1 requires one to be on the app.
- **Employer record:** in v1, the worker can add an employer as a contact (name, type, contact details, notes). In v2, the employer can claim that record and manage their own account. Jobs and bookings the worker created earlier are then linked to the employer's real account.
- **One employer, many jobs:** an employer has many jobs (one to many).
- **Jobs and workers:** a job can have many workers, and a worker can be on many jobs (many to many).
- **Assignment record:** between a job and a worker sits an assignment, with one row per worker per job. It holds the offer status, the accepted date, and that worker's rate, since two workers on the same job can be paid differently.
- **Booking from assignment:** when an assignment is accepted, it creates the booking on the worker's calendar.
- **Visibility:** an employer only sees what the worker has chosen to share with them.

Proposed, to confirm:
- An employer account can have several people on it, such as a site manager and an office admin (v2).
- A verified flag on employers, which Checkatrade's approach suggests (v2).
- A light-touch option for one-off employers, such as a householder with a single job. They can add a job and pay without setting up a full company profile, and they stay on the app as a small user rather than a full employer account.
- **Guest employer route (proposed):** the worker starts it by sending the guest a link. The guest confirms the job and pays by card. The only details needed are a name, email and payment method. No profile is created. The card stays on file, so the seven-day payment rule still applies.

## Jobs, assignments and hours (v2)
Decided:
- **Two sides, one job:** the employer's job holds what the employer needs: site, trade, date window, workers needed, default rate and rate type. Each worker's assignment holds what that worker is doing: their own days, hours and rate.
- **Different terms per worker:** an assignment overrides the job's default rate and hours. Two workers on the same five-day contract can have different days, hours and rates.
- **Worker's booking points back:** the worker's booking is their own record and links to the assignment, if there is one.
- **Planned and actual hours:** the booking holds planned hours. A separate actual-hours record is pre-filled from the planned hours, so a worker expected to work 10 hours a day sees 10 as the default. The worker changes it only if the day differed. The worker's invoice is built from actual hours.
- **Employer sees both:** planned hours sit next to invoiced hours, so any difference is visible.
- **The worker invoices:** an invoice goes from the worker to the employer as a request to approve.
- **Auto-approve:** if the employer doesn't respond within the window, the invoice is approved automatically.
- **Responsibility on the employer side:** the employer gets reminders during the window, so checking is their job, not something the app assumes.
- **Hours flag:** any day over 12 hours is flagged and needs employer approval before payment.
- **Optional clock in and clock out:** a worker can use it for any job, but it isn't required. Tapping clock in and clock out fills in the actual hours, so the invoice builds from them. Manual hours stay the default.
- **Works offline:** clock times are stored on the phone and synced later, since sites often have poor signal.
- **No location tracking:** the clock records times only, not where the worker is.
- **One-tap day entry:** the default hours for a day come from the booked job (for example, 8 or 10 hours). For a normal day, the worker confirms with one tap.
- **Adjusting:** if the day was different, plus and minus buttons move the hours in half-hour steps, so no typing is needed. The same works when the worker taps a day on the calendar.
- **End-of-day notification:** the worker gets a notification to confirm the day's hours.
- **Unconfirmed days:** if the worker doesn't confirm, the planned hours are confirmed automatically. The 12-hour flag still applies.

Proposed, to confirm:
- The worker picks the notification time, since finish times vary on site.

Proposed, to confirm:
- The approval window is seven days from invoice to automatic payment (replacing the earlier five working days). The employer's payment method is on file before they can post a job. They can decline an invoice with a reason, and a declined invoice goes to a dispute step, so one tap can't wipe out a worker's pay. This needs a solicitor's review (see Compliance).
- A second flag for any assignment more than 10% over its planned hours.
- Both flag numbers are settings, so they can be tuned after the first users.
- Auto-approve is agreed when the employer joins, not assumed.
- Job fields: title, trade, description, site address, start and end dates, workers needed, daily start and finish time, default rate and rate type, site contact, notes, and status (draft, open, filled, cancelled).

## Guest invoice and payment (v2)
Decided:
- **Covers all self-employed trades:** the flow works for any trade, such as a mechanic, plumber or electrician, not only building work.
- **Two screens:** first the itemised invoice (job, hours, rate and total), so the guest sees what they are paying for. Then a payment screen that takes the card through Stripe.
- **Small jobs:** below £300, the guest pays on the invoice at the end of the job. No money is held, and the seven-day rule doesn't apply because payment is immediate.
- **Larger jobs:** at £300 or more, Stripe authorises the card when the job is booked. This reserves the amount without taking it. The money is captured when the work is approved, or automatically after seven days if the guest doesn't respond.
- **Threshold is a setting:** the £300 cut-off can be changed once real jobs come in.

Notes for the build:
- Card authorisations expire, so a long job may need a fresh authorisation before the money is captured.

Open, not yet decided:
- **Card fees:** someone has to cover the cost of card payments. This needs deciding alongside the £5 price.
- **Disputes:** who decides when a worker and a guest disagree, and how long each side has to add notes.
- **Guest cap:** whether guest jobs have a maximum amount, since the app knows less about guests than about full employers.
- **Legal review:** the terms and the automatic payment rules need a solicitor's check before launch (see Compliance).

## Employer calendar (v2)
Decided:
- **Month view:** each job is a bar that spans its dates.
- **Stacking:** overlapping jobs sit in separate rows, one above the other.
- **Day view:** tapping a day lists that day's jobs, with the workers on each and whether each has confirmed or not yet answered.
- **Status colour:** bars and assignments are coloured by status, so a gap in cover stands out.
- **Cover count:** each job bar shows how many workers are filled out of how many are needed. This needs a "workers needed" field on the job.

## Compliance and data protection
- Forwarded emails and pasted messages are personal data. Before launch, sign a data processing agreement with the LLM provider, set a retention limit on raw captured text, and publish a privacy notice.
- CIS: track deductions and verification status in v2. Don't calculate deductions until an accountant has reviewed the rules for this app.
- Invoices (v2): check numbering and VAT threshold rules before building them.
- Automatic payment (v2): a solicitor should review the terms employers agree to at sign-up, the decline and dispute process, and consumer protection rules, before any employer's payment method is charged. The aim is to avoid any suggestion that the app takes money unfairly.

## Market research
- **WorkHawk (UK trademark application):** invoicing, quoting, expense tracking and business administration for self-employed tradespeople. Overlaps with our v2 invoicing, not with the calendar or job capture. A name conflict risk as well as a competitor.
- **WorkHive (UK trademark application):** broad business software, including scheduling and workforce management software. Not trades-specific, but it sits in the same space as the calendar.
- **QuickBooks:** strong for invoicing, payroll and CIS, but the self-employed plan is limited, lower tiers lack recurring invoices, and bank imports can be unreliable. Our v2 plan could export to QuickBooks rather than rebuild accounting features.
- **Indeed:** the largest pool of candidates and quick to post to, but reviewers report floods of underqualified applicants, budgets that run out quickly and scam risk. Lesson for our employer marketplace: verified workers matter more than volume.
- **Generic calendars:** free and familiar, but they don't capture jobs from emails or WhatsApp messages or prevent double bookings across sources.

**Our edge:** job capture from shared emails and messages, booking conflict checks, and offline use on site, built around how trades work.

**Similar apps in Northern Ireland (search, December 2026):** no app built for Northern Ireland tradespeople came up in two searches. The closest tools are UK-wide or UK and Ireland products:
- **Tradify (UK and Ireland):** job scheduling with Google Calendar sync, double-booking avoidance and invoicing. One 2026 comparison cites £34 per user per month. This is a third-party figure, not checked on the vendor's site.
- **JayJob (UK):** scheduling and Google Calendar integration for sole traders and small trade businesses, including electricians.
- **SoloDesks (UK):** quoting, invoicing and job scheduling for solo tradespeople.
- **Daywork Sheet (UK):** job sheets and invoices, with CIS calculations for self-employed tradespeople. Overlaps with our v2 CIS work.
- **Checkatrade (UK):** a directory of verified local tradespeople. Closer to our v2 employer marketplace than to the worker planner, but it shows verification sells.

None of these pages mention capturing jobs from shared emails or WhatsApp messages. That matches our edge, but it comes from search results, not a full feature check of each app.

**To do:** check each app's features and current prices on its own site, and check for Northern Ireland-based trades apps that search may have missed.

**Feedback from an existing user (December 2026):**
- Some apps they've used let the employer send jobs straight to the phone. Currently they get a PDF each day, sent to them by the employer.
- A strong market is subcontractors who want reliable work with guaranteed payment, and employers who want subbies they can trust to do good work, not just turn up for pay day.
- They suggest a visible reliability rating on each worker, so employers can see who is dependable.

What this means for the plan:
- Employer-sent offers replace the daily PDF. This belongs with employer accounts in v2 (see Employers and assignments).
- A reliability rating needs clear rules, such as completed jobs, turn-up and feedback from employers, so it can't be gamed or used unfairly. Proposed for v2 or v3.
- Guaranteed payment isn't decided. Promising it would mean holding or guaranteeing money, which needs a payments and legal check before any claim is made.

## Ethos and pricing model (proposed, to test)
**Ethos:** the self-employed person needs to succeed first. WorkHatch succeeds second. Design and pricing decisions are judged against this. If a choice helps us at the worker's expense, it doesn't go in.

**Pricing model:**
- **Subscription is the base:** free for testers, about £5 a month at rollout, rising toward £10 later.
- **Percentage on card payments, on top of the subscription:** none on jobs under £300. On jobs of £300 or more, about 1%, capped at about £25 per job. This is a bonus, not the main income.
- **Cash jobs** carry no percentage, since nothing passes through the app.
- **Keep the total light:** the aim is no more than about 2% on top of Stripe's own card fees, which are charged separately. Check current Stripe rates on its site before setting the figures.
- **Test before fixing:** the percentage and cap are tested with the survey (question 16) and with the first users, before anything is locked in.

## Competitor lessons and pricing
What to take from the apps above, and where we can compete. Features and prices come from search results and need checking on each site.

**Features to match (table stakes):**
- Calendar sync and a clear weekly schedule, which Tradify and JayJob both offer. Our calendar must work offline on the phone, not only in a browser.
- Double-booking prevention. We already plan a database rule for confirmed bookings.

**Weaknesses to avoid:**
- Expensive plans for solo workers. The one price we have (£34 per user per month) is more than many self-employed tradespeople will pay for a planner.
- Invoicing and CIS depth that adds cost and complexity before the core schedule is working. Defer these to v2 and connect to accounting tools rather than rebuild them.
- Job entry that means typing everything in. Our share and paste capture is the main reason to choose us.

**Where we can differ:**
- Focus on the worker taking jobs. Most of the apps above are built for business owners, with quoting, invoicing and customer records. We keep the worker's view simple.
- Capture jobs from shared emails and WhatsApp messages. The apps above don't mention it, so this leads the pitch and the free test.
- Offline use on site, built for trades rather than general business admin.
- Verified credentials later, borrowing the verification idea from Checkatrade for the v2 marketplace.

**Pricing (proposed):**
- **Testers:** free for the basic users now and for the 20-worker pilot.
- **Initial rollout:** about £5 per month for the base plan, which covers the calendar, manual booking and job capture. This is well under the competitor price above.
- **Later:** raise toward about £10 per month as offline sync, credentials and more capture features are in use. Early users keep their rate (grandfathering), to be decided before launch.
- **Pricing per worker:** one plan per worker, not per seat.
- **Check before fixing a price:** the cost of each LLM extraction, which rises with use, and the Apple and Google store commission, both of which come out of a £5 plan.

## Funding
Parked for now. Work resumes once more of the application is built. Queen's (QUest) waits on a personal contact whose partner works there, and Ulster Enterprise Hub waits because its funding isn't open at present.

Ranked by when each option is realistic. Amounts and rules to be checked on each official site before applying.
1. **Prince's Trust Explore Enterprise Course (free, now):** up to seven online sessions covering business plans and cashflow, for people aged 18 to 30. Completing it unlocks a Test My Business Idea grant of up to £500. Confirm with the Ulster contact that it runs the same way in Northern Ireland. The founder reports it does; I haven't verified this.
2. **Techstart Proof of Concept Grant (next round likely spring 2027, unconfirmed):** non-dilutive grant for prototype development, market research and market validation. Open to sole traders, partnerships and limited companies based in Northern Ireland. The Concept Grant amount is listed as £10,000 or £15,000 depending on source, and the Concept Plus grant as up to £30,000 to £35,000, so check the current figures with Techstart. It's competitive, with a pitch session for eligible applicants.
3. **Start Up Loan (available now):** a personal, unsecured loan of £500 to £25,000 for the business, with mentoring included. Borrow only the lean amount. The rate needs confirming: sources give 6% and 7.5%. The Prince's Trust loans come through the same scheme, so check whether you can use both.
4. **QUest (Queen's University):** up to £10,000 for teams with a current Queen's student or a graduate from the last five years. A 2019 co-founder probably falls outside that window, so confirm with QUBIS (email drafted).
5. **Santander X UK Awards, University category (target 2027):** equity-free prize of up to £20,000. Needs a team of two or more, a working prototype, and one member who graduated in the last five years (the founder's 2023 MSc qualifies). The 2026 round is closed; the 2027 round is unconfirmed.
6. **INVENT (Catalyst, Northern Ireland; 2027 dates unconfirmed):** a share of a prize fund that was £55,000 in past editions, with £5,000 per category winner and £20,000 for the overall winner. Needs only a basic prototype and a Northern Ireland-based founder team with no more than five paid employees (2024 terms). Past openings have ranged from February to May, so treat it as a second application alongside Santander X.
7. **Business Innovation Grant (Invest NI):** up to £20,000. Closed for 2026; watch for the next round.
8. **Bank business loan:** last, since banks usually want trading history and often security.

## Timeline to the Santander X application (target: late March 2027, unconfirmed)
Working back from last year's stage 1 window opening in late March. The build is compressed, so the pilot waits until after the application.
- **January:** backend, data model and calendar. Overlap rule in place. Run the Prince's Trust course alongside, to build the business plan and cashflow forecast.
- **February:** mobile app, including offline calendar use.
- **Early March:** paste-based job capture, with a demo the two existing users can try.
- **Late March:** apply, if the window opens. Check the Santander X site in the new year.
- **After applying:** share extension on iPhone and Android, then the 20-worker pilot through TestFlight and Google Play internal testing.

Needs a co-founder on the team before the application.

## Customer job requests (proposed, v2)
Source: a mechanic the founder spoke with, who asked for this. Not yet tested with other users.
- **Request form:** a customer fills in a form describing what they need, before any booking exists.
- **Inquiry step:** the request sits between a customer's enquiry and the booking. Nothing is booked until the worker accepts.
- **Worker's reply:** the worker adds a timeframe and an estimate of how long the job will take.
- **Automated replies:** common questions get an automatic answer, so the worker doesn't retype the same information.
- **Shareable link:** each worker gets a link to their request form, which customers can use directly.
- **Wider market:** this takes WorkHatch beyond contract work to any self-employed trade, such as mechanics.

This links to the guest invoice route: a customer who makes a request can be a guest who pays by card.

## Later: job search for workers (v3)
Decided:
- **Design now, build later:** the UX designs include a page for job search, so the feature is visible in the design. No search functions are built until several employers are on the app, since there is nothing to search before then.
- **Job search:** workers browse open jobs by trade, area and dates.
- **Fit with the calendar:** open jobs that fit the worker's free days are flagged.

Proposed, to confirm:
- Company search, with verified employers ranked first. It comes after job search, since verification matters more there.

## Firm and maybe features
**Firm (build these):**
- Calendar with date-based availability
- Job capture from pasted messages and shared emails, with the review and confirm step
- Quick hours entry, with one-tap day confirmation
- Basic invoicing

**Maybe (decide after testing with the first users and legal review):**
- Auto-approval of invoices after seven days (see the risks below)
- Guaranteed payment and the card hold on bigger jobs (needs legal checks)
- Reliability rating for workers (needs rules so it can't be gamed)
- Job search for workers (waits until several employers are on the app)
- Company search (after job search, with verified employers first)

**Risks to keep in view:**
- **Auto-approval enforceability:** it only holds if the employer agreed clearly at sign-up, with a tick box and plain terms. A bank can still reverse a card charge, so it's a strong nudge, not a guarantee. Keep a log of reminders, dates and what the employer saw. This is general information, not legal advice, and needs a solicitor's review.
- **Scope:** the plan is large for one person alongside a day job. Version two should not start before version one has been tested with real users.
- **Extraction errors:** an LLM can get dates or places wrong, and a wrong date is costly. The review step must make correcting a field quick.
- **Unproven assumptions:** that workers will pay about £5 a month, and that employers will sign up and put a card on file. The survey and the first testers should test both.
- **Stripe Connect:** each worker connects their own Stripe account, so onboarding adds steps. The percentage is set in code, but the card fee rules and Stripe's current UK pricing need checking before the numbers are fixed.

## Open questions
- Confirm the Expo share extension approach on iPhone before committing to the milestone.
- Pricing: proposed as free for testers, about £5 per month at rollout, rising toward £10 (see Competitor lessons and pricing). Still open: the LLM cost per capture, store fees, grandfathering, and whether employers pay later.
- How much extracted data needs correction before workers trust the drafts.
- Name clearance: "WorkHatch" sits near WORKHAWK, a UK trademark application for tradespeople's software, and HATCH WORKS LTD, a registered company. Get a trade mark clearance before public launch.

## Next 10 steps
Order matters more than dates. Steps 1 to 2 can happen before the build starts. Funding steps are parked until the application has more work in it.
1. **Talk to the two current users.** Ask how jobs reach them (text, WhatsApp, email, phone) and how they get paid (cash, bank, per hour or per day). Their answers may change version one.
2. **Design the screens.** Worker calendar with date-based availability, job capture review, manual job entry with the money field and rate basis, one-tap day entry, and a placeholder job search page.
3. **Set up the Expo project and the Spring Boot backend,** with the booking table and the overlap exclusion constraint.
4. **Build the calendar and manual booking entry,** with offline storage and sync.
5. **Build paste-based job capture,** with the LLM extraction service and the review screen. Sign the data processing agreement with the LLM provider and set a retention limit on raw text first.
6. **Add the share extension** on iPhone and the share target on Android.
7. **Build the privacy notice and the consent screens** before any real user data goes in.
8. **Test with the two current users** through TestFlight and Google Play internal testing, then widen to the 20-worker pilot.
9. **Run trade mark clearance for WorkHatch** before any public launch, and decide whether to keep the name.
10. **Pick up the parked items:** the Queen's contact's reply, the Santander X source for the 6 May claim, the Start Up Loan rate, and a co-founder search (Co-builders, Catalyst).

Version two work, including hours, clock in and clock out, invoices, CIS and the employer calendar, comes after the calendar is in regular use.
