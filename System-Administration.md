← [User and Tenant Administration](User-and-Tenant-Administration) · [Orion Core](Orion-Core) · [Detailed UI Coverage Appendix](Detailed-UI-Coverage-Appendix) →

## System Settings

System Settings is the primary platform-level configuration page.

It includes two main groups:

- asset and branding configuration
- application and service configuration

### Asset Management

Administrators can manage brand and UI images such as:

- primary logo
- wide light logo
- wide dark logo
- authentication dashboard icon

On a tenant subdomain the same page manages that tenant's own assets, so a maintainer uses it to white-label its tenant. See `Dedicated Tenant Subdomains and White-Labeling` under [Tenant Administration](User-and-Tenant-Administration#tenant-administration) for the editing rules, size limits, and inheritance behavior.

### Configuration

Editable platform settings can include:

- application name
- language
- onion address
- AI endpoint visibility
- admin panel visibility
- documentation, pricing, data-source, and adversary public URL settings
- account email and SMTP settings for platform mail delivery
- version and platform metadata
- logo and authentication dashboard image URLs

### Alert Webhook Integrations

Administrators configure platform OAuth credentials for alert webhook integrations from System Settings. System Settings stores the Slack and Jira app credentials and redirect URI notes only; tenants connect their own webhook destinations from Tenant Settings.

### Backup

The Backup card controls whether Orion Intelligence creates backups on its own schedule.

When Scheduled Backup is enabled, the platform creates a backup automatically every 3 days. The toggle saves immediately; there is no separate save action for it.

Only the **2 most recent system backups** are retained. After a new backup completes successfully, older backups beyond that limit are removed. Scheduled and manually created backups share this limit, so scheduled backups can eventually displace older manual recovery points. Download any recovery point you need to keep before it leaves the retained set.

![System Slack alert integration configuration](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/alert-integrations-system-slack-config-20260326.png)

<sub>System alert webhook integration settings for configuring Slack OAuth credentials.</sub>

![Administrative and system settings workspace](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/system-settings-20260326.png)

<sub>Administrative settings and platform-management view.</sub>

### Tenant Onion Addresses

Orion can publish a tenant on the Tor network under its own onion (`.onion`) address. Users with Tor Browser can then reach the tenant's login page and workspace without going through the tenant's normal web domain.

#### Who Can Assign an Onion Address

| User | Where the button appears | Tenant affected |
| --- | --- | --- |
| Administrator of the root (default) tenant | `System Settings > Platform Settings > Configuration` | Root tenant |
| Maintainer of a primary tenant | `System Settings > Branding > Tenant identity` | That primary tenant |

The `Assign Tor address` button is hidden for everyone else, including maintainers of sub-tenants and of tenants that are not primary. The account must also be active.

#### Assign or Replace the Address

1. Open `Profile > System Settings`.
2. Open the tab that contains `Onion Address` (see the table above).
3. Select `Assign Tor address` next to the `Onion Address` field.
4. Wait while the icon spins. On success Orion shows `Tor address assigned` and fills the field with the new `http://<address>.onion` URL.

The address takes effect as soon as it is assigned. You do not need to select `Save changes` to activate it.

Selecting `Assign Tor address` again creates a brand-new address and retires the old one. The previous `.onion` URL stops working, so share the new URL with your users.

> **Replacing an address breaks old links**
>
> Each assignment generates a new random onion address. Bookmarks and shared links that use the previous address stop working.

#### How the Address Is Used

- The tenant's onion URL is shown to its users as `Onion Link` in the sidebar, below `Help & Support`.
- Requests that arrive on the onion address open the owning tenant, with that tenant's branding and login page. Users still sign in to their own tenant only.
- Sub-tenants of a primary tenant do not need their own address. Each sub-tenant is automatically reachable at `http://<sub-tenant-slug>.<primary-onion-address>.onion`, and that URL is shown as its `Onion Link`.
- An assigned address takes priority over any value typed into `Onion Address`. A typed value is used only when no address has been assigned. Typed values must be a 56-character v3 onion address, otherwise saving shows `Invalid onion address`.
- Tenants with no assigned or typed address inherit the root tenant's saved onion value, shown as the placeholder `Inherit from root tenant`.

Orion keeps the onion service's private key encrypted with the tenant's key. Every 60 seconds the platform checks Tor and republishes any assigned address that is missing, for example after the Tor service restarts. It also removes addresses that no longer belong to any tenant. A newly assigned address can take a few minutes to become reachable across the Tor network.

#### Status and Errors

| Message | Meaning | What to do |
| --- | --- | --- |
| `Tor address assigned` | The address was created and saved | Share the new `Onion Link` with users |
| `Tor service is unavailable` | Orion could not reach or authenticate to the Tor service | Ask the platform operator to check the Tor service, then try again |
| `Only the root admin or a primary tenant maintainer can assign an onion address` | Your account is not allowed to assign an address for this tenant | Ask the root administrator or the primary tenant's maintainer |
| `Tenant not found` | Your tenant could not be resolved | Contact the platform administrator |
| `Unable to assign a Tor address` | Another, unexpected error occurred | Try again; if it continues, contact the platform administrator |

