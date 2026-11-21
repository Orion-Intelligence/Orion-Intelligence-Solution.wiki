← [Links, Support, and External Navigation](Links-Support-and-External-Navigation) · [Orion Core](Orion-Core) · [User and Tenant Administration](User-and-Tenant-Administration) →

The user profile area at the top of the sidebar contains user-specific and tenant-specific pages.

![Account settings page](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/account-settings-20260326.png)

<sub>Profile, settings, and administrative workspace.</sub>

## Account Settings

The account page allows the current user to review and manage:

- profile image
- username
- role
- tenant or location display
- assigned licenses
- two-factor authentication
- password
- global recovery key
- theme preference

The page also shows the currently running platform version. It is focused on the current user rather than the tenant as a whole.

The tested account workflow also includes:

- avatar upload
- theme toggle and persistence
- enabling `2FA`
- logging out and reaching the two-factor challenge screen on next login
- viewing the QR image and OTP input state for 2FA setup/verification
- changing the account password
- generating or replacing a global recovery key

Changing the password, enabling or disabling 2FA, and generating or replacing a recovery key opens a `Confirm your identity` dialog. Enter the current account password to authorize the change. Orion verifies it on the server against the stored password hash; an incorrect password leaves the dialog open and shows an error. Profile, language, theme, and visibility changes do not require this additional confirmation.

### Generate or Replace a Recovery Key

1. Open `Profile > Account`.
2. In `Recovery Key`, select `Generate / replace recovery key`.
3. Enter the current password in the identity-confirmation dialog.
4. Copy the recovery key from the popup and store it in a password manager or another secure location.
5. Close the popup after saving the key.

The recovery key is 43 characters and is shown only once. Orion stores only its hash. Generating another key immediately replaces the previous key, so the older value can no longer recover the account.

When 2FA is configured, the authenticator secret is encrypted with tenant-scoped encryption before it is retained. Existing unencrypted 2FA secrets are encrypted after successful verification.

![Account settings form](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/account-settings-20260326.png)

<sub>Current-user profile and account settings form.</sub>

### Delete Your Account

You can permanently delete your own account from `Profile > Account`. The `Delete Account` card appears at the bottom of the page.

> **Deletion is permanent**
>
> Deleting your account cannot be undone. Your login, Orion Mail mailbox, stored mail, and encryption keys are removed. Export or forward anything you need to keep first.

#### Who Can Delete Their Account

| Account type | Can self-delete |
| --- | --- |
| Member or analyst without the `maintainer` license | Yes |
| Tenant maintainer (holder of the `maintainer` license) | No. Maintainer accounts are removed together with their tenant. |
| Platform administrator | No. Administrator accounts cannot be deleted from this page. |

The `Delete Account` card is hidden for administrators and maintainers. If a maintainer or administrator account needs to be removed, contact the platform administrator.

#### Steps

1. Open `Profile > Account`.
2. In the `Delete Account` card, select `Delete Account`.
3. In the `Confirm your identity` dialog, enter your application login password in `Current password`. Do not enter your Orion Vault password.
4. Select `Confirm`.

There is no second confirmation step. Selecting `Confirm` with the correct password deletes the account immediately.

If the password is wrong, the dialog stays open and shows `Invalid password`. If Orion Mail cannot be reached, the dialog shows an Orion Mail error and the account is not deleted; try again later.

#### What Gets Deleted

- your user account and login
- your Orion Mail data: mailbox, stored mail, PGP keys, disposable addresses, and mail keys
- your account encryption key
- your profile image

The deletion is recorded in the tenant audit log as `Account deleted by user`.

#### What Happens Next

- You are signed out straight away and returned to the login page.
- The username and password no longer work, and other open sessions for the account stop working.
- The user slot is freed in your tenant's user quota.
- To use Orion again, ask your tenant maintainer to create a new account. A new account does not restore any deleted data.

## Orion Vault

Orion Vault is a personal credential store inside the profile area. Use it to save website names, addresses, usernames, and passwords. Passwords are encrypted in your browser before they are sent to Orion, so the server stores only the encrypted value.

The vault is protected by a vault password that you create the first time you open the page. The vault password is separate from your Orion login password. Some actions ask for one and some ask for the other, and each dialog states which one it needs.

### Access

Open `Profile > Orion Vault`. The page is available at `/dashboard/profile/orion-vault`.

`Orion Vault` appears in the profile sidebar for every role: administrators, maintainers, analysts, and members. It does not depend on a license. Each vault belongs to one user account. There is no sharing option, and the vault only ever returns the signed-in user's own credentials.

When you open the page, Orion checks the state of your vault and shows one of three screens:

| State | What you see |
| --- | --- |
| No vault yet | `Welcome to Orion Vault` with the `Set Up Data Protection` dialog. |
| Vault exists and is locked | `Orion Vault is Locked` with the `Unlock Protected Data` dialog. |
| Vault is unlocked | The credentials table, the `Lock Vault` and `+ Add Credential` buttons, and the `Vault Security Settings` card. |

> **Two different passwords**
>
> The vault password unlocks Orion Vault and is never sent to the server. Some dialogs call it the security passphrase. The `Set Up Data Protection`, `Unlock Protected Data`, and `Data Recovery` dialogs use the label `Security Passphrase`. The `Change Vault Password`, `Regenerate Recovery Key`, and `Delete Orion Vault` dialogs use `Vault Password`. Both labels mean the same password.
>
> Your application login password is the password you use to sign in to Orion. Orion asks for it before showing a stored password and before changing a stored password. These dialogs say "Enter your application login password, not your Orion Vault password".

### Set Up the Vault

1. Open `Profile > Orion Vault`. The `Set Up Data Protection` dialog opens.
2. In `Security Passphrase`, enter a new vault password.
3. Enter the same password in `Confirm Security Passphrase`.
4. Select `Enable Data Protection`. The button shows `Setting up...` while Orion generates your keys.

`Enable Data Protection` stays disabled until the password meets every requirement and both fields match. If the confirmation does not match, the dialog shows `Passwords do not match.`

The vault password must contain:

- at least 8 characters
- at least one lowercase letter
- at least one uppercase letter
- at least one number
- at least one special character

While you type, a strength bar shows weak, medium, or strong, along with the first requirement that is still not met. A password that meets all requirements is rated medium from 10 characters and strong from 12 characters. Vault passwords are case-sensitive.

If you select `Cancel`, close the dialog, or click outside it, Orion does not create a vault and returns you to the profile homepage.

### Save the Recovery Key

After setup, the vault unlocks and the `Important: Save Your Recovery Key` dialog opens. The dialog reads "This is your Vault Recovery Key. It will only be shown once. Please save it in a secure location."

1. Select `Copy Recovery Key`, or write the key down by hand. When the copy works, the button changes to `Copied ✓` and the message `Recovery Key copied to clipboard` appears.
2. Store the key in a password manager or another secure location outside Orion.
3. Select the `I have saved this code somewhere safe` checkbox.
4. Select `I have saved it`. This button stays disabled until the checkbox is selected.

The recovery key has 24 characters in six groups of four, separated by hyphens. For example, `XXXX-XXXX-XXXX-XXXX-XXXX-XXXX`. It uses the digits 2 to 9 and capital letters, and it never contains 0, 1, I, or O, which are easy to confuse.

If the browser blocks clipboard access, the dialog shows `Unable to copy. Please copy it manually.` Copy the key from the dialog by hand before you continue.

> **The recovery key is shown only once**
>
> Orion does not store the recovery key in a form it can show you again. If you close the dialog, reload the page, or leave before saving the key, it cannot be shown again. If that happens, unlock the vault and use `Regenerate Recovery Key` to create a new one.

### Unlock and Lock the Vault

To unlock the vault:

1. Open `Profile > Orion Vault`. The `Unlock Protected Data` dialog opens.
2. Enter your vault password in `Security Passphrase`. Select `Show` to check what you typed.
3. Select `Unlock`.

The credentials table loads after the vault unlocks. If you select `Cancel` or close the dialog, Orion returns you to the profile homepage.

To lock the vault, select `Lock Vault` at the top of the page. Orion removes the vault key from the browser, hides any revealed passwords, and returns you to the profile homepage.

The vault stays unlocked while you move between pages inside Orion in the same browser tab. It locks when:

- you select `Lock Vault`
- you reload the page or open Orion in a new tab
- you sign out

The vault does not lock automatically after a period of inactivity.

### Find Saved Credentials

