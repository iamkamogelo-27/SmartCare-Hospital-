# SmartCare Hospital

**A digital front door for the hospital: no paper files, no lost cards, no long lines.**

SmartCare replaces the traditional file-based record system with a smart, easy-to-learn website. Patients register once, online, in a couple of minutes. A live digital queue makes sure every patient is seen by a medical professional as quickly as possible, and every record is kept safely in one place that doctors and nurses can open the moment it is needed.

Built with React 18 (Create React App) and Supabase (Auth, Postgres, Realtime).

---

## The problem we are solving

In a paper-based hospital, a visit starts with waiting, and often twice:

1. **Waiting to open a file.** A new patient queues at the records desk so a physical medical file can be created and a credit-card-sized identifier card issued for future visits.
2. **Waiting to retrieve it.** On every return visit the patient queues again so staff can find that file in the archive, if the card still exists.

That identifier card is small, easy to lose, and the whole process depends on it. A lost card means a new queue, a new search, and sometimes a duplicate or misplaced file. Paper files can also only be in one place at a time, cannot be searched, and are easy to damage or misfile. Meanwhile the waiting room has no order: patients are seen roughly in the order they arrive, whether their condition is minor or serious.

## How SmartCare fixes it

| Paper system | SmartCare |
|---|---|
| Queue at the desk to create a new file | Register online in minutes, from anywhere |
| Physical ID card that is easily lost | Your account **is** your identity: just sign in with your email and password |
| Queue again to retrieve the file | Your records are ready the moment you sign in; staff open them instantly |
| First come, first served, regardless of severity | AI-assisted triage ranks patients by urgency; the sickest are seen first |
| No idea how long you will wait | Live queue position and estimated wait, updated automatically |
| One copy of a file, in one place | Secure digital records that authorised staff can reach anywhere in the hospital |
| Notes scribbled and handed over verbally | Shift handover notes, staff bulletin, secure messages and doctor requests |
| No record of who looked at a file | Every record access is written to an audit trail |

---

## How a visit works

1. **Sign up once.** The patient creates an account with an email and password and verifies their email address. No paper forms, no card.
2. **Check in from anywhere.** Describing symptoms in the AI symptom checker produces a triage priority and places the patient in the live queue.
3. **Wait where you like.** The patient follows their queue position and estimated wait on their phone. They can leave the queue while still waiting.
4. **Get called.** A nurse or doctor calls the patient from the digital queue, most urgent first. The patient sees the call immediately.
5. **Be examined.** The clinician reads the triage details and past records, examines the patient, and writes a report. Prescriptions, ward admissions and theatre bookings happen in the same system.
6. **Everything is saved.** Visit history, clinician reports and prescriptions are on the patient's account for next time, with no new file and no new queue.

---

## Who can do what

### Patients
- Sign up with email and password (email verification required) and sign in securely
- Use the **AI symptom checker** to get a triage priority and join the live queue
- See their **live queue position and estimated wait**, and **leave the queue** while still waiting
- View **medical records**, visit history, clinician reports, **prescriptions and medication history**
- **Book appointments** with a chosen doctor, or the first available, and cancel them
- **Message the care team** securely
- Manage their account details and password; light and dark mode

### Nurses
- See the **digital queue** and **call patients** in urgency order to be examined
- **Admit patients and assign beds**; see ward and bed availability
- **Prescribe medication**
- **Request a doctor** (routine or urgent) and see when one accepts
- Confirm or decline **appointment requests**; reply to **patient messages**
- Leave and acknowledge **shift handover notes**
- See the **staff register** and read the **staff bulletin**
- Set their own status: Available, Busy, On lunch, Emergency, Off duty

### Doctors
Everything nurses can do, plus:
- **Book theatres and other facilities** (operating theatres, X-Ray, CT, ultrasound, labour suite, pathology lab). Overlapping bookings are rejected by the database itself.
- **Hand a patient to a nurse**, including one they are currently examining, to free themselves for an emergency
- **Accept and resolve** nurses' doctor requests
- View **their own patients** and write clinical reports

### Administrators
- **Invite doctors and nurses** by email (staff cannot self-register); role and staff number come from the invitation
- **See and edit the staff register**, approve staff, and **permanently delete users**
- Post **announcements on the staff bulletin**
- **See and edit stock and storage data** (for example when a delivery arrives)
- Read the **audit trail** of who opened which patient record
- Watch **live activity**: who is online, which nurses are on lunch, which doctors are tending to an emergency, and which patients are signed in
- Dashboard with patients waiting, severe symptoms, available beds, staff on duty and AI triage referrals

---

## Security and privacy

Hospital data is sensitive, so protection is built into the database rather than left to the screen.

- **Supabase Auth** stores passwords; they are never compared in the browser.
- **Email verification** is required before a patient can use the system.
- **Row Level Security** on every table: patients see only their own data; staff see only what their role allows.
- **Role-based access** (patient, nurse, doctor, admin) enforced in the database. Hiding a button is never the only protection.
- **Server-side actions**: calling a patient, prescribing, booking, messaging and posting announcements all go through database functions that decide identity, role and timestamps on the server.
- **Audit trail** of staff access to patient records.
- The browser holds only the public **anon key**. Never put the **service role** key or your database password in this app.

---

## Getting started