## Backup and Restore

Open **Backup & Restore** from the profile/administration area (`/dashboard/profile/backup-restore`). The available controls depend on your role and tenant. Administrators manage system backups; eligible tenant maintainers download, restore, or import their permitted tenant data.

### How Backups Work

Orion creates a **system backup**, then stores tenant-specific portions inside it. These portions make it possible to recover an organization without restoring the whole platform. A tenant export is extracted from a stored backup: downloading or exporting does **not** create a fresh snapshot.

| Operation | What it produces or changes |
| --- | --- |
| Instant Backup | An administrator creates a new system recovery point. |
| Scheduled Backup | The platform creates a system recovery point automatically on the configured three-day loop when enabled. |
| Download on an administrator's backup list | Downloads the selected whole-system backup for administrative recovery. |
| Download on a maintainer's backup list | Downloads that tenant's portion of the selected recovery point. A primary portion includes its backed-up sub-tenants. |
| Export on a tenant row | Downloads the latest available backup portion containing that tenant. |
| Restore | Replaces the selected system or tenant scope with an existing stored recovery point. |
| Import | Restores an authorized tenant export ZIP uploaded from your computer. |

The system backup contains MongoDB data, ArangoDB graph data, Elasticsearch data, application logs, resource files, session resources, and tenant recovery portions. It is an application backup, not a complete operating-system image. Infrastructure snapshots, deployment configuration, and server encryption-key recovery need to be managed separately by the platform operator.

A tenant portion contains its tenant-owned database records, users and related records, tenant-scoped search data where supported, and associated files. It does not give a maintainer the platform's shared search corpus or unrelated tenants' data. A primary portion contains the sub-tenant portions present at the time of that backup.

The list identifies each backup by name, creation date, and type: **auto** or **instant**. The current retention limit is **2 system backups total**, shared by both types. A new successful backup removes older entries beyond that limit.

### Who Can Use Which Backup

| Caller | Available scope |
| --- | --- |
| Standalone tenant maintainer | Download, restore, and import its own tenant. |
| Primary tenant maintainer | Its own tenant and associated sub-tenants; restoring its primary backup includes the sub-tenants stored in that backup. |
| Secondary / sub-tenant maintainer | No independent backup controls; request recovery or export through the primary maintainer. |
| Platform/root administrator | System backup management and authorized tenant recovery. Tenant export/import of a secondary is performed through its primary bundle. |

Tenant maintainers do not have **Instant Backup**, system-backup deletion, or the schedule toggle. They use recovery points created by administrators or the schedule. A tenant created after the most recent backup will not appear in that recovery point; ask the administrator for a new backup before trying to export it.

### Create a System Backup

1. Sign in as an authorized administrator and open **Backup & Restore**.
2. Select **Instant Backup** and review the confirmation. When two backups already exist, the confirmation explains that the oldest will be removed after a new successful backup.
3. Confirm and watch the progress percentage and current stage.
4. Wait for the completion message and refreshed list, then check the creation date.
5. Download the new backup if you need a retained copy outside the server's two-backup rotation.

To enable recurring backups, open **System Settings > Backup** and turn on **Scheduled Backup**. The toggle saves immediately. The background loop checks the setting and runs at three-day intervals; enabling the toggle is not a substitute for **Instant Backup** when you need a current recovery point now.

Only one backup, restore, or import job can run at a time. If a job is already running, wait for its final status before submitting another operation. A started upload or a progress bar is not confirmation that a recoverable backup or restore has completed.

### Export a Tenant

1. Open **Tenants** and select **Export** on a tenant you are allowed to manage. A standalone maintainer can use **Download** on its own Backup & Restore list instead.
2. Review the recovery date in the export confirmation. The tenant-row export uses the latest stored backup containing the tenant, and warns when it is more than 24 hours old.
3. Confirm and save the ZIP. Keep its original filename to retain the timestamp used by import confirmations.
4. Extract a copy locally and open **index.html** to review the contents summary. Keep the original ZIP intact for a future import.

**The backup date is the recovery point.** For example, a backup taken on Monday and exported on Thursday still restores Monday's data. Changes made after Monday are not included. Ask an administrator for an Instant Backup first if those later changes must be preserved.

### Read the Export's index.html Statistics

A tenant export ZIP contains a folder with these files:

```text
tenant-export/
  index.html   — readable statistics and recovery-point summary
  tenant.enc   — encrypted tenant data used by Import
```

The outer folder name varies with the backup and tenant. Open `index.html` in a browser after extraction; it is a static summary that does not need a running Orion server or decrypt the payload.

The summary shows:

