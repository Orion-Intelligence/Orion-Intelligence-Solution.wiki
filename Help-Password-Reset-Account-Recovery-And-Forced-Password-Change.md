← [Signup And Email Verification](Help-Signup-And-Email-Verification) · [Help Manual](Help-Manual) · [Tenant Onboarding](Help-Tenant-Onboarding) →

## Overview

Forgotten password recovery, global recovery keys, forced first-login password updates, reset email links, reset token pages, new password confirmation, old-password reuse validation, and return-to-login behavior.

**Search terms:** forgot password, reset password, recover account, recovery key, forced password reset, change password, reset token, update password.

## Navigation

`/reset`, `/reset/:token`.

## Quick answer

Select `Recover account?` on the login screen. Use `Reset password` to request a link by email, or use `Account recovery` with the registered email and 43-character global recovery key. Open the email link, enter and confirm a new password, then log in again.

## Steps

  1. Select `Recover account?` on `/login`, or open `/reset`.
  2. Leave `Reset password` selected and enter the registered email, or select `Account recovery` and enter both the email and global recovery key.
  3. Submit the form and open the reset email if the supplied account details are valid.
  4. Open `/reset/:token` within 20 minutes.
  5. Enter New Password.
  6. Enter Confirm Password.
  7. Submit the reset form.
  8. Return to `/login`. A forced password change returns the signed-in user to the application instead.

## Troubleshooting

Email and recovery-key format errors are shown before submission. For correctly formatted input, the same success screen appears even if the account or recovery details are wrong; this is intentional and prevents account discovery. If no email arrives, check the details and spam folder, then retry. Reset links expire after 20 minutes. The new password cannot match the old one. A newly generated recovery key replaces the old key.

---

← [Signup And Email Verification](Help-Signup-And-Email-Verification) · [Help Manual](Help-Manual) · [Tenant Onboarding](Help-Tenant-Onboarding) →
