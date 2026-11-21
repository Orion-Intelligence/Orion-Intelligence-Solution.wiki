← [Profile, Tenant, and Alert Workflows](Profile-Tenant-and-Alert-Workflows) · [Orion Core](Orion-Core) · [System Administration](System-Administration) →

## Tenant Users

The `Users` view is the main tenant user-management page.

It supports:

- viewing users in a table or mobile card layout
- adding a user
- expanding a user row for details
- changing status
- editing assigned licenses
- editing user permissions where available
- limiting alert-administration visibility to all tenants or selected tenants where enabled
- deleting a user

Displayed information commonly includes:

- username
- email
- role
- status
- subscription
- licenses
- permissions
- alert access scope where enabled

The page also respects quota-based restrictions.

Per-user permissions are assigned here when adding or editing a user. Assignable permissions include `Case Management`, `Orion Mail`, and `Dismiss Result`. The `Dismiss Result` permission controls who can dismiss or restore stealer-log and credential results for the tenant (see [Dismissing Results](Stealer-Logs#dismissing-results)); users without it can view results but cannot dismiss them.

The broader tested user-management lifecycle also covers:

- creating multiple users with different roles and license mixes
- verifying role- and license-based sidebar visibility after login
- triggering subscription or paywall behavior for limited-license users
- showing near-expiry trial state messaging where applicable

![Tenant users page](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/tenant-users-20260326.png)

<sub>Tenant user-management view with quotas, roles, and licenses.</sub>

## Tenant Administration

The `Tenants` view is used by higher-privilege roles to manage tenant records across the platform.

It supports:

- reviewing tenant information
- expanding a tenant for detail and editing
- changing verification state
- changing quota
- marking a tenant as a primary tenant and setting the tenant quota that limits how many sub-tenants it may hold
- reviewing and editing sub-tenants as the maintainer of a primary tenant
- changing status
- updating tenant licenses
- setting tenant alert run time in `HH:mm` 24-hour format
- controlling whether tenant alerts are visible to admins
- configuring allowed alert scanner categories
- enabling Privileged IOC handling where required
- assigning which tenants a user can view in tenant-alert administration workflows
- deleting a tenant and its associated users and keys after confirmation

Displayed fields include:

- company name
- country
- subscription
- verification state
- user quota
- primary tenant state and tenant quota
- the owning primary tenant on sub-tenant records
- status
- license assignments
- alert visibility and alert run-time settings where enabled
- privileged IOC state where enabled

Admin tenant-alert views can summarize alerts across visible tenants, filter or search tenants from a multi-select dropdown, open category-specific alert drilldowns, review risk summary cards, and export a tenant's alerts as a PDF report.

Administrators delete top-level tenants, and the maintainer of a primary tenant deletes its own sub-tenants. The root/default tenant cannot be deleted, and an administrator cannot delete or edit a sub-tenant directly; those records are managed through their primary tenant.

To delete a tenant:

1. Sign in as an administrator, or as the maintainer of the primary tenant that owns the sub-tenant, and open `Tenants`.
2. Find the tenant and select its red delete button.
3. Review the confirmation message and select `Yes, Confirm`.
4. Confirm that the tenant disappears from the list.

This permanently removes the tenant and its associated users and keys. Deleting a primary tenant also removes every sub-tenant beneath it, together with their users and keys.

### Primary Tenants and Sub-Tenants

**Secondary tenant** and **sub-tenant** mean the same thing: a tenant owned by a primary tenant. The hierarchy has one parent-child level; a sub-tenant is not another independent primary tenant.

| Tenant type | Who manages it | Relationship |
| --- | --- | --- |
| Root/default tenant | Platform administrators | Platform administration and top-level provisioning. |
| Standalone tenant | Its maintainer for permitted operations; administrators for platform-controlled settings | No parent and no sub-tenants. |
| Primary tenant | Its maintainer, within administrator-assigned limits | Owns and manages its sub-tenants. |
| Secondary / sub-tenant | Its own maintainer for local users and settings; its primary maintainer for tenant administration | Belongs to one primary tenant. |

#### Create a Primary Tenant

1. Register a top-level tenant through signup on the root platform domain and complete its verification and onboarding.
2. Sign in as a platform administrator and open **Tenants**.
3. Expand the tenant, enable **Primary Tenant**, and set **Tenant Quota** and **User Quota**.
4. Review its status, verification, and licenses, then save.
5. Give the primary maintainer the tenant's dedicated URL for onboarding its sub-tenants.

Promotion raises quotas to the primary defaults when they are lower: **15 users** and **5 sub-tenants**. Non-primary tenants accept a user quota of up to **8** from this page. Review the saved values rather than assuming the pre-promotion limits remain unchanged.

#### Create a Secondary / Sub-Tenant

1. Open the **primary tenant's URL** and select **Sign Up**. Signup on the root platform domain creates a top-level tenant instead.
2. Complete the signup details for the new organization and follow the verification email, which points back to the primary tenant URL.
3. As the primary maintainer, open **Tenants** and review the new sub-tenant's verification, status, licenses, and user quota.
4. Allocate the sub-tenant's permitted quota and licenses, then save.
5. Use the sub-tenant's dedicated URL to sign in as its maintainer, finish onboarding, and add its users in **Tenant Users**.

If the primary tenant has reached its tenant quota, **Sign Up** is hidden and signup is refused until a sub-tenant is removed or the quota is increased. **Add User** in Tenant Users creates an account in an existing tenant; it does not create a secondary tenant.

#### Allocate Quotas and Licenses

The primary user quota covers its own counted users **plus the user quotas reserved for its sub-tenants**. Maintainer accounts are excluded from user counts. For example, with a primary quota of 15, four counted primary users and sub-tenant reservations of 3 and 5 consume 12 slots, leaving 3 available. Each sub-tenant is also limited by its own reservation.

A sub-tenant created through signup starts with a user quota of **1** if there is room in the pool, or **0** otherwise. Freeing a reserved slot may require lowering the sub-tenant's allocation; deleting a user alone does not reduce that reservation.

The primary maintainer can:

- review and administer its own sub-tenants in **Tenants**;
- change verification, status, and user quota within the available pool;
- assign licenses from the set held by the primary tenant;
- enable Privileged IOC or the AI endpoint only when the primary already has that capability;
- require a password reset for a sub-tenant maintainer;
- review sub-tenant alerts when parent visibility is enabled;
- review takedown requests owned by its tenant family.

Administrators manage sub-tenants through the primary tenant rather than editing or deleting them directly. Turning off **Primary Tenant** disables its sub-tenants. Reducing the primary's licenses also trims its sub-tenants' license sets. Deleting a primary tenant deletes its sub-tenants and their users and keys as well.

#### When Access Is Temporarily Disabled

A missing, unverified, disabled, or no-longer-primary parent can block its sub-tenants. Exceeding the primary's user or tenant quota can also block associated sub-tenant accounts. The responsible operator sees the relevant quota warning and must reduce usage or reserved quotas, remove tenants where appropriate, or obtain an increased allocation.

When a signed-in account is blocked, the **Account temporarily disabled** screen directs the user to their network administrator and provides **Log out**. Some quota or account-verification failures can instead prevent sign-in; pass that message to the responsible administrator. The screen does not disclose the underlying administrative reason. A sub-tenant member's subscription checks also follow the primary tenant's subscription state.

For the corresponding backup permissions, see [Backup and Restore](System-Administration#backup-and-restore).

### Dedicated Tenant Subdomains and White-Labeling

Each tenant uses a dedicated subdomain, such as `<tenant-slug>.<platform-domain>` (`<tenant-slug>.localhost` in local environments). Tenant accounts sign in through that tenant URL, keeping authentication isolated from the main platform domain. The platform resolves the tenant from the request host on every call, so the branding, public configuration, signup availability, and login screen a visitor sees are the ones belonging to that subdomain. A host that matches no tenant is rejected.

Branding is tenant-scoped, so the application name, favicon, light and dark logos, and public header links can be customized without changing other tenants.

Who can change branding:

- an administrator can change every platform setting for the tenant being edited
- a user holding the `maintainer` license can change the branding of its own tenant only, limited to the application name, the onion address, and the public data-source, adversary, and pricing links
- settings such as version, allowed language, admin-panel visibility, backup schedule, and platform mail credentials stay administrator-only
- a maintainer cannot edit another tenant's settings, including the settings of its own sub-tenants

Brand assets:

- three images are white-labeled per tenant: the primary logo used as the favicon, the wide light logo, and the wide dark logo
- uploads are limited to image files of at most 100 KB
- each tenant's uploads are stored against that tenant, so one tenant's logo never appears on another
- removing a custom asset restores the stock image shipped with the platform
- a tenant that has not uploaded an asset automatically falls back to the stock image
- replacing an asset takes effect immediately, because asset URLs are versioned

New tenants start from an inherited brand. When a tenant is created, its settings and uploaded logos are copied from a source tenant: the parent tenant for a sub-tenant, and the root tenant for a top-level tenant. A sub-tenant therefore opens already wearing the white-label identity of its primary tenant, and can then diverge from it. Version, language, admin-panel, and onion values are not inherited, and the AI endpoint starts disabled until it is enabled for that tenant.

The tenant image shown on the tenant overview is separate from these brand assets and is uploaded from `Tenant Settings`.

![Tenant white-label branding settings](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/system-settings-20260326.png)

<sub>Brand assets and application identity controls used for tenant-level white-labeling.</sub>

![Tenant administration page](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/tenant-administration-20260326.png)

<sub>Administrative tenant-management table used for verification, licensing, and quota updates.</sub>

## Audit Logs

Audit Logs provide a searchable activity trail across user and tenant actions.

> **Audit data shown**
>
> The audit log list typically shows a timestamp, actor, tenant, and event description for each recorded entry.

The audit-log page supports:

- export
- filtering
- pagination
- desktop and mobile layouts

![Audit log page](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/audit-logs-20260326.png)

<sub>Audit log workspace with filters and export actions.</sub>

---

← [Profile, Tenant, and Alert Workflows](Profile-Tenant-and-Alert-Workflows) · [Orion Core](Orion-Core) · [System Administration](System-Administration) →
