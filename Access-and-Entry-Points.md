← [About This Guide](About-This-Guide) · [Orion Core](Orion-Core) · [Main Application Layout](Main-Application-Layout) →

## Signup

Signup creates a new account request. The form validates username format, email format, and password requirements before submitting the registration.

The username must start with a letter and use the supported username pattern. If the value is invalid, Orion suggests a corrected format. Password input shows strength and requirement feedback before submission.

After a successful signup, the user is sent to the welcome flow. The account may still require administrator review, email verification, or tenant onboarding before full dashboard access.

Signup is served only on the root platform domain and on the subdomain of a tenant that an administrator has marked as a primary tenant. A signup completed on a primary tenant subdomain creates a sub-tenant beneath that primary tenant, and its verification email points back at the primary tenant URL. When the primary tenant has consumed its full tenant quota, the `Sign Up` link is hidden on that login page and the signup URL redirects to `/login`.

## Login

The standard entry point is the login screen. Depending on deployment settings, users may also encounter:

- account onboarding
- welcome or notification screens
- password reset flows

Browser sign-in uses an encrypted, HTTP-only session cookie instead of storing the access token in browser local storage. In production, the cookie is also marked `Secure`, uses `SameSite=Lax`, and expires after 30 minutes. Session renewal and authenticated requests use the cookie automatically. Signing out invalidates the server session and removes the authentication cookie.

Unsuccessful login attempts are tracked against the entered email or username. The fifth consecutive failure temporarily pauses login for 1 minute, the next failure pauses it for 10 minutes, and later consecutive failures pause it for 30 minutes. The login screen reports how long to wait. A successful login clears the failure count, and an inactive failure history expires after 30 minutes.

![Orion login page](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/login-page-20260326.png)

<sub>Login screen used for standard account access.</sub>

> **Role-aware experience**
>
> The sidebar, available modules, and some actions are controlled by role, tenant state, and license assignment. Two users in the same deployment may not see the same menu.

## Password Reset

Select `Recover account?` on the login screen to open the recovery page. The page provides two separate tabs:

- `Reset password` sends a reset link to the registered email address.
- `Account recovery` verifies the registered email together with the user's global recovery key before sending the same type of reset link.

The standard reset flow supports two stages:

- requesting a reset link by email
- submitting a new password using a tokenized reset link

The request form validates the email format when submitted. Orion always displays the same success result for a well-formed request, whether or not the email is registered. This prevents the recovery screen from revealing which accounts exist.

Reset links expire after 20 minutes, are restricted to the correct tenant, and can be used only for an active account. The reset token is stored as a hash and is removed after a successful password change. The new-password form includes password-strength guidance and confirmation validation, and the new password cannot match the previous password.

If an administrator requires a password change, a successful login redirects the user to the same new-password screen before normal work continues. Completing the change clears the forced-reset requirement.

### Recover With a Recovery Key

Use account recovery when you have the global recovery key generated from Account Settings:

1. Select `Recover account?` on the login screen.
2. Select the `Account recovery` tab.
3. Enter the registered email address.
4. Enter the complete 43-character recovery key.
5. Select `Recover account` and check the registered email for a reset link.
6. Open the link, choose a new password, confirm it, and submit the form.

The page validates email and recovery-key formats before submission. For correctly formatted input, Orion returns the same success screen even when the email or recovery key is incorrect. A reset email is sent only when both values match.

> **Recovery key and 2FA setup key**
>
> The global recovery key is different from the authenticator setup secret shown while configuring 2FA. Use the global recovery key on the Account Recovery tab. Keep both values private and store them outside the Orion browser session.

![Password reset request page](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/password-reset-20260326.png)

<sub>Password reset workflow entry point.</sub>

## Welcome and Email Verification

The welcome page appears after signup and after tokenized verification links. Without a token, it confirms that registration was submitted and tells the user to wait for administrator approval or email notification.

When opened with a verification token, the page verifies the token and reports one of the following states:

- verification successful
- expired verification link
- invalid verification link
- temporary verification failure

After a successful verification, users can continue to login or onboarding depending on account state.

## Tenant Onboarding

New tenant users may be routed through a multi-step onboarding flow before using the main dashboard. The onboarding wizard includes:

1. company information
2. IOC setup
3. confirmation

During onboarding, users can define monitored IOC values by category before entering the main application.

The tested tenant flow confirms that onboarding is part of a larger tenant lifecycle rather than a standalone form. Covered user-visible behavior includes:

- tenant signup and verification email delivery
- admin-side tenant review and verification changes
- enterprise-license assignment before first tenant login
- onboarding wizard completion
- IOC seeding during onboarding
- tenant sub-user creation immediately after onboarding

## Notifications and Subscription Screens

Notification screens are used for access-level messages such as trial expiration, subscription prompts, or deployment-specific access notices. The payment gateway screen displays trial or subscription messaging when payment or upgrade flow context is needed.

These screens do not expose investigation data. They explain why a user cannot continue directly into the requested workflow and provide a path back to the main application.

## Shared Links

Some workflows can produce share links that open outside the signed-in dashboard:

- shared case links open a scoped case view.
- shared chat links open a scoped AI/chat transcript.

Shared views are narrow by design. They expose only the material attached to that share link and do not grant broader dashboard access.

---

← [About This Guide](About-This-Guide) · [Orion Core](Orion-Core) · [Main Application Layout](Main-Application-Layout) →