When the vault is unlocked, the page lists your saved credentials in a table with these columns:

| Column | Content |
| --- | --- |
| `Website Name` | The name you gave the credential. |
| `URL` | The website address. Selecting it opens the site in a new tab. If the saved address has no `http://` or `https://`, Orion adds `https://`. |
| `Username` | The saved username or email address. |
| `Password` | Hidden as dots until you select `Show`. |
| `Actions` | `Edit` and `Delete`. |

Use `Search credentials...` to filter the table. The search matches website name, URL, or username, and it ignores upper and lower case.

If the vault is empty, the table shows `No credentials saved yet.` If nothing matches your search, it shows `No credentials found matching your search.`

### Add a Credential

1. Select `+ Add Credential`. The `Add Credential` panel opens on the right.
2. Enter `Website Name`, for example the service or account name.
3. Enter `Website URL`.
4. Enter `Username / Email`.
5. Enter `Password`. To have Orion create one, click into the password field and select `Suggest strong password`.
6. Select `Save Credential`.

All four fields are required. Orion encrypts the password in your browser before it saves the credential. The panel then closes, and the new row appears in the table.

`Suggest strong password` creates a random 18-character password. It always includes at least one uppercase letter, one lowercase letter, one number, and one special character. The suggested password is shown in the field so you can copy it into the website you are registering with.

`Website URL` accepts addresses with or without `http://` or `https://`. The address can be a domain name, `localhost`, or an IPv4 address, followed by an optional port and path. Any other value shows `Please enter a valid URL`.

Select `Cancel` or click outside the panel to close it without saving.

### View a Stored Password

1. In the credential row, select `Show` in the `Password` column.
2. In the `Confirm your identity` dialog, enter your application login password in `Current password`.
3. Select `Confirm`.

Orion checks your login password on the server. Your browser then decrypts the stored password and shows it in the row. Select `Hide` to mask it again. Every `Show` asks for your login password again.

Revealed passwords are hidden again when you lock the vault or leave the page.

Orion Vault has no copy button for stored passwords. To copy one, reveal it and select the text.

### Edit a Credential

1. In the credential row, select `Edit`. The `Edit Credential` panel opens.
2. Change `Website Name` if needed.
3. Select `Save Credential`.

When you edit a credential, you can change only the website name and the password. `Website URL` and `Username / Email` are read-only. To change either one, delete the credential and add it again.

To change the stored password:

1. In the `Edit Credential` panel, select `Change Password`. The panel notes "Changing credential password requires your application login password confirmation."
2. In the `Confirm your identity` dialog, enter your application login password and select `Confirm`.
3. Enter the new password in `New Password`, or select `Suggest strong password`.
4. Select `Save Credential`.

After you confirm your login password, you have five minutes to save the new password. Each confirmation can be used for one save only. If the time runs out, saving fails with `Verification proof has expired`. Close the panel and start again.

### Delete a Credential

1. In the credential row, select `Delete`.
2. Confirm the browser prompt `Are you sure you want to delete this credential?`

The credential is removed right away. You cannot undo this.

### Change the Vault Password

You can change the vault password only while the vault is unlocked.

1. In `Vault Security Settings`, select `Change Vault Password`.
2. Enter your current vault password in `Current Vault Password`.
3. Enter the new password in `New Vault Password` and again in `Confirm New Vault Password`. The new password must meet the requirements listed in **Set Up the Vault**.
4. Select `Save Password`.

If the current vault password is wrong, the dialog shows `Incorrect current password.`

After the change, the vault stays unlocked and your saved credentials are still available. Your current recovery key keeps working.

### Regenerate the Recovery Key

Regenerate the recovery key if you lost the old one or think someone else has seen it.

1. In `Vault Security Settings`, select `Regenerate Recovery Key`.
2. Enter your vault password in `Vault Password`.
3. Select `Regenerate`.
4. Save the new key as described in **Save the Recovery Key**. Then select `I have saved this code somewhere safe` and `I have saved it`.

The new key replaces the old one right away. The old recovery key stops working. If the vault password is wrong, the dialog shows `Incorrect password.`

### Recover Access With the Recovery Key

Use this if you forgot your vault password.

1. Open `Profile > Orion Vault`.
2. In the `Unlock Protected Data` dialog, select `Forgot Security Passphrase?`. The `Data Recovery` dialog opens.
3. Enter your recovery key in `Recovery Key`. Upper and lower case do not matter, and you can include or leave out the hyphens.
4. Enter a new vault password in `New Security Passphrase` and again in `Confirm New Security Passphrase`. The new password must meet the requirements listed in **Set Up the Vault**.
5. Select `Recover Protected Data`.

If recovery succeeds, the new vault password replaces the old one, the vault unlocks, and your saved credentials load. Your recovery key keeps working. If you think the recovery key has been exposed, regenerate it after recovery.

If the recovery key is not accepted, the dialog shows `Invalid Recovery Key`. Select `Cancel` to return to the `Unlock Protected Data` dialog.

> **Losing both the password and the recovery key**
>
> Orion never receives your vault password or your recovery key. It cannot reset them for you. If you lose both, the stored passwords cannot be decrypted.

### Delete the Vault

Deleting the vault removes every credential in it and your data protection key. You cannot undo this.

1. Unlock the vault.
2. In `Vault Security Settings`, select `Delete Vault`.
3. In the `Delete Orion Vault` dialog, enter your vault password in `Vault Password`.
4. Select `Delete Vault`.

Orion returns you to the profile homepage. The next time you open `Profile > Orion Vault`, the `Set Up Data Protection` dialog opens and you can create a new, empty vault.

If the vault password is wrong, the dialog shows `Incorrect Vault Password`. If the server cannot complete the deletion, the dialog shows `Unable to delete Vault. Please try again.`

### Password Autofill on Other Websites

