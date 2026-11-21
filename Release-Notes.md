**Orion Release 1.0.3.29**

**Release date:** November 21, 2026

## Overview

This release captures the work completed across the Orion ecosystem after the previous 1.0.3.9 changelog (September 26, 2026), up to November 21, 2026. It spans every repository: Orion Intelligence (backend and web client), Orion Dark Nexus, Orion Mail, Orion Micros, Orion Social, Orion Crawler (crawler, collector console and Orion Social extension), Orion Storage, Orion Tor2Web, Orion Sandbox, the new Orion Control panel, and the landing and documentation sites.

**How to read this document**

- Each product has its own part under a banner. New and changed capabilities come first, followed by a "Removed (for reference)" list.
- Bug fixes, security fixes and hardening are in the last part (SECURITY FIXES, HARDENING & IMPROVEMENTS), which ends with the open items: what is still left to do.
- Items that exist only in a working tree on November 21 are tagged [uncommitted]. Everything else is committed.
- 1.0.3.29 is the database version set by the newest migration.

## Added since the 1.0.3.28 notes (November 19-21)

- Tenant subscription billing through Stripe, with per-tenant Stripe keys, pricing, discounts, a Billing page and migration 1.0.3.29 (new section "Billing & Subscriptions").
- **LinkedIn as a full social automation platform:** session capture and verification, posting, ad monitoring, hate-speech monitoring and impersonation takedown, rewritten for LinkedIn's new page design and tested on a live account on November 21.
- APK security assessment in Micros (52 native rules merged with MobSF) and its Security Assessment view in the web client.
- **Theme palettes now recolour the whole web client:** 3,745 hardcoded colours in 213 client files follow the tenant palette.
- Identity Resolution keyword search for candidate profiles, and Orion Vault autofill on any website.
- Orion Social extension 0.6.12 to 0.6.21, and six social collector platforms restored (Instagram, TikTok, LinkedIn, Quora, Imgur, Douban) with 20 new leak-site scripts.
- Corrections to earlier counts and platform lists, 15 stale [uncommitted] tags removed, and three new closing sections: fixes made after the audit, audit entries whose behaviour changed, and open items.

## Featured

- **Kill Chain:** a new agentic offensive-security engine in Dark Nexus with a full design/run/report workspace in the AI client, 22 prebuilt scenarios, an autonomous hypothesis engine, and a conversational controller.
- Penetration-testing arsenal rebuilt from \~50 hand-coded modules into 286 declarative YAML specs (Active Directory/Kerberos, NetExec, brute-force, web exploit-proofs, IoT/OT, cloud and identity-federation attacks).
- **Marketplace intelligence:** a new underground-marketplace data source, index, search, consolidated results and heatmap category, fed by a new 412-script market collector family.
- **Tenant subscription billing:** subscription-managed tenants buy user seats and licence modules by card through Stripe, monthly or yearly, with immediate prorated upgrades, end-of-period downgrades, cancellation and receipts in a new Billing page; administrators and primary tenants set their own Stripe keys, prices and per-tenant discounts.
- **Identity Resolution:** two-profile impersonation analysis across 14 social platforms with scoring, an evidence matrix, keyword search for candidate profiles and automated takedown on 10 platforms.
- **Social automation on 15 platforms:** LinkedIn joins with session capture and verification, posting, ad monitoring, hate-speech monitoring and takedown.
- **Orion Vault:** a personal, browser-encrypted credential vault with recovery key, generator and extension autofill for case communications and, when switched on, any website.
- **Orion Mail:** self-destructing and password-protected mail, schedule/undo send, rich-text compose, an encrypted Storage drive, vacation responder, WKD key publishing, and full takedown-mail integration with Orion Intelligence.
- Authenticated vulnerability scanning in Micros with CVSS scoring, highlighted request/response evidence, custom Orion ZAP rules, TLS checks and a findings explorer with PDF export.
- **APK security assessment:** Android packages get a scored report from 52 native rules merged with MobSF results, with CWE, MASVS and OWASP Mobile references per finding.
- **Tenant theme palettes:** 20 colour palettes that now recolour every screen of the web client in dark and light mode.
- New standalone Orion Control panel for operating k3s crawler servers (live logs, pod health, env editor, terminal, build/deploy, stop/start).
- **Orion Storage:** a new encrypted, malware-scanned file service backing Mail, Kill Chain and Case Management.
- **Collector and extension expansion:** 643 new collector scripts (412 market, 105 social/forum, 80 news/tracking, 46 leak) and 1,017 new per-site extension resource modules, with HTML evidence snapshots for leak and forum records; the Orion Social extension moves from 0.6.5 to 0.6.21.
- **New and rebuilt public sites:** the Orion-Intelligence-Solution public repo and documentation, the DeepIntel.si landing site, and rebuilt Genesis and Orion Intelligence landing sites with full policy pages.

## Full release notes

The complete notes for every product, migration and new collector script are in [RELEASE.md](https://github.com/Orion-Intelligence/Orion-Intelligence-Solution/blob/main/RELEASE.md), and the release is published at [Releases](https://github.com/Orion-Intelligence/Orion-Intelligence-Solution/releases).
