# GCL Site Book — shared test version (prototype)

Decided 2 Dec 2026. Before Phase 1 goes live, a **shared test version** lets a few invited people try the app together. Everything runs on **free plans**: GitHub (private repo), Supabase (free), Cloudflare Pages (free), Google Drive (free).

| # | Question | Decision |
|---|---|---|
| T1 | Who tests, with what data | **5–20 invited people, made-up data only** (no real worker selfies or pay), so PDPA risk stays low |
| T2 | Shared or separate data | **One shared test company** ("GCL Builders (test)"): a site manager's photo appears on management's screen |
| T3 | Login | **Shared test logins**, one per role (e.g. manager@…, site@…, buyer@…, worker1@…), email + password handed out by you |
| T4 | Address | **Free Cloudflare address**, e.g. `gcl-sitebook.pages.dev` (a domain can be added later) |
| T5 | GitHub | **Make the repo private**; Cloudflare Pages deploys from it. The github.io link stops working once it is private |
| T6 | Backups | **Export button only**: management downloads a backup file (and can save it to Google Drive from the phone's share menu); restore from the file |
| T7 | Features | **Everything visible**, including stock and the blueprint tab |
| T8 | Keeping data tidy | **Reset button for management**: "Reset to sample data", type RESET, export offered first |
| T9 | Feedback | **Both**: a Feedback button in the app (page, role, phone and time attached; list for management) and a WhatsApp group |

### How the test version works
- The app files are served by Cloudflare Pages from the private repo (every push = new version; preview links; roll-back).
- Data moves from the phone's browser into Supabase: one record per item (project, worker, attendance day, receipt…), so two testers editing different things never overwrite each other; changes from others appear within seconds (Supabase realtime). Photos go to Supabase Storage (private bucket).
- The phone keeps a copy, so the app still opens and records with weak signal and syncs later.
- Database rules: only logged-in test accounts can read or write; each login has a fixed role.

### Risks of the test version (and what we do)
| Risk | Mitigation |
|---|---|
| Shared logins: anyone with the password gets in, and you can't tell testers apart | Fixed role per login; change the passwords when testing ends; each feedback item asks for the tester's name; no real data allowed (stated on the login screen) |
| No automatic backups (free plan) | Export button; reset to sample data if lost; nothing real is stored |
| 1 GB photo storage, 500 MB database, project pauses after ~7 days unused | Photos compressed; storage use shown in Settings; reset clears photos; if paused, restart it in the Supabase dashboard (one click) |
| Testers upload real people's photos or real data anyway | Login screen and first-use notice: "Test version — use made-up data only"; reset removes it |
| Public link found by strangers | Only the shared logins can read or write anything |
| The github.io demo stops when the repo becomes private | Testers get the new pages.dev link first; then the repo is switched to private |

### Steps
1. **You:** create a free Supabase account → new project, region **Southeast Asia (Singapore)** → send me the **Project URL** and the **anon public key** (Settings ▸ API). Never send the service-role key.
2. **You:** create a free Cloudflare account → Workers & Pages ▸ Create ▸ Pages ▸ connect GitHub ▸ choose this repo (no build command, output folder `/`). Pick the name (e.g. gcl-sitebook).
3. **Me:** database tables and rules, storage bucket, shared test logins, sync in the app, export/reset/feedback, login screen.
4. **Together:** test on two phones and a laptop; then switch the GitHub repo to private and share the link + logins with testers.

---

# GCL Site Book — Phase 1 deployment plan

Decided with the client on 2 Dec 2026 (questions D1–D12). Phase 1 ships **attendance + pay, projects + calendar + phases, and bills & receipts**. Everything else (materials & stock, blueprint progress, face-check extras beyond attendance) is Phase 2 and stays switched off in the live app.

## 1. Decisions

| # | Question | Decision |
|---|---|---|
| D1 | What does "invoice" mean in Phase 1? | **Record bills, receipts and money in/out only.** No invoices are issued from the app, so LHDN MyInvois e-invoicing does not apply to it; official invoices stay in the accounting software |
| D2 | Database | **Supabase, Singapore region** (managed Postgres + logins + photo storage). Standard Postgres: can be exported and moved any time |
| D3 | Hosting the app | **Cloudflare Pages** from a **private** GitHub repo, with a company domain (e.g. app.gclbuilders.com.my); preview link for every change, one-click roll-back, servers in Kuala Lumpur |
| D4 | How people get it | **Web link + "Add to Home Screen"** (installable web app). No app stores in Phase 1 |
| D5 | Staff login (management, site managers, buyers) | **Email + one-time code** (no passwords); management adds/removes staff and sets role and site |
| D6 | Worker login | **Personal link by WhatsApp + 4-digit PIN** on their own phone; site QR at the gate + selfie to clock in; site manager resets a lost phone |
| D7 | No signal on site | **Work offline, sync later**: saved on the phone with the real time and GPS, uploaded when signal returns; the server keeps both times; long gaps flagged |
| D8 | Worker selfies / face data (PDPA) | **Consent in the worker's language; selfies deleted 60 days after the pay month closes; only the 128 face numbers kept for the face check; visible only to their site manager and management; written privacy notice; named person responsible** |
| D9 | Start data | **Start empty, type it in** (workers, crews, projects, rates) |
| D10 | Rollout | **Pilot one site** with Excel/WhatsApp in parallel, compare at month end, then one or two sites a week; old method stops after one clean pay month |
| D11 | Account ownership | **Personal accounts for the pilot**, move to company accounts later |
| D12 | Running cost | **As low as possible**: free tiers (Supabase free, Cloudflare free); domain ~RM 50–100/year |
| D13 | Timeline | **As soon as possible (~2 weeks)**: attendance + receipts first, project tracker a week later |
| D14 | Phase 1 scope | Attendance + pay, Projects + calendar + phases, Bills & receipts. **Off:** materials & stock, blueprint |

## 2. How it fits together

```
Phones (installed web app, works offline)          Laptop (management)
        │  HTTPS                                          │
        ▼                                                 ▼
Cloudflare Pages (app files, KL edge) ── app.gclbuilders.com.my
        │
        ▼  Supabase JS client (HTTPS)
Supabase, Singapore
  ├ Auth: staff email codes · worker link + PIN
  ├ Postgres: projects, crews, workers, assignments, attendance, audit, bills, receipts, money
  │           Row Level Security: each role/site sees only what it may
  ├ Storage: selfies (auto-deleted after 60 days past pay month), receipts (kept 7 years)
  └ Scheduled jobs: selfie clean-up, nightly export (free tier has no backups)
Outgoing email for login codes: an SMTP service (free tier) — Supabase's built-in mail is rate-limited
```

## 3. Risks and how we reduce them

Ranked by impact. **Bold** = caused or raised by a Phase 1 choice above.

| # | Risk | Impact | Mitigation |
|---|---|---|---|
| R1 | **Free Supabase tier has no automatic backups** (D12) — a mistake or bug can lose records for good | Critical | Nightly export of all tables to a file (scheduled job → private storage + downloaded copy weekly); monthly Excel export of attendance/pay/money to Google Drive; restore tested once before go-live. Move to Pro (~RM 115/month, daily backups) when all sites join |
| R2 | **Free tier pauses a project after ~7 days without use and has 1 GB photo storage** (D12) | High | Daily use keeps it awake (plus a daily health check); selfies compressed to ~50 KB (≈130 MB/month at 50 workers) and deleted after 60 days; receipts compressed; storage shown in Settings with a warning at 70%; upgrade path ready |
| R3 | **Personal accounts own the system** (D11) — if that person leaves or loses access, the company loses its data | High | Two people with access from day one; 2-step login on every account; a written list of accounts in the company files; move to a company email before rolling out beyond the pilot (Supabase/Cloudflare/GitHub all allow transferring ownership) |
| R4 | **Two-week build** (D13) — less testing, bugs in pay | High | Pilot at one site only, Excel in parallel for the whole first pay month, pay compared line by line before anyone is paid from the app; staging copy for testing; roll-back in one click (Cloudflare); daily check of the History log during the pilot |
| R5 | Login emails not arriving (Supabase built-in mail is limited to a few per hour) | High | Connect a proper SMTP service (free tier) with the company domain (SPF/DKIM set up in Cloudflare DNS); test with Gmail and company mail |
| R6 | **Offline clock-ins can be faked by changing the phone clock** (D7) | Medium | Server records "received at"; if taken-at and received-at differ by more than the gap allowed (e.g. 12 h) or the phone clock is off versus the server, the record is flagged to the site manager; GPS and selfie still required |
| R7 | **Worker PIN shared or phone borrowed** (D6) | Medium | Selfie + face check on every clock-in; site manager confirms; one phone per worker (a second phone needs the site manager); 5 wrong PINs lock the link |
| R8 | PDPA breach (selfies, face numbers, phone numbers) | High | D8 measures; photos in private storage with short-lived links; Row Level Security; Singapore hosting disclosed in the privacy notice (cross-border transfer); deletion job logged; a named data officer |
| R9 | **Typing in data by hand** (D9) — wrong day rates or duplicate workers corrupt pay | Medium | Required fields and duplicate-name/phone checks; management approves day rates; a "check before go-live" list (workers without rate/crew/phone) |
| R10 | Receipts must be kept 7 years (Malaysian tax records) | Medium | Receipts are never auto-deleted; yearly export of receipts to company storage; free-tier storage watched (R2) |
| R11 | iPhone camera / GPS permission refused or wiped | Medium | Clear first-use screens in each language; "Add to Home Screen" guide; site manager can still clock a worker in with their own photo (as today) |
| R12 | Everyone sees everything (today's demo has no real permissions) | High | Row Level Security in the database: workers see only their own records; site managers only their site; buyers no pay; management all. Tested with one account per role |
| R13 | A bad update breaks the app on the day | Medium | Every change goes to a preview link first; releases outside working hours; one-click roll-back; the installed app refreshes itself |
| R14 | Data from the demo mixed with real data | Low | Demo mode kept separate (no Supabase); the live app starts empty |
| R15 | Phase 2 features half-visible | Low | Feature switches: materials/stock and blueprint hidden in the live app until Phase 2 |

## 4. Build checklist (Phase 1)

1. Accounts: Supabase (Singapore), Cloudflare, domain, SMTP service, private GitHub repo — two admins, 2-step login.
2. Database tables + Row Level Security; storage buckets (selfies private, receipts private); scheduled jobs (selfie clean-up, nightly export).
3. Logins: staff email codes; worker join links + PIN; role and site per person; remove access.
4. Replace the browser-only storage with Supabase, keeping an offline queue on the phone (photos and records sync later).
5. Privacy notice + consent screen (6 languages); retention settings; data officer named in Settings.
6. Feature switches: Phase 2 parts hidden.
7. Installable web app: manifest, icon, offline start, update prompt.
8. Staging copy + test accounts for each role; restore-from-export test.
9. Pilot: onboarding links for one site; Excel in parallel; month-end comparison.

## 5. What the client needs to do

- Choose and buy the domain (e.g. gclbuilders.com.my) and decide the address (app.…).
- Create the Supabase and Cloudflare accounts (or let the developer create them and add you as owner), turn on 2-step login, add a second admin.
- Name the data officer (PDPA) and confirm the selfie retention (60 days after the pay month).
- Pick the pilot site, its site manager and crew, and the pay period to start.