- **Backup**: the source backup's name.
- **Backup taken**: the time of the stored recovery point.
- **Exported**: when this download was prepared.
- **Tenants**: how many tenant portions are included.
- A section for each tenant, identified by slug or ID; child tenants carry a **secondary** badge.
- Per-tenant **Users**, **Documents**, **Search documents**, and **Files** totals.
- Database collection and search-index tables with their document counts.

These are backup statistics, not live counts or a browser for individual users, passwords, messages, or records. The **Users** total describes stored accounts, not remaining license/quota capacity. The encrypted `tenant.enc` contains the actual restore data. Editing the HTML summary does not edit or restore that data.

Tenant imports accept the encrypted export produced by a compatible Orion server. Modified payloads and older plain-data ZIPs are rejected. An export from another installation requires compatible server encryption-key configuration; coordinate migration with the platform administrator rather than assuming any Orion installation can import it. The administrator's whole-system ZIP is a different format and is not accepted by the tenant **Import** action.

### Read the System Backup's Statistics

An administrator's whole-system download also includes **index.html**, but uses the broader backup overview rather than the two-file tenant-export layout. Extract the ZIP and open the top-level report locally to review its embedded backup summary.

- **Overview** summarizes saved items, information types, categories, organizations, and listed files.
- **Account details**, **Connections**, and **Findings** summarize the MongoDB, ArangoDB, and Elasticsearch portions respectively.
- **Organizations** shows each included tenant's saved items, people, files, and findings; selecting an organization opens its category summary.
- Use **Search this view** to filter the current table and **Hide empty** to hide categories with no saved items.
- **Files** lists files represented by the report. Counts come from the backup summary, not a fresh live-system query.

The local report can show embedded statistics without reading neighboring data files. Record-level browsing requires the report's data-file loading mode and access to the accompanying files; do not publish an administrative backup folder just to enable browsing. The tenant export's **index.html** remains a static statistics-only report with its actual data in **tenant.enc**.

### Restore From a Stored Backup

1. Open the correct Backup & Restore scope: your organization for tenant recovery, or the administrator view for a whole-system restore.
2. Review the selected backup's creation date and scope before choosing **Restore**.
3. Read the confirmation carefully. A restore replaces current in-scope data; later changes may be lost. It is not an append or merge operation.
4. Confirm and follow the job's progress until it reports success or failure.
5. Reopen the affected organization and check its users, records, and files after completion.

A tenant restore temporarily places the affected tenant and included sub-tenants in maintenance while data is replaced. Unrelated tenants remain available. A whole-system restore places the site in maintenance.

For an existing tenant, current administrator-controlled tenant settings such as licenses, quotas, status, and parent relationships are retained rather than blindly reverting to older exported values. Records now owned by another tenant, or conflicting with its records, are left out; the completion message reports skipped records when applicable. Ask the administrator to inspect the job logs if that message appears.

### Import an Exported Tenant ZIP

1. Open **Backup & Restore** as an authorized maintainer or administrator and choose **Import**.
2. Select the original tenant export ZIP, not `index.html`, `tenant.enc` by itself, or a whole-system backup.
3. Review the confirmation's recovery date and affected scope. If the file was renamed and its date cannot be determined, inspect `index.html` before proceeding.
4. Confirm the replacement. A primary export can restore the primary and its included sub-tenants together.
5. Wait for upload, validation, and the restore job to finish, then verify the result in the application.

The server checks ownership before replacement and verifies the tenant relationships in included child portions. A file belonging to an unrelated tenant is not an alternative way to access or overwrite it.

### Failure and Recovery Messages

The tenant restore process first creates a rollback snapshot. If replacement or validation fails, it attempts to restore the previous state and reports that the operation was rolled back. An interrupted tenant restore is also checked for recovery when the service starts. If automatic rollback fails, the job reports that operator intervention is required; contact the platform administrator instead of repeatedly importing the same archive.

| Message or situation | Next step |
| --- | --- |
| No backups available / no backup contains this tenant | Ask an administrator to complete a system backup after the tenant was created. |
| Another backup or restore is running | Wait for the active job's final status. |
| Export belongs to another tenant | Use the correct tenant account or ask the owning primary/root administrator. |
| Sub-tenant backup is part of the primary backup | Ask the primary maintainer to export or restore the permitted scope. |
| File is not a tenant export / rejected payload | Use the original supported export ZIP and confirm server compatibility. |
| Archive too large / insufficient space | Ask the platform operator to check upload limits and available recovery storage. |
| Restore rolled back or requires manual intervention | Read the final job message and contact the administrator if access or recovery remains blocked. |

For signup and quota setup, see [Primary Tenants and Sub-Tenants](User-and-Tenant-Administration#primary-tenants-and-sub-tenants).

---

← [User and Tenant Administration](User-and-Tenant-Administration) · [Orion Core](Orion-Core) · [Detailed UI Coverage Appendix](Detailed-UI-Coverage-Appendix) →
