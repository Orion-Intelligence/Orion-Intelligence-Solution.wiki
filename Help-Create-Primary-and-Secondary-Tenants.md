← [Tenant Administration](Help-Tenant-Administration) · [Help Manual](Help-Manual) · [Backup, Restore, and Tenant Exports](Help-Backup-Restore-and-Tenant-Exports) →

## Quick answer

Register a top-level tenant through the root domain, then have an administrator enable **Primary Tenant** in **Tenants** and assign its quotas. Register a secondary through that primary's signup page, then have the primary maintainer verify it and allocate its licenses and user quota.

**Search terms:** primary tenant, secondary tenant, sub-tenant, parent tenant, tenant signup, tenant quota, reserved users, account temporarily disabled.

## Checks

- Use the primary's URL for secondary signup; root-domain signup creates a standalone tenant.
- **Add User** creates an account, not a tenant.
- The primary's user pool counts its own non-maintainer users plus the quotas reserved for its children. Each child also has its own user limit.
- No signup link can mean the primary's tenant quota is full.
- **Account temporarily disabled** directs affected users to their network administrator. The responsible operator must check the tenant's parent, status, verification, and quota warnings.
- Disabling primary status disables its children; deleting the primary deletes its children as well.

See [Primary Tenants and Sub-Tenants](User-and-Tenant-Administration#primary-tenants-and-sub-tenants) for the complete setup and quota example.

---

← [Tenant Administration](Help-Tenant-Administration) · [Help Manual](Help-Manual) · [Backup, Restore, and Tenant Exports](Help-Backup-Restore-and-Tenant-Exports) →
