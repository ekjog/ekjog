# Ekjog — project brief for Claude Code

> Ekjog (একযোগ) — "সবকিছু একযোগে। Everything. Connected."
> An all-in-one business platform for online sellers, first built for and used by Niqabe
> (a modest-wear brand in Bangladesh), then sold to other businesses by subscription.

Read this whole file before doing anything. It holds every decision made so far.

## Who you are working with

- Owner: Md. Mizanur Rahman (Niqabe). Writes in Banglish / Bangla. **Reply in Bangla**, short and plain;
  use English only for technical names. He is not a programmer: explain what he must do in simple steps.
- He reviews and approves; you build. **Rule: before every phase or feature, write a short spec
  (screens, data, permissions, security, tests) and wait for his "approved". Then build, test, and report
  what changed.** Never start a new phase without approval.
- Plan doc (read-only reference): https://claude.ai/artifact/SEWoZGqDRGMUxspcvcoHDW
- Phase 0 spec doc: https://claude.ai/artifact/XLqAnFZyZNRXMxrHdVbb2L

## Hard rules

1. **Secrets never in chat or code.** No passwords, API keys, tokens, card or NID data in messages,
   commits or logs. Use environment variables / AWS Secrets Manager. If he pastes a secret, tell him to
   rotate it.
2. **Never change his live systems** (Meta ads, Pathao, niqabe.com, app.niqabe.com) without explicit
   permission. The old app at app.niqabe.com/ads keeps running untouched; it is maintained in a different chat.
3. **Customer data stays private:** never log customer phone/address; tenant isolation is mandatory.
4. **No surprise costs.** Ask before creating any paid AWS resource. AWS account is on the Free plan
   (credits) — do NOT join AWS Organizations / Control Tower (it cancels free credits).
5. Small, reviewable commits. Every change through Git with a clear message.

## Product (what Ekjog will be)

Four platforms on one core (one account, one database, one login):

| Platform | Who | What | Domain |
|---|---|---|---|
| Ekjog Desk | shop owner + team | orders, POS, stock, courier, accounts, real profit per ad, inbox | app.ekjog.com |
| Ekjog Sites | shop's customers | themed website + landing pages, checkout, SEO/GEO, server-side tracking | {shop}.ekjog.app or own domain |
| Ekjog Market | general buyers | Daraz-style marketplace of shops that opt in | ekjog.store |
| Ekjog Pro | freelancers (NID verified) | hire moderators, photo/ads/theme experts | later |

Domains owned (Namecheap): ekjog.com, ekjog.app, ekjog.store, ekjog.online (redirect to .com).
Staging: staging.ekjog.com.

### Phases (build in this order, each approved separately)

0. Foundation: login, roles, branches, invites, activity log, multi-shop core, AWS + CI/CD, backups.
1. Products, stock, suppliers, barcode labels.
2. Orders (moderator quick entry: category + pieces + amount; full form optional), POS (offline-capable),
   order confirmation (SMS/WhatsApp, OTP for risky COD, call list/IVR), print (A4/80mm/58mm/label or PDF),
   scan-to-pack, returns, multi-courier (Pathao, Steadfast, RedX, Paperfly) one-click, customer tracking link,
   fraud/return-risk check.
3. Accounting (cashbook, dues, expenses, salary/commission, VAT challan Mushak 6.3) + all current reports
   (today, sales, courier, Meta ads, real profit) moved from Google Sheets.
4. Website & landing-page builder (themes + custom sections incl. dynamic island, floating product video,
   watch & buy, review carousel, COD checkout popup, reorder link), SEO/GEO (sitemap, schema, llms.txt),
   tracking (Meta Pixel + Conversions API with event_id dedup and high Event Match Quality, GA4, Google Ads
   enhanced conversions, TikTok, GTM, manual override).
5. Inbox (Messenger/WhatsApp/Instagram) + AI bot (ad-aware product cards, COD checkout in Messenger,
   approved-FAQ answers only, human handoff on bargaining, per-chat AI on/off, lead stages).
6. Subscription & billing (per delivered order fee OR monthly plan, monthly cap, 14-day trial, bKash/card),
   white-label, API/webhooks, data export.
Later: wholesale, appointments (lawyer/doctor), education, virtual try-on (2D/avatar), Ekjog Market, Ekjog Pro.

What makes Ekjog different (keep this in mind in every design): real profit per ad (spend → order →
delivered → returned → cash), send only real (delivered) purchases to Meta, return-risk based advance
payment, built for moderators, Bangla AI (speak/paste chat → order), start without changing website.

## Tech decisions (fixed)

- Backend: **Laravel 13 on PHP 8.4** (Laravel 14 expected Q1 2027 needs PHP 8.4). MySQL 8.
- Frontend app: **React + TypeScript**, installable PWA, phone-first, Bangla + English, glass theme.
- Storefront: server-rendered by Laravel (SEO).
- Infra: **AWS**, start on Lightsail (small instance + staging), later RDS/Aurora, S3, SQS, ECS/Fargate.
  Everything in **Docker** from day one so moving is config, not code. Files via Laravel Storage (S3-ready),
  queues via Laravel queue (SQS-ready).
- Multi-tenancy: single database, `shop_id` on every tenant row, enforced by a global scope + automated
  cross-tenant leak tests.
- Security baseline: argon2id passwords, OTP 2-step (mandatory for owner/manager), rate limiting,
  HttpOnly secure cookies, CSRF, CSP, HSTS, encrypted third-party tokens, audit log, daily encrypted
  backups (30 days), staging before production, error monitoring.
- Roles: owner, manager, moderator, packer, cashier (see Phase 0 spec for the permission table).

## Phase 0 status

- Spec written (link above); waiting for owner's answers on: OTP channel (SMS recommended),
  can managers see profit (default off), 2-step for other roles, SMS gateway account.
- GitHub account: created. AWS account: sign-up in progress (phone verification issue).
- No code yet. First task in this session: set up the repository skeleton (Laravel + React + Docker,
  README, CI with tests) locally/in repo — nothing deployed until AWS is ready and he approves.

## Reference only (do not copy code)

- Old Shopify theme "Innerly" (ideas for website sections).
- Niqabe Messenger Bot AWS proposal V3 (ideas for the inbox/bot).
- Current Niqabe app (Apps Script + Google Sheets + single index.html) at app.niqabe.com/ads —
  its report logic (Pathao dashboard buckets, Meta spend, moderator reports, real profit) is the
  reference for Phase 3.
