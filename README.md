# Medrella — Patient Management System

A working appointment booking application built for the PearlThoughts Full Stack
internship. Patients find doctors, pick a free slot and book; the front desk
checks them in; doctors run the live queue, close the visit with clinical notes,
and keep the patient's medical and visit history in one record.

## Features

- **Authentication** — email/password signup for patients and doctors, signin for all three roles (patient / doctor / receptionist), JWT session in an httpOnly cookie, role-guarded dashboards via middleware
- **Password reset** — a "Forgot password?" flow: a single-use, hour-limited link (only its sha256 digest is stored) emailed through the same notification ledger, a generic response that never reveals whether an account exists, a 60-second request cooldown, and automatic sign-out of every session issued before the change. See [`docs/password-reset.md`](docs/password-reset.md)
- **Doctor directory** - search by name or specialization, profile pages with fees, experience and availability
- **Wave and Stream scheduling** - a *wave* holds several patients in one visit slot (10:00-12:00, 30-minute visits, 3 patients per slot); a *stream* books a whole window as one start–end range (16:00-19:00, capacity 5 → the patient books `4:00 PM – 7:00 PM`, and seat numbers order the queue through the window). Blocks either repeat every week or open on an explicit list of dates - one date is a single visit day, several are a recurring series. See [`docs/scheduling.md`](docs/scheduling.md)
- **Doctor availability management** - doctors add, remove or edit their own schedule blocks from the dashboard; overlapping blocks are refused, and windows with upcoming bookings cannot be removed — but they *can* be elastically edited (shrink 10:00–12:00 to 10:00–11:00, expand to 09:00–12:00, change capacity) with every booked visit kept standing where it is: an edit that would strand one is refused, naming the visit, and a stream window's booked patients are told when its end moves
- **Live slot availability** - slots are generated from each doctor's blocks, booked slots and past times are removed automatically, and wave slots show how many places are left; all comparisons use clinic time (Asia/Kolkata) so "today" is correct regardless of server time zone
- **Booking flow** - slot selection → optional reason → confirmation; bookings are re-validated server-side and take a numbered seat, backed by a partial unique index on (doctor, date, time, seat), so a slot can never hold more patients than its capacity allows - and a cancelled booking returns its seat automatically
- **Live clinic queue** — the front desk checks a patient in for any doctor and the patient gets a per-doctor, per-clinic-day token; the doctor calls the next patient in and closes the visit. One patient can be in the room per doctor at a time, enforced by a partial unique index, and tokens are never renumbered or reused. Patients see only their own token and place. See [`docs/queue.md`](docs/queue.md)
- **Receptionist front desk** — a staff role with its own dashboard: today's visits, check-in and the live waiting room. Receptionists can work the queue for every doctor, but cannot open clinical records or the patient dashboard.
- **Patient dashboard** — **Upcoming**, **Completed visits** (with the diagnosis, summary and aftercare the doctor recorded) and **Past appointments**, plus a read-only view of the patient's own medical record, one-click cancel and notification preferences (email/SMS with consent)
- **Doctor dashboard** — today's queue with check-in status, upcoming days, history, daily counts, an availability editor, and a patient record with medical and visit history
- **Medical history** — a doctor with a care relationship (at least one appointment together, past or present) can read and append to a patient's medical record: blood group, allergies, existing conditions, current medications and free notes. Every save is a full snapshot, so the newest row is the current record and earlier rows are the audit trail; a save that changes nothing writes nothing. Patients read their own record; receptionists are blocked. An unrecorded field renders as "Not recorded", never as a clinical negative such as "No known allergies". See [`docs/medical-history.md`](docs/medical-history.md)
- **Visit details and history** — completing a visit records an optional diagnosis and visit summary alongside aftercare and the follow-up interval. Doctors see every visit for a patient, newest first, including visits with other doctors in the clinic; the same detail block appears on the patient's dashboard.
- **Notifications** — email (Resend) and mobile — SMS via Vonage or Twilio, with an honest trial-account fallback — with a durable audit ledger, idempotent sends, exponential-backoff retries, 24h/1h appointment reminders, and per-patient consent-aware channel preferences. See [`docs/notifications.md`](docs/notifications.md)
- **Post-visit care loop** — completing a visit can carry aftercare instructions (shown only on the patient's dashboard) and a recommended follow-up interval; Medrella thanks the patient after the visit and, when advised, nudges them to rebook. See [`docs/notifications.md`](docs/notifications.md)
- **Role-aware AI assistant** — a text-or-voice chat assistant on both dashboards (English, हिंदी, Hinglish) answers from real appointments, schedules, slots and payments through role-scoped tools, and performs bookings, reschedules and cancellations only after a signed, single-use confirmation card is tapped. See [`docs/assistant.md`](docs/assistant.md)
- **Seeded demo data** — 6 doctors across cardiology, dermatology, orthopedics, pediatrics, general medicine and neurology, a receptionist, two medical-history revisions, and a completed visit with diagnosis, summary and aftercare

## Access and privacy

- **Patients** see only their own appointments, payments, notifications and medical record.
- **Doctors** see a patient's clinical record only when they share at least one appointment (a care relationship). The check runs on the page and again inside every write action.
- **Receptionists** run check-in and the queue; they cannot open medical history, visit notes or the patient dashboard.
- Medical history, diagnosis, summary, aftercare and follow-up are PHI. They stay on the patient dashboard and the treating doctor's patient record, and are never copied into email, SMS, notifications, receipts or the assistant.

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Next.js 15 (App Router) + TypeScript |
| UI | Tailwind CSS v4 + shadcn-style components |
| Backend | Next.js Server Actions |
| Database | PostgreSQL (Neon) |
| ORM | Drizzle ORM |
| Validation | Zod |
| Auth | JWT (jose) + bcrypt |
| Notifications | Resend (email) + Twilio (SMS) |
| Testing | Vitest |
| Hosting | Vercel + Neon |

## Data model

The scheduling core is `users`, `patients`, `doctors`, `availability`,
`availability_dates` and `appointments`. Around it sit `payments`, `refunds`,
`visit_notes`, `medical_history_entries`, `receptionists`, `reminders`,
`care_follow_ups` and the notification ledger. `visit_notes` carries the
diagnosis, summary, aftercare and follow-up interval for a completed visit;
`medical_history_entries` is append-only, with each row a full snapshot, so the
history is the record. See [`docs/ER-Diagram.md`](docs/ER-Diagram.md) for the ER
diagram and [`docs/er-diagram.dbml`](docs/er-diagram.dbml) for the DBML version.

## Getting started

```bash
npm install
cp .env.example .env.local   # then fill in DATABASE_URL and SESSION_SECRET
npm run db:push              # brand-new database: create the schema
npm run db:migrate           # existing database: additive, idempotent migrations
npm run db:seed              # demo data (resets users, appointments and related rows)
npm run dev
```

Open http://localhost:3000.

`db:migrate` only adds, is safe to re-run and runs in one transaction. `db:push`
diffs the whole schema and can drop objects it does not know about, so use it
only on a brand-new database. `db:seed` deletes the existing users,
appointments and related rows before loading the demo data.

### Demo accounts

| Role | Email | Password |
|---|---|---|
| Patient | patient@demo.com | password123 |
| Doctor | doctor@demo.com | password123 |
| Receptionist | receptionist@demo.com | password123 |

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run lint` | ESLint |
| `npm run typecheck` | TypeScript check |
| `npm test` | Run the unit tests (Vitest) |
| `npm run db:push` | Push the Drizzle schema to a brand-new database |
| `npm run db:migrate` | Apply the additive, idempotent schema migrations |
| `npm run db:seed` | Reset and seed demo data |
| `npm run db:studio` | Open Drizzle Studio |

## Deployment

1. Create a PostgreSQL database on [Neon](https://neon.tech) and copy the connection string
2. Import the repo on [Vercel](https://vercel.com)
3. Add environment variables: `DATABASE_URL`, `SESSION_SECRET`, plus
   `CRON_SECRET` and — for real notifications — `RESEND_API_KEY` / `RESEND_FROM`
   and the `TWILIO_*` trio (see [`docs/notifications.md`](docs/notifications.md))
4. On a brand-new database, run `npm run db:push` once to create the schema, then `npm run db:migrate`
5. Before every deploy, run `npm run db:migrate` against the production database; it is additive, idempotent and transactional
6. `npm run db:seed` is for demo and preview environments only — it deletes users, appointments and related rows. Production also needs at least one receptionist account for check-in; until an admin screen exists, create it directly (see `db/seed.ts` for the shape)

## Day 1 (kept for reference)

The project started as a NestJS hello-world with an ER diagram for the Schedula
module; that history lives in PR #1. The app was then rebuilt on the recommended
Next.js stack for the appointment booking task.
