← [Create Primary and Secondary Tenants](Help-Create-Primary-and-Secondary-Tenants) · [Help Manual](Help-Manual) · [Audit Logs](Help-Audit-Logs) →

## Navigation

Profile/administration > **Backup & Restore** (`/dashboard/profile/backup-restore`). Tenant-row exports are under **Tenants**; administrators configure **Scheduled Backup** under **System Settings**.

**Search terms:** create backup, instant backup, scheduled backup, retention, tenant export, import ZIP, index.html, tenant.enc, recovery date, backup statistics, secondary backup.

## Quick answer

Administrators create system backups. Standalone maintainers recover their own organization, primary maintainers recover their permitted tenant family, and secondary maintainers request recovery through their primary. Tenant exports use an existing backup and do not capture new changes.

## Steps

1. For a current recovery point, ask an administrator to run **Instant Backup** and wait for completion. Scheduled backups use a three-day loop when enabled; only two system backups are retained.
2. Use **Download** for a listed backup, or **Export** on an authorized tenant row for its latest available recovery point.
3. Check the **backup taken** date, not just the date you downloaded the file. Export confirmation warns about older data.
4. Extract a copy of a tenant ZIP and open **index.html** for general statistics: backup/export dates, included tenants, users, documents, search documents, files, and counts by collection/index. A **secondary** badge identifies a child tenant.
5. To recover, choose **Restore** on a stored backup or **Import** the original tenant export ZIP. Review the date and affected tenants, confirm, and wait for the final result.

An administrator's full-system **index.html** has Overview, Account details, Connections, Findings, Organizations, and Files views, with search and empty-category filtering. It is different from the static tenant-export summary.

## Troubleshooting

- No backup contains the tenant: a system backup must complete after that tenant was created.
- A secondary cannot manage backups directly: contact its primary maintainer.
- The tenant ZIP contains **index.html** and **tenant.enc**. The HTML is a statistics summary, not the restore payload; upload the intact ZIP.
- An administrator's whole-system download is not a tenant import ZIP.
- Modified, unsupported, or incompatible encrypted payloads are rejected. Cross-installation import needs compatible encryption-key configuration managed by the operator.
- A busy job, missing disk space, or a recovery requiring manual intervention needs resolution before another attempt.

A tenant restore affects its recovery scope; a system restore places the whole site in maintenance. A restore replaces current data rather than merging later changes. See [Backup and Restore](System-Administration#backup-and-restore) for permissions, statistics, rollback, and recovery instructions.

---

← [Create Primary and Secondary Tenants](Help-Create-Primary-and-Secondary-Tenants) · [Help Manual](Help-Manual) · [Audit Logs](Help-Audit-Logs) →
