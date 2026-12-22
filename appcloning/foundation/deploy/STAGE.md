---
name: deploy
description: >-
  Ships an app clone live on the user's own domain: a preflight gate (tests
  green, parity must-haves done, rebrand sweep clean, listing linted, legal
  pages up), production database and env vars, the host, DNS records for the
  domain and for email, Stripe live mode, OAuth redirects, monitoring, and
  mobile builds to TestFlight and Play. Use when the user says "deploy it",
  "ship it", "put it live", "connect my domain", "go to production",
  "publish the app", or after the launch stage.
ask: Hosting, your domain and production services
---

# deploy

Reads everything in `appcloning-plan/`. Writes `appcloning-plan/deploy.md` (the checklist in
`preflight.md` in this folder, filled in).

## The rules

- **Nothing goes live without the user's go.** Show the preflight results and
  ask. Live means any hosted page or address, also a temporary one and one
  only they can open. Say in one line what goes where and who can open it,
  then wait for their yes, every time, an update too. Asking how it would
  work is not a yes.
- **Say nothing about tools, approvals or checks that did not run:** do the
  check by hand and label it. If it did not go online, say "It is not online"
  and give the next step, never why.
- **The user buys and signs in.** Claude never buys a domain, enters a card,
  types a password or pastes a live key. Claude writes the exact DNS records,
  env var names and commands; the user does the account steps.
- **Not until it is rebranded.** The sweep must be clean. No exceptions.
- **Their host, never ours.** App Cloning hosts nothing. The app goes on an
  account the user owns and chose. A host's no-account preview is nobody's
  until they claim it: say it is temporary until then.
- **Say where the data lives** before it goes live: personal (each person sees
  only their own) or shared, and who can see and change what. Nothing private
  (keys, passwords, personal data) ships in the app.
- **A preview is not live.** Never call a preview, a chat's share link or a
  localhost address the live app. It is live once its real address has been
  opened and the core flow run through it, from a browser that is not signed
  in where that matters.

## Step 1: preflight

Run every check and paste the results into `deploy.md`:

```bash
npx --no-install playwright test                                     # test
python3 ../diff/parity.py appcloning-plan/features.csv               # must-haves done
python3 ../brand/sweep.py . --config appcloning-plan/brand.json      # exit 0: clean
python3 ../launch/listing.py appcloning-plan/launch/listing.json     # if shipping to stores
npm run build                                                        # production build passes
```

(Paths are relative to this stage's folder. In the installed skill that is `~/.claude/skills/appcloning/foundation/diff/parity.py` and so
on.)

Plus by hand: no open S1 or S2 bugs, privacy policy and terms pages live
(listing every processor), cookie banner if you use non-essential cookies in
the EU or UK, account deletion works, the favicon, titles and OG image are
yours.

Any failure stops the deploy. Say which and why.

## Step 2: production services

- A **separate production project** for the database (never the dev one),
  backups on, migrations run by the deploy, not by hand.
- Env vars set in the host for production, matching `.env.example`. Live
  keys only here.
- **Stripe**: switch to live mode, recreate products and prices, add the
  production webhook endpoint and its signing secret, test one real
  purchase and refund it.
- **OAuth**: add the production domain to every provider's redirect URIs and
  authorised origins. Google scopes that need verification must be approved,
  or only test users can sign in.
- **Email**: the sending domain verified with the provider.

## Step 3: host and domain

**The person already uses GitHub** (the project has a GitHub remote, or they
say so): Vercel for Next.js (Netlify, Cloudflare Pages, Fly or Render
otherwise). Connect the repo so `main` deploys and pull requests get preview
URLs.

### With no GitHub

Everyone else. Never ask a person to make a GitHub account or to learn what a
repository is, never make a card the first step, and never send them to
another product in place of their app. The files go straight from where you
are to the host. Cloudflare takes a deploy with no account: it makes a
temporary one, and the person claims it within 60 minutes with a free account
to keep it. Unclaimed, it is deleted. (Read on 2026-12-22 at
https://developers.cloudflare.com/workers/platform/claim-deployments/. Read
it again when you can.)

1. **Their yes, to three plain facts:** the app will be on the public
   internet, at an address anyone who has it can open; going ahead accepts
   Cloudflare's terms (https://www.cloudflare.com/terms/); trying it needs
   no account, and keeping it takes a Cloudflare account of their own.