The Orion browser extension can use your Orion Vault on other websites. When it is on, the extension places a small Orion icon (labelled `Autofill with Orion`) inside recognized sign-in and sign-up fields. From that icon you can fill a saved login on a sign-in form, or, on a sign-up form, generate a strong password and save a new login (see [Create a New Login on a Sign-Up Form](Profile-Tenant-and-Alert-Workflows#create-a-new-login-on-a-sign-up-form)). Website autofill uses the same encrypted vault as the Orion Vault page: passwords are encrypted in your browser, decrypted only while the vault is unlocked, and never filled or saved while it is locked.

Website autofill is **off by default**.

> **Prerequisites**
>
> The Orion icon and all website autofill appear only when every one of these is true:
>
> - The Orion extension is installed, and the `Passwords` toggle in the extension popup is on.
> - You are signed in to Orion Intelligence in the same browser.
> - Your Orion Vault is unlocked.

**Turning autofill on or off.** Open the extension popup. In the top-right, next to the extension status, is a `Passwords` toggle. Switch it on to enable website autofill, off to disable it. The toggle starts off for every new install.

- While off, the extension adds no icon to any field and performs no fill or save. Nothing about the Vault is shown on web pages.
- While on, the icon appears in recognized username and password fields, and the fill and save flows become available.

Turning the toggle off takes effect immediately on open tabs: any icon already shown is removed and any open panel closes. A page that was already open before you installed or updated the extension keeps the previous behaviour until you reload that page.

**Where the setting is stored.** The on/off choice is saved in the extension's own private storage inside your browser. It is remembered across browser restarts and applies to this browser profile. It is not a website cookie and cannot be read by the websites you visit. Only the on/off value is stored there; no vault data, credentials, or keys are kept in it.

**Filling a saved login.** On a sign-in form, select the Orion icon in the password or username field. The panel lists the logins saved in your Vault for that website, matched by website address. Select one to fill the username and password. If the Vault is locked or you are signed out, the panel shows `Unlock in Orion` or a sign-in prompt instead of the list.

### Create a New Login on a Sign-Up Form

On a sign-up (registration) form, the extension can generate a strong password, save it to your Orion Vault as a new login, and fill the form for you. This needs the same prerequisites as autofill above: the `Passwords` toggle on, signed in to Orion in the same browser, and the Vault unlocked.

**How a sign-up form is recognized.** The extension offers this only on the form's main new-password field, and only when the form looks like account creation. It treats a form as sign-up when any of the following is true, and the form is not a sign-in, password-reset, or change-password form:

- A heading or button on the form says sign up, register, or create account.
- The page marks the password field as a new password.
- The form has a second confirm-password field.
- The form asks for registration details such as first name, surname, given or family name, date of birth, or gender.

This covers most registration forms, including those (such as Facebook) that have no clear sign-up heading, because they ask for a name and date of birth. Sign-in, password-reset, and change-password forms are deliberately excluded, so the create flow never appears on them.

**Creating and saving the login.**

1. On the sign-up form, select the Orion icon in the password field. The `Create a login` panel opens and checks the Vault.
2. If you are signed in and the Vault is unlocked, the panel shows a `Username or email for this account` box and a `Generate password & save` button. The box is prefilled from the page's username or email field when one is already filled in.
3. Enter the username or email you want for the new account, if it is not already filled.
4. Select `Generate password & save`. Orion generates a strong password, saves it to your Vault as a new credential for this website, and fills the username field and every password field on the form, including a confirm-password field. The button then shows `Saved to Orion Vault`.

The new credential is stored exactly like one added on the Orion Vault page: the website address and username are saved in the clear, and the password is encrypted in your browser before upload. You can view, edit, or delete it later from `Profile > Orion Vault`.

**Notes.**

- A username or email is required. If the box is empty, the panel asks you to enter one before it will save.
- The generated password is up to 20 characters and respects the form's own length limit, but is never shorter than 8.
- If the form has no detectable username field, only the password fields are filled; enter the username yourself.
- Submitting the form and completing any later steps, such as email or phone verification, is still up to you. The extension only prepares and saves the login.

**When the panel cannot save.** If the Vault is not ready, the `Create a login` panel shows a message and the matching action instead of the form:

| Message | What it means and what to do |
| --- | --- |
| `Orion Vault is locked.` with `Unlock in Orion` | Unlock the Vault in Orion, then open the panel again. |
| `Sign in to Orion to save logins.` with `Sign in to Orion` | The extension is not signed in. Sign in, then retry. |
| `Sign in to Orion Intelligence with the same account, then click the icon again.` | The open Orion tab is signed out, or is a different account than the extension. |
| `That username is already saved for this site.` | A login with that username already exists for this website. Fill it with autofill, or choose a different username. |
| `Enter a username or email first.` / `Enter a valid username to continue.` | Enter a username before saving. |
| `Orion is unavailable. Open Orion Intelligence and try again.` with `Retry` / `Open Orion` | Orion is not open or did not respond. Open Orion and retry. |
| `Could not save the login (…). Please try again.` | The save failed. The code in brackets identifies the cause; retry, and report the code if it persists. |

### What the Server Can and Cannot See

| Data | How Orion stores it |
| --- | --- |
| Website name, URL, and username | Readable on the server. These fields are not encrypted. |
| Credential password | Encrypted in your browser with AES-256-GCM before upload. The server stores only the encrypted value. |
| Vault password | Never sent to the server. Your browser derives keys from it. The server keeps only a one-way hash of a check value, which it uses to confirm that you entered the right password. |
| Recovery key | Never sent to the server. It is handled the same way as the vault password. |
| Vault encryption key | Stored only in encrypted form. It can be unlocked only with your vault password or your recovery key. |

In practice, this means:

- No one with access to the Orion server or database can read your stored passwords, including administrators.
- Website names, URLs, and usernames are not protected the same way. Do not put secrets in those fields.
- Your browser decrypts passwords only while the vault is unlocked. The vault key is kept in browser memory and is never written to browser storage.
- Orion asks for your login password before it shows or replaces a stored password. This adds a check if someone else uses your session while the vault is unlocked.

### Limits and Troubleshooting

Incorrect vault passwords and recovery keys are limited per account. After five incorrect attempts, Orion blocks unlocking for 15 minutes. Attempts count across unlocking, recovery, changing the vault password, regenerating the recovery key, and deleting the vault.

Incorrect login passwords in the `Confirm your identity` dialog count toward the same limit as sign-in attempts. After five incorrect entries, Orion blocks further attempts for a short time.

| Message | Where it appears | What it means and what to do |
| --- | --- | --- |
| `Passwords do not match.` | Setup, change password, recovery | The two password fields differ. Re-enter the confirmation. |
| `That passphrase is not correct` | `Unlock Protected Data` | The vault password is wrong. Check upper and lower case, or use `Forgot Security Passphrase?`. |
| `Too many incorrect attempts. Key unlock blocked for N more minute(s).` | `Unlock Protected Data` | Five incorrect attempts in a row. Wait for the time shown, then try again. |
| `Invalid Recovery Key` | `Data Recovery` | The recovery key was not accepted. Check the key and try again. |
| `Incorrect current password.` | `Change Vault Password` | The current vault password was not accepted. |
| `Incorrect password.` | `Regenerate Recovery Key` | The vault password was not accepted. |
| `Incorrect Vault Password` | `Delete Orion Vault` | The vault password was not accepted. The vault was not deleted. |
| `Invalid password` | `Confirm your identity` | The application login password is wrong. Enter the password you use to sign in to Orion, not the vault password. |
| `Too many login attempts. Try again in N seconds.` | `Confirm your identity` | Too many incorrect login-password entries. Wait for the time shown. |
| `Website Name is required`, `Website URL is required`, `Username / Email is required`, `Password is required` | `Add Credential`, `Edit Credential` | A required field is empty. |
| `Please fill all required fields.` | `Add Credential`, `Edit Credential` | One or more required fields are empty, or contain only spaces. |
| `Please enter a valid URL` | `Add Credential` | The website address is not in a supported format. |
| `Verification proof has expired` | `Edit Credential` | More than five minutes passed after you confirmed your login password. Close the panel, then select `Change Password` again. |
| `Vault is locked. Cannot encrypt password.` | `Add Credential`, `Edit Credential` | The vault key is no longer in the browser. Close the panel, unlock the vault, and try again. |
| `Unable to copy. Please copy it manually.` | Recovery key dialog | The browser blocked clipboard access. Copy the key by hand. |

## Public User Activity

User activity pages open from profile, report, comment, or interaction links when profile visibility allows it.

The page can show:

- the user's profile image
- visible activity items
- report or thread links for activity entries
- an unavailable or private-profile state when visibility is disabled

Tenant profile visibility and the user's own profile preference can hide public activity from other users.

## AI Workspace

The AI Workspace, including Nexus chat and the Kill Chain view, is documented in [DeepIntel](DeepIntel#ai-workspace).

## Tenant Homepage

For tenant users, the profile homepage may function as a tenant intelligence and alert workspace instead of a simple profile landing page.

Depending on license and role, this page can include:

- homepage search
- alert export
- scan-all or flush-all actions
- risk summary cards
- category alert cards
- monitored IOC counts
- alert scanner settings

In some deployments, this page behaves differently by role:

- maintainers or higher-license users may receive the full alert-and-action workspace
- analysts may see a simpler search-first homepage variant
- some users may see an insights-only fallback instead of tenant alert controls

The summary area commonly displays:

- critical alerts
- high-risk alerts
- medium-risk alerts
- low-risk alerts

Category cards provide quick access to alert-specific drill-down reports.

Maintainer-level users can manage alert scanner settings when the workflow is enabled. The scanner settings page lets the tenant enable or disable allowed alert categories for future tenant scans. Saving updates the tenant's allowed alert categories.

Scheduled alert scans use the tenant's monitored IOC values, allowed alert categories, and alert run-time configuration. The run time controls when the platform should perform the tenant's recurring alert scan, while scan-all remains the manual path for immediate follow-up.

The profile area also supports alert-focused workflows such as:

- category-specific alert reports
- custom alert creation where enabled
- category-level alert scanner settings where enabled

### Custom Alerts

Custom Alerts allow a permitted user to create or edit an alert record manually. The form captures alert type, status, title, description, source, reference URL, and one IOC bucket.

Supported alert types are:

- `general`
- `breach`
- `exploit`
- `social`
- `defacement`

The alert form validates title, description, source, and URL before saving. The reference URL must start with `http://` or `https://`. The IOC selector uses the deployment's supported entity list, and the saved alert receives license visibility based on the alert type.

### Alert Scanner Settings

Alert scanner settings control which alert categories are allowed to run for the tenant. They are useful when a tenant wants monitoring but does not want every possible scanner category to execute.

Typical scanner categories can include:

- general intelligence
- breach and credential exposure
- compromise monitoring
- social and discussion sources
- exploit intelligence
- stealer logs
- scanning-backed categories such as email breach, social scanner, software scanner, repository scan, SEO scan, playstore scan, advanced scan, and vulnerability scan

The exact list depends on the deployment and tenant configuration. Disabled categories are not a data deletion control; they affect future alert scanning and visibility behavior.

### Alert Report Drilldown

Category alert reports are opened from `Profile > Homepage` or from alert drilldowns. The report page is used to review category-specific alert records, inspect risk context, export findings, and move from an alert into a deeper investigation.

Alert detail drawers can show the alert risk, title, description, URL, category, source, matched entity, result date, content type, password when present, and raw findings when the source record includes additional evidence. Use the drawer to verify the underlying finding before exporting, creating a custom alert, or opening a case workflow.

Admins with case-management visibility can also open tenant alert views inside case management. That workflow is used when tenant alerts need administrative review alongside cases and tracked investigation work.

## Take Down

The `Take Down` page is the review workspace for abuse and takedown evidence requests. It appears in the profile area as `Takedown Requests` for takedown reviewers and opens at `/dashboard/profile/take-down`. The page heading reads `Take Down` with the description "Review takedown evidence requests and approve or deny abuse reports."

Orion supports two kinds of takedown:

- **Domain / Web takedowns.** Orion captures evidence for a target website, finds its public abuse contact, and creates a request that a reviewer accepts or rejects. Accepting sends the abuse email through Orion Mail. Replies from the abuse contact appear on the `Takedown Mail` page.
- **Social takedowns.** Orion reports an impersonating social media profile. For supported platforms it submits the report automatically. For all other platforms it shows the official reporting portal and any known abuse email.

Both kinds start from the same takedown popup, which has two tabs: `Domain / Web` and `Social Takedown`.

### Access and Roles

| Action | Who can do it |
| --- | --- |
| Open the takedown popup from a Compromise Monitoring report | Any user who can open the report. Creating a domain request requires the admin, member, or analyst role and Compromise Monitoring (defacement) module access. Users with the maintainer license do not need the module. |
| Submit an automated social takedown | Users with the admin, member, or analyst role and Social Mapper module access. Admins and users with the maintainer license do not need the module. |
| Open the `Take Down` and `Takedown Mail` pages | Administrators of the root (default) tenant, and users with the maintainer license in a primary tenant. Other users who open these routes are sent back to the profile homepage. |
| Accept, reject, or retry a request; read and reply to takedown mail | The reviewer of the tenant that owns the request (see below). |

Each request is assigned to an owning tenant when it is created:

- A request from a primary tenant is owned by that primary tenant.
- A request from a sub-tenant is owned by its parent primary tenant.
- All other requests are owned by the root tenant.

Primary-tenant maintainers see and decide the requests owned by their primary tenant, which includes requests from its sub-tenants. Root administrators see requests from every tenant. They can only accept, reject, or retry requests owned by the root tenant. For requests owned by a primary tenant they see the row and the `View` action only.

> **Access and scope**
>
> Reviewers act only on requests owned by their own tenant. A root administrator can see a request raised by a sub-tenant but cannot approve it; the sub-tenant's primary maintainer approves it. See [Primary Tenants and Sub-Tenants](User-and-Tenant-Administration#primary-tenants-and-sub-tenants).

### Starting a Domain or Web Takedown

Domain takedowns start from one of two places:

- `Initiate Takedown` on a Compromise Monitoring report. The report's target URL is used.
- `Report` on the `Take Down` page. You enter a target URL yourself.

To start a takedown from a report:

1. Open the Compromise Monitoring report and click `Initiate Takedown`.
2. The popup opens on the `Domain / Web` tab with the title `Takedown Request` and the note "Verify abuse contact evidence before creating an admin review entry."
3. Optionally enter a `Custom Email Note (Optional)`. This note will be included in the abuse report email sent to the provider.
4. Click `Report takedown`.
5. Orion shows "Capturing evidence and creating the admin review request..." while it captures a screenshot and page source and looks up the abuse contact. The button reads `Creating request` during this time.
6. When capture finishes, the popup shows the request status, for example `Takedown in progress`, the abuse email found, and "Evidence has been saved for admin review."
7. Click `Close`.

If the report URL belongs to a supported social platform, the popup opens on the `Social Takedown` tab instead, with the platform selected and the URL prefilled. See [Social Takedown](Profile-Tenant-and-Alert-Workflows#social-takedown).

To report a URL manually from the `Take Down` page:

1. Click `Report`.
2. Enter the `Target URL`, for example `https://example.com/path`. A URL without a scheme is treated as `https://`.
3. Optionally enter a `Custom Email Note (Optional)`.
4. Click `Report takedown`, or press Enter in the URL field. The button is disabled until a URL is entered.

The new request is added to the list after it is created.

You can close the popup while evidence is being captured. Capture continues and the button keeps showing `Creating request`. If capture has not finished after 10 minutes, the request is marked as failed with the reason "Evidence capture timed out".

When the abuse contact cannot be found, or evidence capture fails, the popup shows `Takedown request not created` and "No evidence entry was saved", followed by the reason, for example "No public abuse contact was found for this site." The request is still recorded with the `failed` status. It appears on the `Take Down` page, where a reviewer can retry or reject it.

Some providers use a web form for abuse reports. When the captured evidence says so, the popup shows "This platform uses a dedicated portal for abuse reporting." and an `Open Official Reporting Form` link.

Only one domain request can exist for each domain within a tenant. Once a request exists, the report button shows the current status label and is disabled. Trying to create a second request for the same domain returns "A takedown request already exists for this domain".

The takedown button changes to show the request state:

| Button label | Tooltip |
| --- | --- |
| `Initiate Takedown` | `Open Takedown Evidence Panel` |
| `Creating request` | `Creating takedown request` |
| `Capturing evidence` | `Takedown is unavailable` |
| `Takedown in progress` | `Takedown request is under review` |
| `Takedown reported` | `Takedown has been reported` |
| `Takedown denied` | `Takedown request was denied` |
| `Takedown failed` | `Takedown is unavailable` |

### Social Takedown

The `Social Takedown` tab reports social media accounts that impersonate a person or brand. Its title is `Profile Takedown` with the note "Report impersonating social accounts directly or via official portals."

Choose the platform from the `Platform` dropdown. The dropdown shows the selected platform with an `Automated` or `Manual` tag. Inside the dropdown:

- Use `Search 260+ platforms...` to search by platform name, domain, or category.
- Use `All`, `Auto`, or `Manual` to filter the list.
- Results are grouped under `Automated` and `Manual`. "No platforms found" appears when nothing matches.

Facebook is selected by default.

#### Automated Platforms

Orion submits the report automatically for nine platforms: Facebook, Instagram, Threads, TikTok, YouTube, Reddit, Quora, Pinterest, and Patreon. It uses browser automation to fill in each platform's official report form.

`Impersonation Profile URL` is required for every automated platform. Orion checks that the URL matches the selected platform:

- The host must belong to the platform, for example `facebook.com`. Threads accepts `threads.net` and `threads.com`, YouTube accepts `youtube.com` and `youtu.be`, and Pinterest accepts `pinterest.` domains and `pin.it`.
- The URL must include a profile path, or an `id` query parameter.
- Reddit URLs must use `/user/` or `/u/`. Quora URLs must use `/profile/`. TikTok URLs must use `/@username`.

An invalid URL shows "Please enter a valid profile URL." and `Launch Automated Takedown` stays disabled.

The other fields depend on the platform:

| Field | Platforms | Required |
| --- | --- | --- |
| `Impostor Handle or Name` | All except Reddit, YouTube, and Quora | Yes |
| `Email or Phone on impostor profile (Optional)` | Facebook | No |
| `Active Session` | Reddit, YouTube | Yes |
| `Reporter Legal Name` | All except Reddit, YouTube, and TikTok | Yes |
| `Contact Email` | All except Reddit, YouTube, and TikTok | Yes |
| `Government Photo ID` | Facebook, Instagram, Threads | Yes |
| `Proof Attachment (Optional)` | Pinterest | No |
| `Relationship to Patreon` (`Neither`, `Patron`, `Creator`) | Patreon | Yes |
| `Target` (`Me or my child`, `A celebrity`, `A business`) | Pinterest | Yes |
| `Pin or Board URL` | Pinterest | No |
| `Subject Line` | Patreon, Pinterest | Yes |
| `Violation Details` | All | Yes, except optional for Reddit, YouTube, and Quora |

Notes on these fields:

- `Reporter Legal Name` is prefilled with the tenant name, or your username if there is no tenant name.
- `Contact Email` is prefilled with the tenant's Orion Mail report mailbox. If there is none, it uses your account email or the tenant contact email instead. An `Orion Mail` tag appears next to the field when the address is an Orion Mail address, so platform replies reach Orion Mail.
- `Government Photo ID` and `Proof Attachment (Optional)` accept image files. Click `Attach Photo ID` to choose a file. The button then shows the file name. Click `Remove` to clear it.
- `Active Session` lists the sessions saved for Reddit or YouTube, shown as `@username` or `Session #` followed by the first characters of the session ID. These platforms submit from a signed-in account, so capture a session first. See [Capture and Maintain Browser Sessions](Graph-Investigation-Modules#capture-and-maintain-browser-sessions).
- For Reddit, YouTube, TikTok, and Quora, Orion fills in missing details before submitting. It takes the impostor name from the profile URL, the reporter name and email from your account, and a default description of the report.

To submit an automated social takedown:

1. Open the takedown popup and select the `Social Takedown` tab.
2. Choose an automated platform.
3. Fill in the required fields for that platform.
4. Click `Launch Automated Takedown`.
5. The button reads `Automating...`. A progress panel titled `Automating takedown runner...` shows a percentage and the current step: initializing browser automation, navigating to the platform support portal, filling the form, submitting the report, and waiting for confirmation. The steps advance on a timer while the request runs; they do not report live progress from the platform.
6. When the platform confirms, a `Takedown Submitted Successfully` card shows the result message. If the platform returned a ticket number, it is shown as `Ticket: #` followed by the number. A success notification also appears, the form is cleared, and the footer button changes to `Close`.
7. If the submission fails, a `Submission Failed` card shows the reason and an error notification appears. Correct the details and click `Launch Automated Takedown` again.

Use the close icon on a result card to dismiss it. Changing the platform also clears the result.

Social takedowns are submitted directly to the platform. They do not create an entry on the `Take Down` page and do not need reviewer approval.

#### Manual Platforms

All other platforms are manual. Orion has a reporting dossier for 251 of them, grouped into categories such as Social & Microblogging, Messaging & Community, Video & Streaming, and Developer & Tech. When you select a manual platform, Orion shows a card with:

- the platform name and an `Open Report Form` link to the platform's official reporting portal
- notes on how that platform handles impersonation reports, when available
- an `Abuse Email:` address with a `Copy Email` button (`Copied!` confirms the copy), when the platform publishes one

`Launch Automated Takedown` is not shown for manual platforms. You submit the report yourself on the platform's portal.

### Reviewing Takedown Requests

The `Take Down` page lists domain takedown requests, newest first, with up to 100 rows per page. The table columns are `ID` (row number), `Created`, `Target` (domain and full URL), `User` (username and user ID), `Status`, and `Action`.

The page supports:

- searching by target, abuse email, user, or report identifier with `Search target, email, user, report` (press Enter to search)
- the `Filter` panel, with a date range and a `Status` filter for `All`, `Pending`, `Accepted`, `Denied`, or `Failed`
- pagination
- `View`, to open the request report
- `Accept`, `Reject`, and `Retry`, depending on status
- `Report`, to create a request manually from a target URL
- the `Takedown Mail` button, to open takedown mail conversations

Requests that are still capturing evidence are not listed. When no requests match, the page shows "No takedown requests found for the selected filters." If the list cannot load, it shows "Unable to load takedown requests."

Click `View` to open the request report. It shows:

- the target and current status
- `Abuse contact`
- `Channel` (`Email` or `Web form`)
- `Requested by`
- `Created`
- `Reported`, once the abuse email has been sent
- `Target URL`

It also shows any `Failure reason`, `Rejection reason`, or `Analyst note` (the custom email note). Under `Captured evidence` you see the captured screenshot, which you can `Expand` or `Collapse`. If no screenshot was captured, the report shows the capture error or "No screenshot was captured for this site."

### Request Statuses

Request statuses have the same meaning on reports and on the review page:

| Stored status | Label | Meaning |
| --- | --- | --- |
| `capturing` | `Capturing evidence` | Orion is capturing evidence and looking up the abuse contact. The request is not yet listed for review. |
| `pending` | `Takedown in progress` | Evidence and an abuse contact were captured, and the request is waiting for a reviewer. |
| `accepted` | `Takedown reported` | A reviewer accepted the request and the abuse email was sent. |
| `denied` | `Takedown denied` | A reviewer rejected the request with a reason. |
| `failed` | `Takedown failed` | Evidence capture failed, no abuse contact was found, or capture timed out. The reason is shown under the status badge. |

### Accepting, Rejecting, and Retrying

The actions available on each row depend on its status:

| Status | Actions |
| --- | --- |
| `pending` | `Accept`, `Reject`, `View` |
| `failed` | `Retry`, `Reject`, `View` |
| `accepted` | `View` |
| `denied` | `View` |

Only one row action can run at a time.

**Accept.** Accepting a pending request emails the captured abuse contact through Orion Mail, from the owning tenant's mail account. The subject is `Urgent: Takedown Request for <domain> [TD-<request id>]`. The message asks the provider to suspend the domain and refers to the attached screenshot and HTML evidence. Any custom email note is included as an "Additional Analyst Note". The request then moves to `Takedown reported` and the source report shows the same label. Accepting requires an activated tenant mail account; see [Tenant Mail Account Activation](Profile-Tenant-and-Alert-Workflows#tenant-mail-account-activation).

**Reject.** Rejecting opens `Reject takedown request`, which shows the target and asks for a `Rejection reason`. The prompt reads "Provide the reason admins will see in the request history." The reason is required and can be up to 500 characters. A reason made only of spaces shows "Reason cannot be blank." Click `Reject request` to confirm; the button reads `Rejecting...` while it saves. The request moves to `Takedown denied` and the reason appears in the request report. Accepted requests cannot be rejected.

**Retry.** Retrying a failed request clears the old evidence and captures fresh evidence, keeping the original custom note. The button reads `Retrying` while capture runs. When capture succeeds the request returns to `Takedown in progress`; otherwise it stays `Takedown failed` with the new reason.

### Tenant Mail Account Activation

Takedown emails are sent from the reviewing tenant's Orion Mail report mailbox. Before accepting requests, the tenant mail account must be activated and its passwords and keys configured.

When the mail account is not activated:

- The `Takedown Mail` button on the `Take Down` page shows `Mailbox Needs Activation`.
- `Accept` is disabled, and its tooltip reads "Tenant mail account must be activated first".
- If an accept is attempted, the page shows "Please activate your tenant mail account and configure passwords/keys before accepting takedown requests."

If Orion cannot check the mail account status, it treats the account as not activated. While the account is not activated, Orion checks the status again whenever you return to the browser tab, so the warning clears after activation without a page reload.

> **Activate before reviewing**
>
> Rejecting and retrying requests still work while the mail account is not activated. Only accepting, which sends the abuse email, is blocked.

### Takedown Mail Conversations

The `Takedown Mail` page holds replies from abuse contacts to the takedown emails your tenant has sent. Open it with the `Takedown Mail` button on the `Take Down` page, or at `/dashboard/profile/take-down-mail`. The button shows the number of unread replies, up to `99+`.

The page heading is `Takedown Mail`, with the description "Replies from abuse contacts for your takedown requests." Use the back arrow to return to the `Take Down` page.

The inbox lists one row per conversation, newest first. Each row shows:

- the other party's address, or `Unknown sender`
- the subject
- a preview of the latest message, starting with `You: ` when you sent it
- the date

Conversations with unread replies are highlighted and marked with a dot. Opening the `Takedown Mail` page marks all takedown mail as read and resets the unread count. When there is no mail yet, the page shows "No takedown mail yet" and "Replies from abuse contacts will appear here."

To read and reply to a conversation:

1. Click a conversation row. The latest message opens with its subject, a `Sent` or `Inbox` label, the sender, the date, the recipient, and the message body.
2. If the conversation has more than one message, the `Conversation` section lists the others with the message count. Click a message to read it.
3. Click `Reply`. A reply box opens, addressed to the other party.
4. Type your reply. To add files, click `Attach`; you can attach several files and remove each one before sending.
5. Click `Send`, or press Ctrl+Enter (Cmd+Enter on macOS). The button reads `Sending...` while the message goes out. The subject is prefixed with `Re: ` if it is not already a reply.
6. After sending, the conversation reloads with your reply included.
7. Click `Inbox` to return to the conversation list.

If a reply cannot be sent, the reply box shows the error, for example "Unable to send reply."

### Messages and Errors

| Message | Where it appears | What it means |
| --- | --- | --- |
| `Takedown request not created` / "No evidence entry was saved" | Domain tab | Evidence capture failed or no abuse contact was found. The reason follows. |
| "No public abuse contact was found for this site." | Domain tab, request failure reason | The target site does not publish an abuse email. |
| "Evidence capture timed out" | Request failure reason | Evidence capture took longer than 10 minutes. |
| "A takedown request already exists for this domain" | Domain tab | Your tenant already has a request for this domain. |
| "Target URL is required." | Domain tab, manual mode | No target URL was entered. |
| "Please enter a valid profile URL." | Social tab | The profile URL does not match the selected platform. |
| "The selected session could not be found." | Social tab | The chosen Reddit or YouTube session no longer exists. |
| "The selected session is unreadable. Please recapture the session." | Social tab | The saved session cannot be used; capture it again. |
| "Reddit takedown requires an authenticated session." / "YouTube takedown requires an authenticated session." | Social tab | No session was selected for Reddit or YouTube. |
| `Submission Failed` | Social tab | The platform did not confirm the report. The reason follows. |
| "Tenant mail account must be activated first" | `Accept` tooltip | The tenant mail account is not activated. |
| "Tenant mail account is not activated. Please activate your tenant mail account and configure passwords/keys before accepting takedown requests." | `Take Down` page | An accept was attempted before mail activation. |
| "No abuse email found in captured evidence" | `Take Down` page | The request has no abuse contact to email. |
| "Denied takedown requests cannot be accepted" | `Take Down` page | The request was already rejected. |
| "Accepted takedown requests cannot be denied" | `Take Down` page | The request was already accepted. |
| "Root admin access is required" | `Take Down` and `Takedown Mail` pages | Your account is not a takedown reviewer for this tenant. |
| "Unable to accept takedown request." / "Unable to reject takedown request." | `Take Down` page | The action failed for another reason. |

## Manage IOCs

The IOC management page allows tenants to maintain the set of monitored values used in searches and alerting.

Capabilities include:

- IOC category search
- horizontal category browsing
- adding IOC values
- IOC import from CSV
- CSV upload action for bulk IOC upload
- downloading the CSV template
- removing IOC values
- clearing all IOC values

This page is especially important for tenant-driven monitoring workflows.

CSV imports must use an exact `key,value` header. Files must be CSV format, no larger than 1 MB, and each key must match a supported IOC entity key. Duplicate values are ignored during import.

Some tenants can be marked for Privileged IOC handling. When that protection applies, users without the required permission can review IOC values but cannot add, remove, clear, or upload IOC values for that tenant. The page shows a permission warning when IOC editing is disabled.

Example CSV structure:

```text
key,value
domain,example.com
email,analyst@example.com
ip,203.0.113.10
url,https://example.com/login
```

After import, review the visible IOC counts before running tenant alert scans. Invalid keys or oversized files should be corrected before retrying the import.

The tested tenant IOC workflow includes:

- opening the IOC page from the tenant profile area
- switching across IOC category tabs
- adding values in multiple categories
- importing values from a CSV template
- adding monitored email values for downstream alerting
- returning to the tenant homepage and triggering follow-up scanning actions

## Statistics

The `Statistics` page in the profile area reuses the insight-oriented summary experience for users who want a visual overview without returning to the main homepage.

## Profile Consolidated View

The profile area also contains a consolidated-search view. Functionally, it behaves like the main consolidated workspace but sits within profile and tenant-oriented workflows.

## Monitoring

Monitoring is an operational profile workspace that groups monitoring-related tabs. Depending on role and tenant configuration, the visible tabs can include:

- `Log Manager`
- `Auditlog`
- `Event Management`

Admins can see Log Manager. Admins and maintainers can see Auditlog. Event Management appears only for admins or maintainers when the tenant has event management enabled.

## Event Management

Event Management is the SIEM-style event search workspace. It is available from the profile area or the Monitoring tab when enabled.

Capabilities include:

- searching SIEM events
- using IOC-style search tags such as all, domain, email, and IP
- validating domain, email, and IP input
- filtering by date range
- paginating large event result sets
- expanding a result to inspect raw event fields and extracted IOCs

## Log Manager

Log Manager is an admin-only operational log viewer.

Capabilities include:

- filtering logs by type: `INFO`, `WARNING`, or `ERROR`
- filtering by available log date
- paginating log entries
- deleting an individual log file
- flushing all logs after confirmation
- reviewing file size and log metadata

Use Log Manager for operational troubleshooting, not analyst investigation.

## Feeder

Feeder is the source/rule intake workspace for users with feeder access.

The Feeder workspace includes:

- a rule catalog dropdown
- grouped Social Media rules for supported social platforms
- an `Add` tab for uploading parser files or saving URL values
- a `View` tab for uploaded scripts
- a `Values` tab for stored rule values where supported
- search, sorting, pagination, preview, enable/disable, delete, and clear controls
- owner transfer for admins

Upload rules depend on the selected rule type:

- Python parser uploads must use `.py` files no larger than 1 MB.
- Shared session uploads must use `.zip` files.
- Value-backed rules accept newline-separated URL values.
- Shared rules require the parser file before adding values.

Feeder data is used by collection workflows. It should be managed carefully because enabling, disabling, clearing, or deleting entries affects future ingestion behavior.

## Case Management

Case Management is the investigation workspace for turning alerts, findings, and analyst leads into tracked cases. It is available from the profile area when the user has the required case-management access.

Common entry points include:

- `Profile > Case Management`
- `Profile > Case Management > Tracking Board`
- `Profile > Case Management > Case Details`
- shared case links
- admin tenant alert views inside case management

Case visibility and allowed actions depend on role:

| Role or access pattern | Typical capabilities |
| --- | --- |
| Admin | create, assign, update, archive, unarchive, close, share, export, and review tenant alert case flows |
| Maintainer/member with access | create, assign where permitted, update, archive, share, export, and close eligible cases |
| Analyst with case-management permission | view assigned or permitted work, update allowed case fields and task state, review evidence, and contribute comments |
| Shared-link viewer | view only the shared case material allowed by the generated share link |

### Case List, Filters, And Analytics

The Case Management landing page has three working modes where permissions allow them:

- `Case List` for day-to-day triage and opening cases
- `Analytics` for summary charts and workload review
- `Alerts` for admin tenant-alert review inside the case-management context

The case filter row applies to the list and analytics modes. It supports:

- case-list scope selection for open or archived cases where the user can manage cases
- free-text search across case ID, title, and description
- status filtering
- severity filtering
- priority filtering
- searchable case-type filtering
- sort order selection

The same filter state is used by the list and analytics panel. For example, if the user searches for a case ID and switches to `Analytics`, the analytics counts and charts reflect the filtered set rather than silently reverting to all cases.

The analytics panel shows:

- visible cases compared with total cases
- active case count
- critical-severity case count
- high-priority case count
- unassigned case count
- open-task count
- artifact count
- average case age and stale case count
- status distribution
- severity distribution
- priority distribution
- case-type distribution
- intake-source distribution
- task-status distribution
- analyst workload
- `Needs Attention` cases

Use analytics when a lead or administrator needs to understand workload, stale investigations, unassigned work, or high-risk cases before assigning analysts or moving cases through the tracking board.

![Add case drawer](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/case-management-add-20260326.png)

<sub>Case creation drawer with the core case fields and primary entity form.</sub>

When adding a case, users define:

- case title and investigation description
- case type and intake source
- status, severity, and priority
- tags for triage and reporting
- primary entity, such as a person, organization, email, domain, IP, URL, account, credential, or infrastructure indicator

Recommended case creation flow:

1. Create the case with a clear title, severity, priority, and intake source.
2. Add a primary entity before adding secondary evidence.
3. Attach artifacts or report references while the source context is still fresh.
4. Assign analysts or tasks if follow-up work is needed.
5. Use the tracking board for status movement rather than editing status informally.

The case details page keeps the case record organized into independent sections. Each section has its own add or edit action, and side drawers are used for focused data entry.

![Case detail view](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/case-management-view-20260326.png)

<sub>Case detail view with closure, case metadata, entity context, evidence, and analyst workflow sections.</sub>

The main case details section shows the title, description, case ID, type, intake source, status, severity, priority, tags, assigned analysts, PDF export, and share-link actions.

PDF export is intended for handoff and reporting. Share links are intended for controlled review of a case without giving the recipient broader application access. Revoke case shares when external review is complete.

Primary Entity stores the main subject of the investigation. Related Entities are additional people, domains, accounts, assets, indicators, sources, or actors connected to the case.

The case details page also exposes a case-level Nexus assistant where enabled. This assistant receives the current case details as its working context, so it is useful for summarizing case state, asking what evidence is already attached, preparing handoff notes, or identifying likely next steps from the visible case record. It is separate from public case shares; shared-link viewers do not receive broader application access through the assistant.

### Case Artifacts

Artifacts store evidence and supporting material. Common artifact types include screenshots, uploaded files, URL captures, raw alerts, log excerpts, email headers, chat transcripts, linked reports, and generic evidence.

Artifact records include:

- title
- type
- source
- captured date
- description
- optional URL for URL-capture artifacts
- optional files for screenshot and file artifacts
- optional linked report metadata for report artifacts

Artifact cards show the title, type, source, captured date, description, URL actions, linked-report actions, and file actions where relevant.

#### Linked Report Artifacts

When the artifact type is `Report`, the user can attach an existing Orion report instead of only typing a free-form artifact description.

The linked-report workflow is:

1. Add or edit an artifact.
2. Set artifact type to `Report`.
3. Choose a report source.
4. Search for a report title.
5. Select a result from the report dropdown.
6. Save the artifact.
7. Use `View Report` from the artifact card when the linked report needs to be reopened.

Supported report sources are:

- `General Intelligence`
- `Data Breach`
- `Compromise Monitoring`
- `Social`
- `Feed`
- `Exploit`
- `Stealer Logs`

If no result matches the search term, the dropdown shows the empty state. Clearing the selected report removes the linked report ID and title from the artifact before saving.

#### Artifact Files And Integrity

Screenshot and file artifacts support multiple uploaded files. Screenshot artifacts accept PNG files. File artifacts accept PDF, JPG, PNG, TXT, or DOCX files. The current UI allows up to five files per artifact.

Saved artifact files show the file name and an integrity badge. Users with case-management authority can:

- download a file
- verify a file's integrity
- delete a file from an open case

Integrity verification compares the stored file against the case artifact record and updates the badge to `Verified` or `Integrity Failed`. Failed integrity disables download for that file so users do not rely on evidence that no longer matches its stored integrity record.

Analyst-style users without the required management permission can review artifact files, but they cannot run artifact integrity verification.

Tasks track follow-up work for analysts. A task can hold status, priority, assignee, due date, description, and links to relevant entities or artifacts.

Linked Cases connect the current case to other case records. Links can mark duplicates, parent or child cases, follow-ups, escalations, shared actors, shared victims, shared infrastructure, or general related cases.

Comments provide the analyst discussion thread for the case. Use comments for review notes, handoff context, evidence interpretation, or follow-up decisions. Comment authors can be opened through the user sidebar where supported.

Closure records the final outcome. It includes the closure reason, summary, resolution notes, who closed the case, and the close time. Closing a case is the point where the investigation outcome becomes part of the case report and exported PDF.

### Case Status Lifecycle

Case status changes follow a fixed tracking-board flow:

1. `new`
2. `intake_review`
3. `under_investigation`
4. `evidence_collection`
5. `verification`
6. `regulatory_action`
7. `legal_review`
8. `resolved`
9. `closed`

Status changes must be made from the tracking board, require a reason, and can move only one step forward or backward. A case cannot be moved back to `new`, and a closed case cannot be moved to another status.

Each board move stores the submitted reason in the case status history. Use concise reasons that explain why the case moved, because this history supports handoff, review, export preparation, and later audit of the investigation timeline.

Closure is handled separately from board movement. A case can be closed only from the case details closure section, only after it reaches `resolved`, and only by admins, maintainers, or the case creator.

Archived cases are read-only for update-style actions. Analyst access is intentionally narrower than admin or maintainer access: analysts can view assigned work and update their allowed task state, but case assignment, case status movement, and closure remain restricted.

### Admin Tenant Alerts In Case Management

Administrators can review tenant alert categories from the case-management area when the workflow is enabled. This view is useful when an alert needs to become a case, be compared with existing cases, or be reviewed across tenants.

Use this path when:

- a tenant alert requires administrative triage
- a category alert needs to be linked to active case work
- a default or administrative tenant needs to inspect alerts for another tenant
- alert review and investigation status need to be handled together

## Tenant Settings

Tenant Settings holds your tenant's identity, contact details, custom domain, webmail domain, outgoing mail server, alert integrations, alert schedule, and privacy options. The page title is `Tenant Data`. Sections appear in this order:

1. `Profile`
2. `Contacts, Users & Address`
3. `Custom Domain`
4. `Webmail Configuration`
5. `Network Configuration`
6. `Alert Integrations`
7. `Alert Schedule`
8. `Privacy & Access`

Each section has its own `Save changes` button. A button stays disabled until you change something in that section, and saving one section does not save the others.

> **Who sees which sections**
>
> The header, `Profile`, and `Alert Integrations` are shown to every user who can open the page. All other sections are shown only to tenant users (not platform administrators) whose tenant does not hold the `free` license. `Custom Domain` is shown only on a primary tenant. Saving tenant details requires the maintainer license, and the root/default tenant cannot be changed from this page.

Alert scanner categories are not set on this page. Use `Alert scanner settings` on the Tenant Homepage instead.

### Tenant Data header and Profile

The header shows the tenant image and a `Licenses assigned` line listing the tenant's licenses, or `No licenses assigned`.

To change the tenant image:

1. Click the round image. `Change` appears when you hover over it.
2. Choose an image file. It uploads straight away; you do not need to save.
3. To go back to the default image, click the `✕` button on the image.

The `Profile` section summarizes the tenant in four read-only tiles:

| Tile | Shows |
| --- | --- |
| `Tenant Name` | The tenant name, or `Unnamed Tenant` |
| `Location` | City/state and country, or `Location will appear here` |
| `Assigned Quota` | The number of users assigned to the tenant |
| `Licenses Count` | The number of licenses the tenant holds |

![Tenant settings page](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/tenant-settings-20260326.png)

<sub>Tenant settings and tenant-level license summary.</sub>

### Contacts, Users & Address

This section has the tenant's contact details.

| Field | Editable | Notes |
| --- | --- | --- |
| `Email Address` | No | The email address of the signed-in account |
| `Phone` | Yes | Digits only, with an optional leading `+` |
| `Assigned User Quota` | No | Set by an administrator or the primary tenant |
| `Country` | Yes | Letters, spaces, and hyphens only |
| `City/State` | Yes | Letters, spaces, and hyphens only |

Characters that are not allowed are removed as you type. Click `Save changes` to store the phone, country, and city/state.

### Custom Domain

A custom domain lets your users open the workspace at your own hostname, for example `app.acme.com`, instead of the tenant's standard Orion address. Only a primary tenant can set a custom domain. Sub-tenants do not see this section, and the backend rejects a custom domain for any tenant that is not primary.

The badge next to the section title shows the current state:

| Badge | Meaning |
| --- | --- |
| `Not configured` | No domain has been entered |
| `Unverified` | A domain is entered but has not passed verification, or you have edited it and not saved yet |
| `Verified` | The saved domain passed verification |

To set up a custom domain:

1. Enter the hostname in `Domain Hostname`, for example `app.acme.com`. The value is stored in lowercase, and any `https://`, port, or trailing dot is removed.
2. Read the records under `Domain DNS Setup` and add them at your DNS provider. Keep them DNS only, not proxied.
3. Click `Save changes`. Saving clears any earlier verification and turns off custom webmail, then runs verification straight away.
4. If verification fails, read the message under `Verification failed`, fix the DNS records, wait for them to propagate, and click `Verify Domain`.

The records shown depend on the hostname you enter:

| Hostname entered | Record label | Type | Name / Host | Target / Value |
| --- | --- | --- | --- | --- |
| Subdomain, such as `app.acme.com` | `Primary Domain (CNAME) · required` | CNAME | `app.acme.com` | The platform's custom-domain target (`domains.orionintelligence.org` unless your deployment sets another) |
| Subdomain, such as `app.acme.com` | `Sub-tenants Wildcard (CNAME) · optional` | CNAME | `*.app.acme.com` | The same target |
| Root domain, such as `acme.com` | `Primary Domain (A) · required` | A | `acme.com` | `144.76.157.34` |

The `Verify Domain` button appears once a domain is saved and has no unsaved edits. It reads `Re-verify Domain` after a successful verification, and `Verifying...` while the check runs. Verification checks that:

- the hostname resolves in DNS
- it points to this platform, either by IP address or through a CNAME to the platform target
- it does not also point to other addresses, for example through registrar forwarding or parking
- when the deployment has a custom-domain target, a wildcard record for sub-tenants (`*.<your domain>`) also points to the platform

The hostname must also meet these rules:

- it has at least a name and a top-level domain of two or more letters
- each label is 1–63 letters, digits, or hyphens and does not start or end with a hyphen
- it is not an IP address, is not the platform's own domain, and is not a subdomain of the platform's tenant base domain
- it is not already used by another tenant, and is not a subdomain of another tenant's verified custom domain

When verification succeeds, the badge changes to `Verified` and a link to the domain appears next to `Domain Hostname`.

To remove the custom domain, clear `Domain Hostname` and click `Save changes`. The page confirms with `Custom domain removed.`

Once verified, the custom domain is used as follows:

- The custom domain opens your primary tenant. `www.<your domain>` opens the same tenant.
- With the wildcard record in place, `<sub-tenant slug>.<your domain>` opens that sub-tenant.
- Links that Orion generates for your tenant use the verified custom domain.
- HTTPS certificates are issued automatically on the first visit, only for verified custom domains and their mail hosts.
- The tenant's standard Orion address keeps working.
- Users sign in on their own tenant's address. An account from one tenant cannot sign in through another tenant's domain.

### Webmail Configuration

This section decides which domain your Orion Mail mailboxes use. By default mailboxes use `mail.orionintelligence.org`. With a verified custom domain, a primary tenant can switch to a mail domain of its own.

The badge next to the section title shows the current state:

| Badge | Meaning |
| --- | --- |
| `Using Default Orion Mail` | Mailboxes use `mail.orionintelligence.org` |
| `Custom Domain Active` | Custom webmail is on and the custom domain is verified |
| `Configured by Primary Organization (Read Only)` | Shown to sub-tenants, which take this setting from their primary tenant |

The mail domain is always built on the root of your custom domain, not on the full hostname. Orion takes the last two labels of the custom domain as the root.

| Custom domain | Primary tenant mail domain | Sub-tenant mail domain |
| --- | --- | --- |
| `app.acme.com` | `mail.acme.com` | `<sub-tenant slug>mail.acme.com` |
| `acme.com` | `mail.acme.com` | `<sub-tenant slug>mail.acme.com` |

To turn on custom webmail as a primary tenant:

1. Set up and verify your custom domain first. Until it is verified and saved, the toggle is disabled and the page shows `Configure and verify your custom domain above to enable custom webmail addresses.`
2. Add the records listed under `Mail DNS Setup` at your DNS provider.
3. Click `Use Custom Domain for Webmail`. The text under it changes to `Mailboxes are created as user@mail.<root domain>`.
4. Click `Save changes`. The badge changes to `Custom Domain Active`.

`Mail DNS Setup` appears once a domain is entered in `Custom Domain`. For `app.acme.com` it lists:

| Record label | Type | Name / Host | Target / Value | Priority |
| --- | --- | --- | --- | --- |
| `Mail Exchange (MX)` | MX | `mail.acme.com` | `mail.orionintelligence.org` | 10 |
| `Sender Policy Framework (SPF)` | TXT | `mail.acme.com` | `v=spf1 include:mail.orionintelligence.org ~all` | |
| `Webmail (A)` | A | `mail.acme.com` | `144.76.157.34` | |

Orion does not check these mail records when you save. Add them before you turn the setting on, or mail for the new domain may not be delivered.

To go back to the default domain, click the toggle off and click `Save changes`. Changing or removing the custom domain also turns custom webmail off.

Sub-tenants cannot change this setting. A sub-tenant's mailboxes use its primary tenant's mail domain, with the sub-tenant slug in front, while the primary tenant has custom webmail on.

For the mailbox itself, see the Orion Mail chapter.

### Network Configuration

`Network Configuration` holds the tenant's outgoing mail account, described on the page as `Mail delivery settings.` If the tenant has no saved account, Orion uses the platform's mail settings.

| Field | Meaning |
| --- | --- |
| `ACCOUNT MAIL` | The sending email address |
| `ACCOUNT MAIL PASSWORD` | The password for that account |
| `ACCOUNT SMTP SERVER` | The SMTP server hostname |
| `ACCOUNT SMTP PORT` | The SMTP server port |

To save the mail account:

1. Fill in all four fields. The password field is empty each time the page loads, so enter the password again whenever you save.
2. Click `Save changes`. Orion sends a test email, `SMTP configuration test`, to `ACCOUNT MAIL` with the entered settings and saves only if the test succeeds. On production deployments the connection uses SSL.
3. If the test fails, the page shows `Mail configuration is not working`.

Click `Verify Configuration` to send the same test email with the saved settings. The result is `Mail configuration is working` or `Mail configuration is not working`. Unsaved changes are not tested.

### Alert Integrations

`Alert Integrations` forwards tenant alert notifications to Slack and Jira. Both providers are listed. Each row shows `Connected` or `Not connected`. Once connected, Slack shows the workspace and channel and Jira shows the site.

Expand a row to see its OAuth fields and connection notes:

- `SLACK CLIENT ID` and `SLACK CLIENT SECRET`, with the `Slack OAuth redirect URI for tenant connections`
- `JIRA CLIENT ID` and `JIRA CLIENT SECRET`, with the `Jira OAuth callback URI for tenant connections`

The redirect URI is your current address followed by `/api/alert-connectors/slack/callback` or `/api/alert-connectors/jira/callback`. Register it in the Slack or Atlassian app before connecting. The client secret is never shown after it is saved; the field shows `Configured` instead.

To connect a provider:

1. Expand the provider row, enter the client ID and client secret, and click `Save changes`.
2. Click `Connect` on the provider row. It opens the provider's authorization page in a new tab.
3. Approve access. The provider returns you to Tenant Settings.
4. To authorize again, for example to pick a different Slack channel, click `Reconnect`.

`Connect` is disabled until OAuth credentials are saved for that provider. If the saved settings cannot be loaded or saved, the section shows `Alert integration configuration is invalid`.

![Tenant Slack alert integration](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/tenant-alert-integrations-slack-20260326.png)

<sub>Tenant alert webhook integrations showing Slack as the only available configured connector.</sub>

### Alert Schedule

`Alert Schedule` sets when automated alert scans run for the tenant.

1. Click the time field. It reads `Use default schedule` when no time is set.
2. Choose an hour (00–23) and a minute (in 5-minute steps).
3. Click `Save changes` in `Privacy & Access`. This section has no save button of its own.

To go back to the default schedule, click `×` in the time field and save `Privacy & Access`. The default schedule runs daily at 02:00. Both the default and custom times are in the platform's alert time zone, Australia/Sydney.

### Privacy & Access

`Privacy & Access` controls profile visibility, alert visibility, and access to Event Management. Click a toggle card to switch it, then click `Save changes`.

| Toggle | Default | When on | When off |
| --- | --- | --- | --- |
| `Allow User Profile Visibility` | On | `Users can manage their profile visibility` | `User profile visibility is disabled for this tenant`; other users who open a profile from this tenant see `Profile hidden by tenant` |
| `Allow Event Management` | Off | `Event Management is enabled for this tenant`; Event Management appears in Monitoring for admins and maintainers | `Event Management is disabled for this tenant` |
| `Allow Admin Alert Visibility` | On | `Tenant alerts are visible to admin` | `Tenant alerts are hidden from admin` |
| `Allow Parent Tenant Alert Visibility` | On | `Tenant alerts are visible to parent tenant` | `Tenant alerts are hidden from parent tenant` |

Only sub-tenants see `Allow Parent Tenant Alert Visibility`. It sits next to the admin visibility toggle, and the two are independent: hiding alerts from administrators does not hide them from the primary tenant, and hiding them from the primary tenant does not hide them from administrators. Turning either toggle off also removes the tenant from the alert-access lists of users on the side that lost visibility.

---

← [Links, Support, and External Navigation](Links-Support-and-External-Navigation) · [Orion Core](Orion-Core) · [User and Tenant Administration](User-and-Tenant-Administration) →
