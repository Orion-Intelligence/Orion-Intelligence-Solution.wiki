← [Orion Vault](Help-Orion-Vault) · [Help Manual](Help-Manual) · [User Management And Create New User](Help-User-Management-And-Create-New-User) →

## Overview

Current-tenant profile and configuration: tenant image, overview, licenses and quota, contact data, custom domain with DNS records and verification, custom webmail domain with mail DNS records, network (SMTP) configuration with verification, Slack and Jira alert integrations, the alert schedule, and privacy and access toggles for user profile visibility, Event Management, admin alert visibility, and parent-tenant alert visibility.

**Search terms:** tenant settings, tenant logo, custom domain, verify domain, CNAME, webmail, custom mail domain, MX record, SPF, SMTP, network configuration, Slack, Jira, alert schedule, user profile visibility, event management toggle, admin alert visibility.

## Navigation

Profile > Tenant Settings (`/dashboard/profile/tenant-settings`).

## Quick answer

Open Profile > Tenant Settings, change the section you need, and use that section's `Save changes`. A custom domain needs its DNS records in place and must show `Verified` before custom webmail can be turned on.

## Steps

  1. Open Profile > Tenant Settings and review the overview, licenses, and quota.
  2. Update contact details and save.
  3. To use your own domain, enter it in `Custom Domain`, add the shown DNS records at your DNS provider, save, and verify until the status is `Verified`.
  4. To host mail on that domain, turn on `Use Custom Domain for Webmail`, add the mail DNS records (MX, SPF, webmail A record), and save. Mail uses the root of the domain, for example `mail.acme.com` for `app.acme.com`.
  5. In `Network Configuration`, enter the account mail and SMTP details, use `Verify Configuration`, and save.
  6. In `Alert Integrations`, enter the Slack or Jira app credentials and use `Connect`.
  7. Choose the `Alert Schedule` and set the `Privacy & Access` toggles, then save with the privacy section's `Save changes`.

## Troubleshooting

- Domain stays `Unverified`: DNS changes can take time to propagate; check every listed record, including the sub-tenant wildcard record when shown.
- Webmail toggle unavailable: the custom domain must be verified first. Sub-tenants see the primary organization's setting as read-only.
- SMTP verification fails after saving: re-enter the account mail password before saving `Network Configuration`.
- `Connect` disabled: save the tenant's Slack or Jira client credentials first.
- Fields read-only or hidden: check role, license, free-only status, and whether the tenant is a sub-tenant.

Full instructions are in [Tenant Settings](Profile-Tenant-and-Alert-Workflows#tenant-settings).

---

← [Orion Vault](Help-Orion-Vault) · [Help Manual](Help-Manual) · [User Management And Create New User](Help-User-Management-And-Create-New-User) →
