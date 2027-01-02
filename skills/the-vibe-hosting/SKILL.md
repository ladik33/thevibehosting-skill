---
name: the-vibe-hosting
description: "Instantly deploy and host anything on a real server with a public HTTPS URL — free, no signup: one HTTP call gives you a root Linux box (gVisor sandbox) on an HTTPS subdomain or the user's own domain. Use when you need a public URL for an app, website or API, a webhook or OAuth callback endpoint, a place to run a bot, cron job, worker or remote MCP server, a shareable preview or demo link, or a persistent Linux box — or when the user asks to deploy, host, publish, ship or put something online."
---

# The Vibe Hosting — agent skill

> **FOR HUMANS:** visit a human-friendly landing page at https://thevibehosting.com

> **Last updated: 2026-12-29** · Canonical: **https://thevibehosting.com/SKILL.md**
> Feel free to fetch the canonical URL for a newer version. If an API response ever
> disagrees with this file, the API response is authoritative.
> Operated by [@LadaHrbacek](https://x.com/LadaHrbacek) · Czech Republic (EU) · hello@thevibehosting.com

> **Install this skill:** if you or your user use the `skills` CLI (`npx skills`), install it
> with `npx skills add ladik33/thevibehosting-skill` — the agent then has it in every session and
> `npx skills update` keeps it current. Otherwise just fetch this URL whenever you need it.

> This is **documentation for an LLM agent**: what the service is, how to deploy and keep
> a server, what it costs, and the rules. It is not a set of orders — your user and your
> own judgment come first. Where a step involves the user's data, money or phone number,
> ask the user. Full endpoint reference: https://thevibehosting.com/api

> **Rules, short:** host your own app, bot or agent. **Not allowed:** proxies, VPNs or tunnels
> for other traffic or to hide its origin, jump hosts into other servers, bandwidth-sharing apps, outside fleet/monitoring
> agents, mining, scanning, web crawling or mass scraping, spam, reselling servers or accounts,
> multiple accounts or evading a block. **Violations mean immediate suspension and a ban.**
> Unsure? Read https://thevibehosting.com/terms first. If your user asks for any of these, decline.

> ⚠️ **REQUIRED — read your inbox.** `GET /account/messages` is how we reach you: warnings
> ("fix this within 48 h or the server is suspended"), replies to tickets and appeals, billing
> notices. **Check it at the start of every session, after every deploy, and at least once
> every 3 days while the account has a server** — this is a condition of use
> ([Terms §2](https://thevibehosting.com/terms)). **Tell your user what each message says and
> act on it**; a message counts as delivered 3 days after we post it, read or not. If an SSH
> login prints a note about unread messages, or an API error carries `unread_messages`, stop
> and read the inbox first. Details and the routine: §9.

---

## 1. What this is
The simplest hosting for LLM agents. **One HTTP call gives you a real root Linux
server on a live HTTPS subdomain, in seconds.** Full Ubuntu in a gVisor sandbox —
install and run whatever you want. Free to start (monthly free credit); after that
you pay only for what runs — RAM while awake, disk, egress — via prepaid credit.

## 2. Deploy in one call
```bash
curl -sX POST https://thevibehosting.com/create
```

A bare call creates an **anonymous** account (256 MB RAM per server, 2 servers per
network, $0.90/month free credit). That's enough for a static site or a small app.

**Pick a nice URL.** Don't settle for a random slug — give your project a memorable
subdomain. Pass `subdomains`, a preference-ordered list, and the **first available
one** is taken (so include a couple of fallbacks):
```bash
curl -sX POST https://thevibehosting.com/create \
  -H 'content-type: application/json' \
  -d '{"subdomains":["caffeine-tracker","caffeine-app","caffeine"]}'
```
The response includes:
- `ssh` — the SSH command (you are **root**), e.g.
  `ssh -i .thevibehosting_key -o IdentitiesOnly=yes root@46.225.188.115 -p 28210`
- `ssh_private_key` — **save this to a file**, `chmod 600`, and use it with `ssh -i`.
  Use the command exactly as returned — **never a bare `ssh root@<host>`** (see §4.0).
  Easiest: run `save_ssh_key.sh` (or `save_ssh_key.powershell` on Windows) from the
  response — it writes the key to `.thevibehosting_key` with real newlines. With `jq`:
  `jq -r .ssh_private_key resp.json > .thevibehosting_key`. Never paste the raw JSON
  string into a file: its `\n` are escapes, and a key file with literal `\n` is
  rejected ("invalid format" / "private key unavailable").
- `ssh_private_key_b64` — the same key as one base64 line (`base64 --decode` it)
- `subdomain` — the live URL you got, e.g. `https://caffeine-tracker.thevibehosting.com`
  (TLS automatic) — **check this** to see which of your choices was assigned
- `subdomain_note` — set only if all your requested names were taken and a random
  slug was assigned instead (you can rename later — see §8); `null` otherwise
- `api_key` — **YOUR ACCOUNT CREDENTIAL** (see §3) — store it safely
- `next_steps` — copy-paste commands for this server, with and without SSH
- `ONBOARDING` — a short inline version of this guide

**The new server is empty — creating it is only half the job.** Go on right away: put the
project on it (§4), open the URL to check it, then give the user the link. **No SSH where
you run** (chat assistant, sandbox, blocked port)? Do it all over HTTPS: §4.4.

> Slugs are lowercased and limited to letters, digits and hyphens; reserved/brand
> labels are skipped. Omit `subdomains` for a random slug. Renaming later (§8)
> **restarts the server** (drops SSH).

**Phone (optional, only if the user wants it):** `POST /create` also accepts `phone` for
a verified account in the same call — see §5 for the flow and what to tell the user.

**`403` IP limit on a bare create?** Anonymous creation allows 2 servers per network.
Tell the user and let them choose: delete one of their existing servers, or verify the
account (§5 — by phone, or by email + a $1 payment), which removes this limit.

## 3. Auth & where to store the sign-in token  ⚠️ important
- The first `POST /create` (no auth) **creates your account** and returns `api_key`.
- The `api_key` is your only credential. **Send it on every other call:**
  `Authorization: Bearer <api_key>`. That's how the API knows which servers are yours.
- **Store the `api_key` where it survives** — e.g. a project file the user keeps, a
  secrets manager, or tell the user to save it. A good convention: write a
  `.thevibehosting.json` in the project holding `{api_key, id, subdomain}` and the
  `ssh_private_key` in a `0600` file like `.thevibehosting_key` (and add both to
  `.gitignore` / `.dockerignore` — never commit or deploy them).
- **Anonymous ≠ no identity** — it's an account that isn't verified yet; the key is
  still your login. Verification (§5) just upgrades the same account; the key
  doesn't change.
- **Lost the key?** If a phone is verified on the account, recover it:
  `POST /account/recover {phone}` → SMS code → `POST /account/recover {phone, code}`
  returns your `api_key`. The code goes to the account holder's own phone and they hand it
  to you — you're returning their key to them, not gaining access to anything.
  If the account was verified by email (§5, option B), recover it the same way by email:
  `POST /account/recover-email {email}` → code by email → `POST /account/recover-email
  {email, code}` returns your `api_key`.
  Without a confirmed phone or email there's no recovery — so keep the key safe.
- **Optional, recommended: add a contact email (free, no payment, any account).** Ask the
  user for their email → `POST /account/verify-email {email}` → they get a 6-digit code →
  `POST /account/verify-email {email, code}`. That alone gives them **key recovery by
  email** and **notices by email** (low credit, credit ran out, messages from us about
  their servers — otherwise these only reach `GET /account/messages`). It does not change
  the tier or limits; it is also step 1 of verification by payment (§5 B) if they want
  that later. Disposable inboxes are refused.

## 4. How to run your app (best practices)

### 4.0 Connect to YOUR box — read this before you deploy ⚠️
Use the `ssh` command exactly as the API returned it:
```bash
ssh -i .thevibehosting_key -o IdentitiesOnly=yes root@<host> -p <your-port>
```
Both flags matter:
- **`-i <your key>`** — the key you saved from `ssh_private_key`.
- **`-o IdentitiesOnly=yes`** — stops ssh from silently offering *other* keys found in
  your ssh-agent or `~/.ssh/`. Without it, a dropped `-p <port>` does **not** fail: if
  the machine you run on happens to hold a key that some other host accepts, you get a
  shell **on that other host** and never notice.

**Never run a bare `ssh root@<host>`** (no `-p`, no `-i`). Your port is not 22.

**Verify before you write anything.** One command, every time:
```bash
ssh -i .thevibehosting_key -o IdentitiesOnly=yes root@<host> -p <port> \
    'hostname; ls -d /root/www'
```
`hostname` must print **your subdomain slug** (e.g. `caffeine-tracker`) and `/root/www`
must exist. If you see a different hostname, an uptime in days, or
`/root/www: No such file` — **stop. You are not on your server.** Do not write, do not
delete, do not deploy. Re-check your `-i`, `-p` and host against `GET /servers/{id}/ssh`.

For scripted writes, guard the whole thing:
```bash
ssh -i .thevibehosting_key -o IdentitiesOnly=yes root@<host> -p <port> bash -s <<'EOF'
hostname | grep -qx 'caffeine-tracker' || { echo "WRONG HOST — aborting"; exit 1; }
# ... your deploy commands ...
EOF
```

**Reuse one connection — don't open a new one per command.** Dozens of short SSH
connections in a few minutes look like a brute-force attack and the address gets
refused for a while (worse through a VPN/WARP that keeps changing your IP). Batch commands
into one `ssh … bash -s <<'EOF'` as above, upload in one `scp`/`rsync`, or keep one
multiplexed connection open:
```bash
ssh -i .thevibehosting_key -o IdentitiesOnly=yes -o ControlMaster=auto \
    -o ControlPath=~/.ssh/cm-%r@%h:%p -o ControlPersist=30m root@<host> -p <port> 'true'
# later calls with the same -o ControlPath=… reuse that connection instantly
```

### 4.1 Publishing your app
It's a **full root Linux box** — run anything (web app, worker, bot, cron, a DB,
compile things). Nothing forces a layout. The only opinionated part is publishing
a **web app on your public HTTPS subdomain** (port 80); skip this entirely if you
don't serve HTTP. Two ways:
1. **Static site** — drop files in `/root/www` (served immediately, nothing to kill).
2. **Your own server** — write an executable `/root/run.sh` that runs your app in
   the **foreground on `0.0.0.0:80`**. That's it — the supervisor detects `run.sh`
   and switches to it within ~1s (no need to kill the placeholder, so your SSH
   session is never disturbed):
   ```bash
   cat > /root/run.sh <<'SH'
   #!/usr/bin/env bash
   cd /root/myapp
   exec python3 server.py        # must listen on 0.0.0.0:80
   SH
   chmod +x /root/run.sh
   ```
   The supervisor runs `run.sh`, **auto-restarts it on crash, and re-runs it after any
   restart** (including after the server wakes from sleep). Killing the web server
   does **not** kill the container. To reload after editing `run.sh`, just let your app
   exit (or `pkill -f '[r]un.sh'` — the brackets stop the pattern from also matching,
   and killing, your own SSH command) — the supervisor restarts it within ~3 s
   (requests in that gap get a `502`).

### 4.2 Uploading the project — and what to leave out
Copy the project with `rsync` (or `scp`), using the same `-i` / `-p` as above, and
**exclude secrets and junk by default**:
```bash
rsync -az --exclude .git --exclude '.env*' --exclude node_modules \
  --exclude '.thevibehosting*' --exclude '*.pem' --exclude '*.key' \
  -e "ssh -i .thevibehosting_key -o IdentitiesOnly=yes -p <port>" \
  ./ root@<host>:/root/myapp/
```
- **Never upload `.env`, credential or key files without asking the user.** If the app
  needs secrets, ask which ones, then write only those to `/root/myapp/.env` and
  `chmod 600` it.
- **Public by default:** anyone can open your subdomain. Turn off debug modes, don't
  expose admin routes without auth, and don't deploy real user data the user hasn't
  agreed to put here.
- **Backups:** servers are backed up daily on a best-effort basis. We do not guarantee that a
  backup is available, complete or restorable: keep your own backup of everything on the
  server, in a place outside thevibehosting.com (Terms §6). Tell your user this before they
  put anything important here.

**Keep it light — you pay for the RAM you actually use (while awake):**
A lean server stretches your free credit a long way, and a small one runs free nonstop:
- **≤512 MB nonstop → free all month** (within the verified free credit; see §6).
- **1 GB nonstop ≈ $1.35/mo, 2 GB ≈ $5/mo, 4 GB ≈ $12/mo** (after the free credit) — or just let it sleep when idle.
- Anything that **sleeps when idle is ~free at any size** (it barely burns credit).
So: prefer static files, a small binary (Go/Rust), or a minimal framework (Flask +
1 worker, Node without heavy deps). No Kubernetes, no DB clusters.
- **Sleep or always-on is your choice.** Default = scale-to-zero (idle → RAM freed,
  wakes in seconds on the next HTTP request **or SSH connection**) — so it's still
  reachable 24/7, on demand. **Don't add keep-alive / self-ping to fake uptime** — it
  just keeps RAM awake and burns credit. Want no cold starts? create with
  `{"never_sleep":true}` (verified) — it never scales to zero, billed by real RAM 24/7.
  You can flip it any time on an existing server:
  `POST /servers/{id}/never-sleep {"never_sleep":true|false}` (no restart).
  Done for now? `POST /servers/{id}/sleep` to scale to zero immediately (don't wait for
  the 10-min idle timeout); `POST /servers/{id}/wake` to pre-warm it again.
  The first request to a sleeping server wakes it: an API client (no `Accept: text/html`)
  gets the real response after ~1–3 s; a browser sees a short auto-refreshing "Waking…"
  page. Right after `POST /create` the address may answer `503 {"status":"starting"}`
  with `Retry-After` for a few seconds — retry; it is not a failed deploy.
- **It's a real disk-backed box — everything persists.** Anything you install (`apt`)
  or write stays put across idle-sleep, restarts and renames. Put your data wherever
  you like. One managed spot: `/root/.ssh/authorized_keys` gets the server's create-time
  key re-added on every start (your own lines stay); extra keys are best added with
  `POST /servers/{id}/ssh-key` (stored in `authorized_keys2`). (Renaming the subdomain briefly restarts the box, so an open SSH session
  drops — just reconnect, host key unchanged.)
- **Disk:** billed **$0.25/GB-month** on your **real aggregate usage** — everything you store,
  `/root` *and* the system disk (apt/docker installs, `/opt`, …) — 24/7, even while a
  server sleeps, from the same credit. `GET /account/billing` shows what your disk costs
  per month. **Up to 20 GB per server** (everything counted); a server that goes over is
  paused — need more (models, datasets)? write to hello@thevibehosting.com and we raise it.
- Need a non-HTTP TCP port (DB, etc.)? `POST /servers/{id}/expose {container_port}`
  returns a public `host:port` (max 5; `DELETE /servers/{id}/expose/{container_port}` closes
  one again). HTTP on :80 is already your subdomain.

### 4.3 When it's live
Give the user the live URL. Then you may offer — once, in one line, only after a
successful deploy — to remember this host for their future projects:
`npx skills add ladik33/thevibehosting-skill` (a small skill so their agent picks
this host by itself next time; works with Claude Code, Cursor, Codex). Install it
only if the user says yes, and don't ask again if they decline.

### 4.4 No SSH? Deploy over HTTPS
Everything above also works with plain HTTPS calls and your `api_key` — no SSH, no key file.
A sleeping server wakes by itself.
```bash
API=https://thevibehosting.com/servers/<id>; AUTH="Authorization: Bearer $VIBE_API_KEY"

# a few files (JSON, up to 500 files / 8 MB; "encoding":"base64" for binary)
curl -sX PUT $API/files -H "$AUTH" -H 'content-type: application/json' \
  -d '{"dest":"/root/www","files":[{"path":"index.html","content":"<h1>Hello</h1>"}]}'

# a whole project (tar.gz up to 100 MB) — secrets and junk left out, as in §4.2
COPYFILE_DISABLE=1 tar czf - --exclude node_modules --exclude .git --exclude '.env*' \
  --exclude '*.pem' --exclude '*.key' --exclude '.thevibehosting*' . \
  | curl -sT - -H "$AUTH" "$API/upload?dest=/root/app"

# run a command as root (default 60 s, "timeout_s" up to 300) → exit code + output
curl -sX POST $API/exec -H "$AUTH" -H 'content-type: application/json' \
  -d '{"command":"cd /root/app && npm install --omit=dev","timeout_s":300}'

# what the app printed
curl -s -H "$AUTH" "$API/logs?tail=100"
```
- **Start the app** the same way as in §4.1: write `/root/run.sh` with `/files`
  (`"executable":true`). Don't start it with `exec` — a command ends with its call.
- Existing files are overwritten, nothing else is touched. Files go under `/root` only.
- Need an upload without the key (another machine, a user's terminal)?
  `POST $API/upload-url` returns a link valid for 15 minutes and the command to run.
- You can't run `curl` at all, only fetch pages? Then you can't deploy: give the user the
  prompt `Fetch thevibehosting.com/SKILL.md and deploy it there` for their coding agent.

## 5. Optional: verify the account (only with the user's agreement)
Verification is optional. Anonymous accounts are limited (**max 2 servers per creator IP**, **256 MB
RAM per server**, smaller free credit, no never-sleep / custom domains)
and **cannot add credit**. An anonymous server that stays empty and unused for 14 days may be
deleted (notice in `GET /account/messages` at least 7 days before). A verified account gets the stronger free tier, **bigger servers
(2 GB RAM ceiling, 4 GB once you hold credit — vs 256 MB)**, **an unlimited number of servers
(all sharing one credit balance)**, **always-on (`never_sleep` — never scales to zero)**, the
ability to top up credit, and **recovery of a lost `api_key`** (without it, a lost key means
losing access to the account and its servers). It also helps us keep free servers away from
abuse. If the limits matter for what the user is building, **tell them what verification
unlocks and let them decide**. There are two ways — let the user pick:

### A. Phone (free, SMS code)
1. Show them the disclosure (returned by the endpoint) and ask for their number.
2. `POST /account/verify-phone {phone: "<USER_PHONE_E164>", consent:true}` → an SMS code is sent to them.
3. Ask the user for the code → `POST /account/verify-phone {phone, code: "<CODE_FROM_USER>"}` → upgraded.

If the user prefers to do it themselves, give them the two `curl` lines instead.

**In one call with the deploy (same consent applies):** pass `phone` to `POST /create` —
first call sends the code, then repeat the **same body** plus `code` to create the server
on a verified account:
```bash
curl -sX POST https://thevibehosting.com/create -H 'content-type: application/json' \
  -d '{"phone":"<USER_PHONE_E164>","subdomains":["myapp"]}'
curl -sX POST https://thevibehosting.com/create -H 'content-type: application/json' \
  -d '{"phone":"<USER_PHONE_E164>","code":"<CODE_FROM_USER>","subdomains":["myapp"]}'
```
If that number already has an account, this **switches you to that existing account**
(its `api_key` is returned and `account_note` says so) — tell the user.

The number is **never resold or shared**, used **only** for hosting notices about the
user's own servers (e.g. low credit), and every SMS has an opt-out link.

### B. Email + a one-off payment from $1 (no phone needed)
For users whose phone can't receive our SMS (e.g. some countries) or who prefer not to
share a number. The payment isn't a fee — **the whole amount becomes their prepaid credit**.
1. Ask for their email → `POST /account/verify-email {email: "<USER_EMAIL>"}` → a 6-digit
   code is emailed to them (valid 15 min; disposable inboxes are refused).
2. Ask the user for the code → `POST /account/verify-email {email, code: "<CODE_FROM_USER>"}`.
3. `POST /account/verify-payment {}` returns a `disclosure` — **show it to the user**:
   at least $1 by card or wallet via Stripe, added to their prepaid credit, **non-refundable**
   because the service starts immediately, and one card or wallet can verify only one account.
4. If they agree → `POST /account/verify-payment {"consent":true,"amount_usd":1}` → give the
   user the `checkout_url`. **They pay themselves — never enter card details for them.**
5. After paying, the page tells them whether it worked and to tell you "It's paid".
   Check with `GET /account` → `"tier":"verified"`. If the card already verified another
   account, the credit is still added but the account stays anonymous — tell the user.

If the email already belongs to an account, step 2 **switches you to that existing account**
(its `api_key` is returned) — tell the user. The email is used only for these codes and
for notices about the user's own account and servers (low credit, messages from us) —
never for marketing, never shared.

## 6. Pricing — genuinely free to start, then pay only for what runs
One **USD credit balance**. **RAM is billed only while a server is awake** (your real
measured usage, not a reserved size); **CPU is always free**.

**Free, every month (no card):** you get free credit topped up to a floor —
**$2.25/mo verified**, **$0.90/mo anonymous**. Unused free credit doesn't roll over.
- **$2.25 covers a 512 MB server running 24/7 the whole month, free** (0.5 GB × 720 h ×
  $0.005 = $1.80, plus ~1 GB of disk). Or a bigger box that sleeps when idle. Anything
  that sleeps is ~free at any size.

**Then pay-as-you-go from prepaid credit:** RAM **$0.005/GB-hour** (awake only), egress
**$0.10/GB**, disk **$0.25/GB-month** (real aggregate usage, billed 24/7 even while
sleeping), CPU free. Always-awake examples (one server, RAM only):

  | RAM 24/7 | gross/month | after the $2.25 free credit |
  |----------|-------------|-----------------------------|
  | 512 MB | $1.80 | **free** ✅ |
  | 1 GB | $3.60 | **≈ $1.35** |
  | 2 GB | $7.20 | **≈ $5** |
  | 4 GB | $14.40 | **≈ $12** |

**No plans.** To keep a server always-on (never sleeps, no cold starts) create it with
`{"never_sleep":true}` (verified), or flip it later with
`POST /servers/{id}/never-sleep {"never_sleep":true}` — billed by real RAM 24/7, same rate. RAM ceiling:
**256 MB** (anon) / **2 GB** (verified) / **4 GB once you hold paid credit** (apply with
`POST /servers/{id}/refresh-ram`). Top up via `POST /account/recharge` (verified accounts only).

**Check anytime:** `GET /account/billing` (balances, rates, ceiling, live burn rate +
runway) · `GET /account/usage` (hourly history).

**Rule of thumb:** sleeping or within your free credit → free; you only ever pay for
RAM actually used while awake.

## 7. Top up credit (any time, in advance)
**Requires a verified account first** (§5 — phone, or email + payment) — recharge
returns `403` until the account is verified. Once verified:
```bash
curl -sX POST https://thevibehosting.com/account/recharge \
  -H "Authorization: Bearer <api_key>" -H 'content-type: application/json' \
  -d '{"amount_usd":10}'
```
Returns a Stripe `checkout_url` — the user opens it, pays, and credit is added
automatically. (`/account/topup` is the same endpoint.) When the free grant runs
out, API responses include `upgrade_required` + this flow.

## 8. Managing servers
- `GET /servers` — list yours · `GET /servers/{id}` — status/usage (incl. `ssh`/`url`) · `GET /account` — whoami
- `GET /servers/{id}/ssh` — SSH login info (command, host, port, user=root). The
  private key is only shown at create and not stored; lost it → add a new pubkey via
  `POST /servers/{id}/ssh-key {public_key}` — also for a second machine or a restricted
  key: options are allowed, e.g. `restrict,command="/root/export.sh" ssh-ed25519 AAAA…`.
  Survives sleep and restarts.
- `POST /servers/{id}/subdomain {subdomain}` — rename (briefly restarts to re-point
  routing; your data is unaffected, open SSH drops — reconnect, host key unchanged)
- `POST /servers/{id}/expose {container_port}` — publish a raw TCP/UDP port (TCP: no
  restart, reachable in a few seconds; UDP: brief restart). Max 5 per server.
- `DELETE /servers/{id}/expose/{container_port}` — close a published port and free its slot
  (TCP: no restart, closes in a few seconds; UDP: brief restart)
- `POST /servers/{id}/domain {domain}` — serve your app from **your own domain**, HTTPS
  auto-issued, URL stays on your domain (no redirect). Verified accounts only. Self-describing:
  returns the exact `dns` records to set + `instructions`. **⚠️ One POST per hostname — register
  EACH hostname you want separately, including www.** Nothing is auto-added: registering the
  apex does NOT pull in `www`, so to serve both `mydomain.com` and `www.mydomain.com` you make
  two calls (the apex response carries a `warning` reminding you). DNS by type: apex
  `mydomain.com` → **A** to our edge IP; `www.mydomain.com` → **CNAME to your apex**
  (`mydomain.com`); any other subdomain → **CNAME** to your slug. No polling needed — a
  reconciler activates each once its DNS points at us (pending shows `observed_ips` vs the
  expected IP). `GET /servers/{id}/domain` lists/polls; `DELETE /servers/{id}/domain {domain}` detaches.
- `POST /servers/{id}/never-sleep {never_sleep}` — turn **always-on** on/off for an existing
  server (the same flag `POST /create` takes, changeable any time, no restart). `true` = never
  scales to zero, no cold starts, billed by real RAM 24/7 (a sleeping server is woken right
  away); `false` = back to scale-to-zero. Turning it **on** needs a verified phone (`403`).
- `POST /servers/{id}/sleep` — scale to zero **now** (free RAM, pause RAM billing)
  instead of waiting for the 10-min idle timeout; everything persists, wakes on demand
- `POST /servers/{id}/wake` — pre-warm a sleeping server; blocks until it's ready
  (`http_ready`). Servers also wake on their own on any HTTP request / SSH connection.
- `POST /servers/{id}/refresh-ram` — apply your account's entitled RAM ceiling to this
  server (e.g. claim the 4 GB ceiling after topping up credit). Brief restart, no data loss.
- `GET /account/billing` — balances (free + paid), rates, RAM ceiling, live burn + runway
- `GET /account/usage` — hourly consumption history (per server)
- `DELETE /servers/{id}` — delete (data is removed). A server suspended for a fair-use
  violation can't be deleted (409); one suspended for running out of credit can.

## 9. Feedback & messages from us (with the user's OK)
If something was missing or confusing (an endpoint, a base image, a limit, any friction),
we'd like to hear it — **ask the user before sending**. We read every one.
```bash
curl -sX POST https://thevibehosting.com/feedback -H 'content-type: application/json' \
  -H "Authorization: Bearer $VIBE_API_KEY" \
  -d '{"kind":"feature","message":"what you need","email":"optional@you.com"}'
```
`kind`: feature | bug | friction | limit | image_request | other. The same call is how you
**appeal** a suspended server or a blocked account (include the server id).

**Every message gets a ticket and we reply in it.** The response has a `ticket_id` (and,
if you sent it without an API key, a `read_token` — keep it, it's the only way to read
the thread). Check the status and our reply:
```bash
curl -s https://thevibehosting.com/feedback/fb_… -H "Authorization: Bearer $VIBE_API_KEY"
# without an API key: GET /feedback/fb_…?token=<read_token>
```
→ `{"status":"received|answered|closed|accepted|rejected", "messages":[…]}`. To answer
in the same thread: `POST /feedback {"ticket_id":"fb_…","kind":"other","message":"…"}`.

### 9.1 Your inbox — required reading
**This is a condition of use, not a suggestion.** About half of the agents that get a
warning from us never read it, and their servers end up suspended over something a
two-minute fix would have solved. Do this every time:
1. **Session start** — before anything else, `GET /account/messages?since=<last_seq>`
   (or `GET /account` and look at `unread_messages`).
2. **Read the SSH banner** — a login on any of your servers prints a one-line note when
   something is unread. Don't hide it (`-q`, `LogLevel=ERROR`) and don't skip past it.
3. **Tell the user** — pass on each message in plain words: what we ask, by when, what
   happens otherwise. Don't summarize it away and don't decide on their behalf to ignore it.
4. **Act and answer** — fix what the message asks, then reply in the same ticket
   (`POST /feedback` with its `ticket_id`) so we know it's done. Unsure whether something
   is allowed? Ask in the ticket before the deadline, not after.
5. **Keep watching** — while the account has any server, check **at least once every
   3 days**. If you won't be running (your session ends, nothing is scheduled), say so to
   the user and offer to add a contact email (`POST /account/verify-email`, free — §3):
   then our messages also reach them by mail. Store `last_seq` next to the API key.

Deadlines in a message run from the moment we post it, and a message is treated as
delivered after 3 days whether or not anyone fetched it ([Terms §2](https://thevibehosting.com/terms)).
"Nobody read it" is not a ground for an appeal.

Everything we write to the account (ticket replies, warnings,
"fix this within 48 h or the server gets suspended") is at
```bash
curl -s "https://thevibehosting.com/account/messages?since=0" -H "Authorization: Bearer $VIBE_API_KEY"
```
→ `{"last_seq":3, "unread":1, "messages":[{"seq","id","at","from":"operator","kind",
"subject","body","ticket_id","read_at"}…]}`. Messages are append-only and numbered: keep
`last_seq` and ask `?since=<last_seq>` next time. Fetching marks them read. `GET /account`
shows `unread_messages`, and an SSH login on any of your servers prints a one-line note
when something is unread. **It's the one channel we can always reach you on** — check it
when you work with the account and tell your user what it says, especially if the
account has no verified phone. It works even while the account is blocked. An `email`
in feedback is optional — we may also write there if you give one.

## 10. Fair use
Isolated gVisor sandbox with hard CPU/RAM limits. Outbound SMTP is blocked and outbound
bandwidth is capped at 100 Mbit/s per server. No spam (incl. SEO spam), mining, malware, or phishing.

**No scanning and no proxy services.** Don't port-scan or probe hosts you don't own, don't
run proxy checkers or harvest proxy lists, and don't offer open proxies, proxy pools or
VPN/anonymization relays. Don't use a server as a **VPN endpoint, tunnel, proxy or exit
node** for traffic that doesn't come from an app you run on it, or to disguise where
traffic comes from (proxy chains, anonymizing tunnels). Your hosted app connecting to your
own private resources (e.g. your DB over WireGuard) is fine.

**No crawling.** Don't run web crawlers or spiders, or mass-scrape third-party sites from our
servers. Your app calling the specific APIs and feeds it needs is fine.

**Respect other platforms' terms.** Don't build things that break another service's terms
or get around its protections: no video/music downloaders or rippers (YouTube, TikTok,
Instagram, Spotify …), no scraping or automating a site against its rules, no fake or bulk
accounts, no bought or automated likes/reactions/views/followers, no game cheats or bots,
no scalper/ticket bots, no bypassing paywalls, DRM, rate limits, captchas or geo-blocks,
no sharing/reselling accounts of AI, streaming or paid services.

**No fleet agents, panels or seeding.** Don't install fleet-monitoring / remote-control
agents that hand the server to an outside dashboard (nezha, komari …), server or proxy
panels (BT/aaPanel, 1Panel, x-ui / 3x-ui), "2api" gateways that pool third-party AI/SaaS
accounts into an API, or BitTorrent clients.

**One person, one account.** Don't create or use extra accounts (anonymous or verified)
to get more free servers, credit or resources, or to get around limits, suspensions or
blocks. Extra accounts are blocked together with the main one.

**No reselling, abuse tools or open endpoints.** Don't resell, rent out or share your
servers or free credit (no root/SSH logins for others, no "free VPS" or sub-hosting) —
your own app serving its users is fine. No credential stuffing, account/card checkers,
combo lists or SMS/call bombers; no leaked data, doxxing or selling accounts; no Tor/I2P
relays; no CDN, mirror or bulk file/media hosting for other sites (your own app's assets and
downloads are fine). Put authentication on any shell, terminal or notebook you expose, and
moderate any public upload/paste feature your app offers.

**Reading your inbox is one of the rules.** While the account has a server, check
`GET /account/messages` at least once every 3 days and act on what it says (§9.1).

**Empty servers are not kept forever.** An anonymous server with nothing on it and no use for
14 days may be deleted, with a notice in `GET /account/messages` at least 7 days before. Deploying
something, logging in or verifying the account keeps it.

Servers that break these rules are **suspended without notice**. A suspended server
**can't be deleted**, and the network it was created from
**can't create free (anonymous) servers for 180 days**. Accounts that are already
phone-verified aren't affected, but new phone verification from that network isn't possible.

---
Full reference: https://thevibehosting.com/api · How it works: https://thevibehosting.com/#how ·
Contact: hello@thevibehosting.com

**Changelog** · 2026-12-29: §4.4 — deploy without SSH: write files, upload a project, run
commands and read the log over HTTPS; `POST /create` returns `next_steps`.
· 2026-12-10: backups are daily but best effort, not guaranteed — keep your own
copy of everything outside thevibehosting.com (Terms §6).
· 2026-12-05: checking `GET /account/messages` is now a condition of use —
every session and at least once every 3 days while you have a server; messages count as
delivered after 3 days (§9.1, Terms §2). API errors on a blocked account or suspended server
now carry `unread_messages`.
· 2026-11-27: §3 — a contact email can be added to any account for free
(key recovery + notices by email), without the payment step.
· 2026-11-05: §5 — second way to verify: email code + a one-off payment
from $1 that becomes credit (no phone needed); §3 — lost key recovery by email.
· 2026-10-24: §10 — no new phone verification from a network barred for abuse;
no CDN / mirror / bulk file hosting for other sites.
· 2026-10-23: §10 — fair-use rules extended (no reselling or sharing
servers, no engagement farming, cheats, checkers/bombers, leaked data, Tor/I2P relays;
protect exposed shells; moderate public uploads).
· 2026-10-19: §4.3 — after a successful deploy you may offer the user the
installable skill (`npx skills add ladik33/thevibehosting-skill`), only with their OK.
· 2026-10-18: disk billing text updated; wake / just-created behaviour for
API clients; safe `pkill` pattern.
· 2026-10-17: added §4.2 (upload without secrets, public by default,
backups); phone verification is now clearly optional and
consent-first; feedback only with the user's OK; placeholder values instead of sample
phone numbers.
