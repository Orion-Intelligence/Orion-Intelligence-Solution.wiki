← [Account Settings](Help-Account-Settings) · [Help Manual](Help-Manual) · [Tenant Settings](Help-Tenant-Settings) →

## Overview

Personal credential store with browser-side encryption: vault setup with a vault password, one-time recovery key, unlock and lock, saved credentials (website name, URL, username, password), showing a password after login-password confirmation, editing, deleting, changing the vault password, regenerating the recovery key, recovery with the recovery key, and deleting the vault.

**Search terms:** Orion Vault, vault, password manager, credentials, security passphrase, recovery key, unlock vault, lock vault, forgot vault password, delete vault.

## Navigation

Profile > Orion Vault (`/dashboard/profile/orion-vault`).

## Quick answer

Open Profile > Orion Vault, create a vault password, save the recovery key shown once, then add credentials with `+ Add Credential`. Unlock with the vault password; showing a stored password asks for your login password.

## Steps

  1. Open Profile > Orion Vault.
  2. First time: enter and confirm a `Security Passphrase` that meets the requirements, then select `Enable Data Protection`.
  3. Copy the recovery key, tick `I have saved this code somewhere safe`, and select `I have saved it`.
  4. Select `+ Add Credential`, fill in all four fields, and select `Save Credential`.
  5. To see a password, select `Show` and confirm your application login password.
  6. Use `Lock Vault` when finished. The vault also locks on reload, in a new tab, or on sign-out.

## Troubleshooting

- Forgot the vault password: select `Forgot Security Passphrase?` and use the recovery key to set a new one.
- Lost the recovery key: unlock the vault and use `Regenerate Recovery Key`; the old key stops working.
- Lost both: Orion cannot recover the stored passwords.
- After five wrong vault passwords or recovery keys, unlocking is blocked for 15 minutes.
- The `Confirm your identity` dialog wants your Orion login password, not the vault password. Wrong entries count toward the sign-in limit.
- Website name, URL, and username are not encrypted; keep secrets in the password field only.

Full instructions are in [Orion Vault](Profile-Tenant-and-Alert-Workflows#orion-vault).

## Autofill and save logins on other websites

**Search terms:** autofill, password autofill, Passwords toggle, generate password, save login, sign-up, create account, browser extension vault.

The Orion browser extension can fill saved Vault logins on sign-in forms and, on sign-up forms, generate a strong password and save a new login. It is off by default.

**Quick answer.** In the extension popup, turn on the `Passwords` toggle in the top-right. Be signed in to Orion in the same browser and unlock the Vault. An Orion icon then appears in login and sign-up fields: use it to fill a saved login, or on a sign-up form select `Generate password & save` to create one.

**Steps — create a login on a sign-up form.**

  1. Turn on the `Passwords` toggle in the extension popup, sign in to Orion in the same browser, and unlock the Vault.
  2. On the sign-up form, select the Orion icon in the password field.
  3. In the `Create a login` panel, enter the username or email, then select `Generate password & save`.
  4. Orion saves the new login to your Vault and fills the username and password fields.

**Troubleshooting.**

  - No icon anywhere: the `Passwords` toggle is off, or the page was open before the extension updated. Turn it on and reload the page.
  - `Create a login` shows a sign-in or unlock prompt: sign in to Orion in the same browser and unlock the Vault, then open the panel again.
  - `Could not save the login (…)`: the save was refused or failed, and the code names the cause. Make sure Orion Intelligence is up to date, then retry.

Full instructions are in [Password Autofill on Other Websites](Profile-Tenant-and-Alert-Workflows#password-autofill-on-other-websites) and [Create a New Login on a Sign-Up Form](Profile-Tenant-and-Alert-Workflows#create-a-new-login-on-a-sign-up-form).

---

← [Account Settings](Help-Account-Settings) · [Help Manual](Help-Manual) · [Tenant Settings](Help-Tenant-Settings) →
