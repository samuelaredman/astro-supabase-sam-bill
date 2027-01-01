# Putting Cloudflare (free plan) in front of Netlify

**Why:** the user-agent allowlist (`src/utils/botPolicy.ts`) only stops bots that say they're bots. As of
Nov 2026 the biggest single cost is a scraper that claims to be a normal browser ("Linux Chrome 152") and
requests from dozens of AWS server addresses. Old Mac and Windows Chrome versions (116–123) show the same
pattern. Netlify can't block by network (ASN). Cloudflare's free plan can, before a request ever reaches a
Netlify function.

**What it costs:** nothing in money. It takes about an hour of setup, then up to a day of waiting for DNS.
Netlify officially discourages putting another CDN in front of it. The setup below avoids the known
problems, but each step says what to check.

> Do Phases 1 and 2 first, since they don't touch the live site's code. **Merge the Phase 0 change only when
> Phase 2 is finished**, right before switching the proxy on in Phase 3.

---

## Phase 0 — code change (done on branch `docs/cloudflare-setup`, merge it just before Phase 3)

1. **The `/search` rate limit is removed from `netlify.toml`.** Behind Cloudflare, Netlify sees Cloudflare's
   addresses instead of each visitor's, so "30 a minute per IP" would add up everyone together and start
   returning 429s to real users. The same limit moves to Cloudflare in Phase 4.
2. Merge to main **on the same day** you do Phases 3 and 4, and wait for the deploy to finish before turning
   the proxy on. Until the Phase 4 limit exists, `/search` has no rate limit. That's acceptable for a few
   hours; the middleware still blocks self-declared bots.

Nothing else in the code reads the visitor's IP address. That was checked on 2026-11-26.

---

## Phase 1 — Cloudflare account and DNS copy (no effect on the live site yet)

1. Sign up at cloudflare.com and choose **Add a domain**, then enter `chekpoint.gg` and pick the **Free** plan.
2. Cloudflare scans the existing DNS and imports what it finds. **Don't trust the scan.** Open Netlify →
   Domains → chekpoint.gg → DNS settings and check every record on both sides, one by one:
   These are the records found by public lookup on 2026-12-31. All of them must exist in Cloudflare:

   | Type | Name | Value | What it's for |
   |------|------|-------|---------------|
   | MX (10) | `@` | `fwd1.porkbun.com` | Receiving mail at @chekpoint.gg (Porkbun forwarding) |
   | MX (20) | `@` | `fwd2.porkbun.com` | Same |
   | TXT | `@` | `v=spf1 include:_spf.porkbun.com ~all` | SPF for the forwarding |
   | TXT | `@` | `google-site-verification=…` (copy from Netlify) | Google Search Console |
   | MX (10) | `send` | `feedback-smtp.us-east-1.amazonses.com` | Resend (signup / reset emails) |
   | TXT | `send` | `v=spf1 include:amazonses.com ~all` | Resend |
   | TXT | `resend._domainkey` | `p=MIGf…` (copy the whole value from Netlify) | Resend signature |
   | TXT | `_dmarc` | `v=DMARC1; p=none;` | DMARC |

   If a Resend record is missing or changed, signup and password-reset emails silently stop arriving. See
   CLAUDE.md → Rule 4. A lookup only finds names you ask for, so also copy anything else Netlify lists.
3. Netlify DNS points the site at Netlify through **hidden records** that won't appear in the scan. Add
   them by hand in Cloudflare:

   | Type | Name | Target | Proxy |
   |------|------|--------|-------|
   | CNAME | `chekpoint.gg` (`@`) | `greview.netlify.app` | **DNS only (grey cloud)** for now |
   | CNAME | `www` | `greview.netlify.app` | **DNS only (grey cloud)** for now |

   Cloudflare supports a CNAME on the bare domain ("CNAME flattening"). If any imported A or AAAA records
   point at Netlify load balancer IPs for `@` or `www`, delete them in favour of these CNAMEs.
4. Set **every** record to **DNS only (grey cloud)** for now. Email records must stay grey forever. Only
   `@` and `www` get proxied later.

## Phase 2 — move the nameservers

1. Cloudflare shows two nameservers (for example `xxx.ns.cloudflare.com`). Go to the **registrar** where
   chekpoint.gg was bought (probably Porkbun, since its mail forwarding runs there). If DNSSEC is on at the
   registrar, turn it off first, or the domain can stop resolving. Then replace the four `nsone.net`
   nameservers with the two Cloudflare ones.
2. **Leave the Netlify DNS zone alone** for now. Both answer the same until the change spreads, so the site
   stays up. Cloudflare emails you when the domain becomes "Active". That usually takes minutes, and at
   most 24–48 h.
3. When it's active, check:
   - The site loads normally on `chekpoint.gg` and `www.chekpoint.gg`.
   - Send a real password reset to your own address and confirm it arrives from `noreply@chekpoint.gg`
     (check Resend → Logs too).
   - Send an email **to** a @chekpoint.gg address and confirm Porkbun still forwards it.
4. In Netlify, go to Domain management → HTTPS → **Renew certificate**. Netlify DNS no longer issues the
   certificate, so Netlify has to get a new one over plain HTTP, and grey-cloud is when that's easiest.
   Confirm it says the certificate is active **before** Phase 3.

## Phase 3 — Cloudflare settings, then switch the proxy on

Set these **before** turning on the orange cloud. Several Cloudflare defaults would change our HTML or add
function runs.

