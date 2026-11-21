← [Case Management](Help-Case-Management) · [Help Manual](Help-Manual) · [Static Images And Branding](Help-Static-Images-And-Branding) →

## Overview

Privileged app-wide configuration, branding images, logos, app name, language, data-source URLs, adversary URLs, pricing URLs, account mail, SMTP host, SMTP port, SMTP password, alert webhook OAuth credentials, AI toggle, documentation toggle, help toggle, whistle blowing toggle, network behavior toggles, login imagery, email-flow prerequisites, and system branding changes.

**Search terms:** system settings, SMTP settings, account mail, branding, app logo, AI toggle, documentation toggle, whistle blowing, pricing URL, alert webhook, Slack OAuth, Jira OAuth, onion address, Tor address.

## Navigation

`/dashboard/profile/system-settings`.

## Quick answer

Open Profile > System Settings, select Edit, update required configuration/branding/mail fields, then Save.

## Steps

  1. Open Profile > System Settings.
  2. Select Edit.
  3. Update App Name, Language, URLs, logos, and login imagery as needed.
  4. Configure Account Mail.
  5. Configure Account Mail Password.
  6. Configure Account SMTP Server.
  7. Configure Account SMTP Port.
  8. Configure Slack/Jira alert webhook OAuth credentials if tenants will connect those providers.
  9. Save settings.

## Troubleshooting

If Add User or reset email is disabled/failing, confirm Account Mail and SMTP fields. If AI/docs/whistle links are hidden, check system toggles.

The root administrator (`Platform Settings > Configuration`) and primary-tenant maintainers (`Branding > Tenant identity`) can select `Assign Tor address` next to `Onion Address` to publish the tenant at a new `.onion` address. Each assignment replaces the previous address, so old onion links stop working. See [Tenant Onion Addresses](System-Administration#tenant-onion-addresses).

---

← [Case Management](Help-Case-Management) · [Help Manual](Help-Manual) · [Static Images And Branding](Help-Static-Images-And-Branding) →