### Prerequisites
- Node.js 18 or newer
- A free [Supabase](https://supabase.com) project

### 1. Install
```bash
npm install
```

### 2. Set up the database (one command)
```bash
npm run db:setup
```
This applies every migration in `supabase/` in order, records what ran in `public.app_migrations`, and skips anything already applied, so it is safe to re-run. `npm run db:status` shows what is pending without changing anything.

It needs your Postgres connection string (Supabase → **Connect → Session pooler**, with `[YOUR-PASSWORD]` replaced). Put it in `.env.migrate` (git-ignored; see `.env.migrate.example`) or paste it when asked. It is never used by the React app.

<details>
<summary>Prefer the SQL Editor? Run these in order</summary>

1. `schema.sql`
2. `security_hardening.sql`
3. `visit_flow.sql`
4. `rls_hardening_v2.sql`
5. `09_roles_and_approval.sql`
6. `10_clinical_ops.sql`
7. `12_lock_down_anon_new_roles.sql` and `13_fix_public_grant_on_role_helpers.sql`
8. `14_doctor_nurse_handoff.sql`
9. `15_staff_invitations.sql`, `16_account_settings_and_locks.sql`, `17_invite_by_email.sql`
10. `18_confirm_invitation.sql`
11. `19_admin_queue_summary.sql`
12. `20_roles_bulletin_presence.sql`
13. `21_appointments_messages_requests_handover.sql`

</details>

### 3. Supabase Auth settings
- **Authentication → Providers → Email → Confirm email: ON.** Patients must verify their email before they can sign in.
- **Authentication → URL Configuration:** set **Site URL** to your app address (`http://localhost:3000` locally, your Netlify address when deployed) and add it under **Redirect URLs**. Verification, invitation and password-reset links depend on this.

### 4. Environment
Copy `.env.example` to `.env` and fill in **Project Settings → API**:
```env
REACT_APP_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
REACT_APP_SUPABASE_ANON_KEY=YOUR_ANON_KEY_HERE
```

### 5. Run
```bash
npm start          # development
npm run build      # production build
```

### Demo staff accounts
Seeded by `security_hardening.sql`. Password for all: **`Staff@123`**. Change these before any real use.

| Name | Email | Staff code |
|------|-------|------------|
| Sarah Johnson | sarah.johnson@smartcare.co.za | SC-DOC-001 |
| Thabo Molefe | thabo.molefe@smartcare.co.za | SC-DOC-002 |
| Amina Patel | amina.patel@smartcare.co.za | SC-DOC-003 |
| Lindiwe Nkosi | lindiwe.nkosi@smartcare.co.za | SC-NUR-001 |
| James Botha | james.botha@smartcare.co.za | SC-NUR-002 |

---

## Sign-in flow

**Landing page** (About, Services, dark/light mode) → **Sign in to portal** or **Sign up**.

- **Sign in to portal → Choose a role:**
  - **Sign in as a patient:** dedicated patient page (email, password, forgot password). Sign-up is patient-only.
  - **Sign in as a staff member:** dedicated staff page with **Sign in** and **Confirm invitation** tabs. Staff cannot self-register; an administrator invites them from **Users**.
- Password-reset links work for both patients and staff.

---

## Deploying to Netlify

1. Push the project **without** `.env` (it is git-ignored on purpose) and connect the repo, or drag the folder in. `netlify.toml` already sets the build command, publish folder and single-page redirect.
2. In Netlify: **Site configuration → Environment variables**, add `REACT_APP_SUPABASE_URL` and `REACT_APP_SUPABASE_ANON_KEY`.
3. **Deploys → Trigger deploy → Clear cache and deploy site.** These values are baked in at build time, so changing them always needs a new deploy.
4. In Supabase, set the **Site URL** and **Redirect URLs** to your Netlify address (see step 3 above).

---

## Troubleshooting

| What you see | Why | Fix |
|---|---|---|
| "Connect SmartCare" setup screen | The build has no Supabase keys | Add the two `REACT_APP_` variables (locally in `.env`, on Netlify in Environment variables) and rebuild |
| Verification or reset email opens the wrong address | Supabase URL settings point somewhere else | Set Site URL and Redirect URLs (setup step 3) |
| Admin dashboard shows zeros, Live activity or Appointments say to run a migration | Migrations 19 to 21 are not applied | Run `npm run db:setup` |
| Patient cannot sign in right after signing up | Email not verified yet | Open the verification link, then sign in |

---

## Project map

```
src/
  App.jsx                    # Routing between landing, role choice, sign-in and portals
  components/
    LandingPage.jsx          # Public home: services, about, theme toggle, sign in / sign up
    RoleSelect.jsx           # "Choose a role"
    AuthPage.jsx             # Dedicated sign-in page layout
    PortalShell.jsx          # Sidebar + top bar shared by every portal
    patient/                 # Patient portal (queue, records, prescriptions, appointments, messages)
    staff/                   # Doctor, nurse and admin portal (queue, admissions, bulletin, live activity...)
  services/                  # Supabase calls: auth, queue, appointments, messages, presence...
  hooks/                     # Presence heartbeat, sidebar badge counts
  utils/                     # Validation, triage rules, theme
supabase/                    # Numbered SQL migrations (schema, security, features)
scripts/migrate.js           # npm run db:setup / db:status
netlify.toml                 # Netlify build settings
```

---

## Coursework notes

1. Keep `.env` out of submissions if the brief forbids secrets; include `.env.example`.
2. Suggested demo path: patient sign-up and email verification → symptom check → live queue position → staff sign-in → call patient → patient sees the call → clinician report → patient visit history. Then show a nurse requesting a doctor, an appointment being confirmed, and the admin's Live activity and audit pages.

## License

Private coursework project (Group 5, COSC 300).