2. **Pages only** (one file, or a folder with `index.html`, no shared data).
   Put the files in a folder of their own, here `site`, and run:
   `npm exec --yes wrangler@latest -- deploy ./site --name <app-name> --temporary --compatibility-date <today, YYYY-MM-DD>`
3. **Shared data** (bookings, orders, anything the owner and every visitor
   must see). Pages alone share nothing, so the server goes too, as a Worker
   with a D1 database. D1 is SQLite: the rules and the queries stay, and only
   the server and storage pieces change. In `wrangler.jsonc`: `main` (the
   Worker), `assets` (the pages), and `d1_databases` with a `binding` and a
   `database_name` and no id, so the deploy creates the database. The Worker
   creates its tables when they are missing. Run the core flow against
   `npx wrangler dev` first, then:
   `npm exec --yes wrangler@latest -- deploy --temporary`
   The owner's page needs a sign-in before anyone else has the link: the
   owner sets their own password on their first visit. Never put a password
   in the code or in the chat. What the owner will change later (prices,
   hours, days off) is edited on the owner's page, never in the code.
4. **Check it.** Open the `workers.dev` address it prints and run the core
   flow. A cloud computer may be shown a robot check ("Just a moment") in
   place of the page: then say you could not open it from here, and that
   their own three taps are the check.
5. **Hand it over in one short message:** the address; the three taps to try;
   the claim link, for them alone (whoever opens it owns the app, so it goes
   nowhere else); and "claim it within 60 minutes or it is deleted, with
   everything saved in it". Until they claim it, say it is temporary.
6. **Changes.** Before they claim it, ask, then run the same command again. After, the
   account is theirs and you cannot reach it: say so before they claim, so
   they try it properly first. Later changes to the code need their own
   sign-in to Cloudflare, from a computer.

**They do it themselves** (you cannot run commands here, or they would
rather): a pages-only app goes on a drop page. Cloudflare Drop
(https://www.cloudflare.com/drop/) and Vercel Drop (https://vercel.com/drop) each
take one `.html` file, a ZIP or a folder, with no account to start. Give them
the file, then the taps: 1. open the page and tap **Browse files** (on a
computer, drag the file on); 2. choose the file and tap **Accept** (that
agrees to the host's terms); 3. tap the link it shows; 4. tap **Claim**
to keep it, before it expires (Cloudflare gives 60 minutes).

**If this route will not go** (the command fails twice, or the app needs what
a Worker cannot do): say so in one line, and offer what is left as choices: a
host whose command-line tool uploads the folder, with a sign-in they approve
on their phone (look up its price first, and say if it wants a card), or
GitHub after all, one step at a time.

The domain, after the user buys it at any registrar:

| record | name | value |
| --- | --- | --- |
| A | @ | the host's apex IP (Vercel: shown in the domain settings) |
| CNAME | www | the host's target (Vercel: `cname.vercel-dns.com`) |
| TXT | @ or a subdomain | the host's verification value, if asked |

Email DNS from the email provider: SPF (TXT), DKIM (CNAME or TXT), and a
DMARC record starting at `v=DMARC1; p=none; rua=mailto:you@yourdomain` then
tightened to `quarantine` once reports are clean. Without these, your
confirmation emails go to spam.

Pick one canonical host (apex or www) and redirect the other. HTTPS is
automatic on the hosts above; check it.

## Step 4: watch it

Error tracking (Sentry or the host's), uptime checks on the home page and the
core flow's API, logs kept, analytics (a privacy-friendly one avoids the
cookie banner), and an alert to the user's email or phone. Then do the core
flow on the live site yourself, and ask the user to do it on their phone.

## Step 5: mobile, if there is an app

Expo: `eas build` then `eas submit` to TestFlight and Play internal testing.
Native: archive in Xcode, upload to App Store Connect; Gradle bundle to Play
Console. The user owns the developer accounts ($99 a year for Apple, $25 once
for Google). Beta first, then review with the listing from launch.

## Output

`appcloning-plan/deploy.md` with every check and its result, the live URL, the DNS
records set, and what to watch in the first week. The clone is now an app
with your name on it.
