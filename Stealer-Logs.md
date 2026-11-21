← [Indexed Investigation Modules](Indexed-Investigation-Modules) · [Orion Core](Orion-Core) · [Live Lookup and Scan Modules](Live-Lookup-and-Scan-Modules) →

Stealer Logs is a dedicated credential and IOC investigation workflow for infostealer-derived data.

## Search Modes

The stealer-log search bar supports two operating modes:

- `Basic`
- `Advanced`

## Basic Mode

Basic mode lets users search by a selected tag. Available tags include:

- `All`
- `Domain`
- `Email`
- `Credit Card`
- `IP`

Validation is applied to tag-specific inputs where needed.

## Advanced Filter Builder

Advanced mode exposes a row-based query builder that supports:

- `WHERE`
- `AND`
- `OR`

Each row combines:

- an operator
- a data tag
- a value

This is the preferred mode for precise hunting across large stealer datasets.

## Result Metrics

The Stealer Logs results page surfaces quick metrics such as:

- search elapsed time
- total results
- asset count
- aggregated count

## Supporting Actions

The toolbar can include:

- password scheme view
- domain or subdomain helper
- result download

The password-scheme helper is useful when you want to inspect likely password formats or schema patterns. The domain helper provides a fast pivot into related host or subdomain exploration without leaving the stealer-log workflow.

## Result Review

The results area is designed for:

- large record volumes
- structured credential review
- pagination
- ranked result handling

> **Common use case**
>
> Use Stealer Logs when you already have a domain, email, or IP and need to confirm whether it appears in infostealer-derived material.

![Credential and stealer-log results](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/stealer-logs-results-20260326.png)

<sub>Structured result review for credential-focused investigations.</sub>

## Dismissing Results

Stealer-log and credential results can be dismissed so they stop appearing in future investigations. Dismissal is tenant-wide: once a result is dismissed, every user in that tenant stops seeing it, not just the person who dismissed it. A dismissed result can be restored again from the same control.

A `Hide dismissed` toggle controls whether dismissed rows are hidden from the current view or shown with a dismissed marker, so reviewers can still audit what was dismissed when needed.

Dismissing and restoring results requires the `Dismiss Result` user permission. Users without that permission can review results but cannot dismiss or restore them, and the dismiss control is not available to them. The permission is granted per user in tenant user management (see [Tenant Users](User-and-Tenant-Administration#tenant-users)); tenant administrators can dismiss across the tenant.

---

← [Indexed Investigation Modules](Indexed-Investigation-Modules) · [Orion Core](Orion-Core) · [Live Lookup and Scan Modules](Live-Lookup-and-Scan-Modules) →