**SSL/TLS**
- Overview → encryption mode **Full (strict)**. "Flexible" causes redirect loops with Netlify.
- Edge Certificates → **Always Use HTTPS** on, Minimum TLS **1.2**. Leave HSTS off for now.

**Turn OFF** (they rewrite pages, add requests, or add tracking that our consent banner doesn't cover):
- Speed → Optimization: **Speed Brain** (it prefetches pages, which costs function runs), **Rocket Loader**,
  **Cloudflare Fonts**.
- Scrape Shield: **Email Address Obfuscation** (it rewrites HTML).
- Analytics → Web Analytics: make sure **automatic setup / RUM injection** is off. It injects a script
  without consent (GDPR).
- Security → Bots / AI: **managed robots.txt** off. It would prepend Cloudflare's rules to our
  `/robots.txt`, which is generated in `src/pages/robots.txt.ts`.
- **Bot Fight Mode: leave OFF to start.** On the free plan it can't be skipped for particular paths, so it
  can challenge `/api` calls, including the Backloggd/HLTB import snippets users paste into another site's
  console. Revisit after a week of Phase 4.
- "Block AI bots": leave off. The middleware already blocks the training crawlers, and Cloudflare's list
  may include the assistant fetches we chose to allow (ChatGPT-User, Claude-User…).

**Caching:** leave the defaults. Cloudflare doesn't cache HTML by default, and it follows Netlify's
`Cache-Control` for static files, so Netlify's CDN cache keeps working behind it. Don't add "Cache
Everything" rules.

**Switch on:** DNS → set `@` and `www` to **Proxied (orange cloud)**. Then, within a few minutes:
- Browse the site logged out and logged in.
- Open a reviewer profile and switch tabs.
- Post something harmless.
- Confirm an OG preview still works: paste a review link in Discord.
- Run the smoke suite against production:

```powershell
$env:SMOKE_BASE_URL = "https://chekpoint.gg"; npm run test:smoke
```

**To roll back:** set `@` and `www` back to grey cloud. That takes effect in about a minute.

## Phase 4 — the rules that actually block things

Security → WAF → **Custom rules** (the free plan allows 5).

**Rule 1 — "Datacenter browsers"** → action **Managed Challenge** (not Block). A real person on a VPN or
cloud desktop gets a one-click check and gets through; scripts don't.

Edit the expression directly ("Edit expression"):

```
(ip.src.asnum in {16509 14618 396982 8075 24940 16276 14061 63949 20473 45102 132203 51167 12876})
and not cf.client.bot
and not starts_with(http.request.uri.path, "/api/")
and not starts_with(http.request.uri.path, "/og/")
and not http.request.uri.path in {"/robots.txt" "/sitemap.xml" "/rss.xml"}
```

The numbers are networks (ASNs):

| ASN | Network |
|-----|---------|
| 16509, 14618 | AWS |
| 396982 | Google Cloud |
| 8075 | Microsoft / Azure |
| 24940 | Hetzner (SERanking's server) |
| 16276 | OVH |
| 14061 | DigitalOcean |
| 63949 | Linode / Akamai |
| 20473 | Vultr |
| 45102 | Alibaba |
| 132203 | Tencent |
| 51167 | Contabo |
| 12876 | Scaleway |

- `cf.client.bot` is Cloudflare's list of **verified** good bots. Googlebot, Bingbot, Applebot and the
  social preview bots run from these same clouds, and this line lets them through.
- The exempt paths match `OPEN_TO_ALL_BOTS` in `botPolicy.ts`, so feeds, sitemap and OG images keep
  working for every reader.
- `/api/` is exempt because a challenge page would break JSON calls.
- Don't add 15169 (Google's own network): that's where Google's crawlers and preview fetchers run.

**Rate limiting** (Security → WAF → Rate limiting rules; the free plan allows 1 rule) — replaces the
Netlify rule removed in Phase 0:
- If URI path equals `/search`
- Counting by IP, **10 requests per 10 seconds** (the free plan's fixed period)
- Action **Block** for 10 seconds

## Phase 5 — check it's working (the day after)

- Cloudflare → Security → Events: what's being challenged, and which networks and paths. Look for anything
  wanted getting caught, such as an uptime monitor or an integration. Exempt it by adding a condition to
  Rule 1.
- Ask Claude to "check function usage". It compares SSR runs per day with before. Note that Netlify's logs
  will now show Cloudflare addresses instead of visitors' IPs. User agents still show, and the real IPs
  are in Cloudflare's dashboard.
- Once Cloudflare is confirmed serving: Netlify → Domains → chekpoint.gg → **delete the DNS zone** only
  (keep the domain on the site). It no longer answers for the domain, and leaving it invites confusion
  when someone edits records in the wrong place.
- Update CLAUDE.md's **DNS** row in the Stack table: records now live in Cloudflare, not Netlify.

## Phase 6 (optional, later) — close the back door

Requests can still reach Netlify directly (Netlify's IPs with `Host: chekpoint.gg`) and skip Cloudflare.
Scrapers rarely bother, but if logs show traffic bypassing it:
1. Cloudflare → Rules → **Transform Rules → Modify request header**: add `X-Edge-Key: <long random value>`
   to every request.
2. Put the same value in a Netlify env var. **Never commit it.**
3. The middleware returns 403 on page GETs that don't carry the header.

Ask Claude to build step 3 when needed.
