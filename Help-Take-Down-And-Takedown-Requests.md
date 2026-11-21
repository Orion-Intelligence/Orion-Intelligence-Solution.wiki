← [Tenant Homepage, Alerts, And Notifications](Help-Tenant-Homepage-Alerts-And-Notifications) · [Help Manual](Help-Manual) · [Custom Alert Creation](Help-Custom-Alert-Creation) →

## Overview

Domain and web takedowns with abuse-contact evidence capture, social profile takedowns (automated submission for supported platforms, official portals for the rest), the takedown review queue for root administrators and primary-tenant maintainers, accept, reject with a reason, retry of failed captures, the tenant mail account requirement, and Takedown Mail conversations with abuse contacts.

**Search terms:** take down, takedown, initiate takedown, report takedown, social takedown, impersonation takedown, abuse email, takedown request, retry takedown, takedown mail, mailbox needs activation, reject takedown.

## Navigation

Compromise Monitoring report > `Initiate Takedown`; Profile > Takedown Requests (`/dashboard/profile/take-down`); `Takedown Mail` (`/dashboard/profile/take-down-mail`).

## Quick answer

Open an eligible report and select `Initiate Takedown`, then use the `Domain / Web` tab to capture evidence for a review request, or the `Social Takedown` tab to report an impersonating profile. Reviewers accept a pending request to email the abuse contact, reject it with a reason, or retry a failed capture. Replies appear on the `Takedown Mail` page.

## Steps

  1. Open a Compromise Monitoring report with a target URL and select `Initiate Takedown`, or select `Report` on the Take Down page and enter a target URL.
  2. On `Domain / Web`, add an optional custom email note and select `Report takedown`. Wait while Orion captures evidence and finds the abuse contact.
  3. For an impersonating social profile, open `Social Takedown`, choose the platform, and either fill in the fields and select `Launch Automated Takedown` (automated platforms) or use `Open Report Form` and the shown abuse email (manual platforms).
  4. Reviewers open Profile > Takedown Requests, search or filter by date and status, and use `View` to inspect the evidence.
  5. Select `Accept` on a pending request to email the abuse contact, `Reject` to close it with a required reason, or `Retry` on a failed request to capture fresh evidence.
  6. Open `Takedown Mail` to read replies from abuse contacts and select `Reply` to answer.

## Troubleshooting

- `Accept` disabled or `Mailbox Needs Activation`: the tenant mail account must be activated before abuse emails can be sent. Reject and retry still work.
- `Takedown request not created`: no abuse contact was found or capture failed. The request is still recorded as failed; a reviewer can retry or reject it.
- "A takedown request already exists for this domain": only one domain request per domain per tenant is allowed.
- "Please enter a valid profile URL.": the social profile URL must belong to the selected platform and point to a profile.
- Reddit and YouTube social takedowns need a captured session for that platform.
- Review access: root administrators see every request but can decide only root-owned ones; primary-tenant maintainers decide requests from their tenant and its sub-tenants.

Full instructions are in [Take Down](Profile-Tenant-and-Alert-Workflows#take-down).

---

← [Tenant Homepage, Alerts, And Notifications](Help-Tenant-Homepage-Alerts-And-Notifications) · [Help Manual](Help-Manual) · [Custom Alert Creation](Help-Custom-Alert-Creation) →
