← [Manage Tenant IOCs](Help-Manage-Tenant-IOCs) · [Help Manual](Help-Manual) · [Orion Vault](Help-Orion-Vault) →

## Overview

Signed-in user preferences, avatar upload, avatar delete, theme preference, 2FA, password changes, global recovery-key generation, profile visibility, user metadata, public profile access from comments, and personal account page updates.

**Search terms:** account settings, avatar, profile image, theme, 2FA, change password, recovery key, profile visibility, delete account.

## Navigation

`/dashboard/profile/account`.

## Quick answer

Open Profile > Account to manage profile preferences and security. Orion asks for the current password before changing the password or 2FA setting, or before generating/replacing the global recovery key.

## Steps

  1. Open Profile > Account.
  2. Edit visible profile preferences.
  3. Upload avatar if needed.
  4. Delete avatar if needed.
  5. Toggle theme/profile visibility where available.
  6. To change password or 2FA, perform the action and enter the current password in `Confirm your identity`.
  7. To create a recovery key, select `Generate / replace recovery key`, confirm the current password, and save the displayed 43-character key immediately.
  8. Save or let other settings auto-apply depending on control.
  9. To delete your own account, select `Delete Account` in the `Delete Account` card and confirm your login password. Deletion is immediate and permanent.

## Troubleshooting

If confirmation fails, re-enter the current account password. If a recovery key was replaced, discard the old value because it is no longer valid. The recovery key is displayed only once. If public profile remains hidden, check both user profile visibility and tenant profile visibility setting.

`Delete Account` is not shown to administrators or `maintainer` license holders. Deleting an account removes the login, Orion Mail data, and the account encryption key, then signs you out. See [Delete Your Account](Profile-Tenant-and-Alert-Workflows#delete-your-account).

---

← [Manage Tenant IOCs](Help-Manage-Tenant-IOCs) · [Help Manual](Help-Manual) · [Orion Vault](Help-Orion-Vault) →
