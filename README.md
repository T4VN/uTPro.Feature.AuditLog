# uTPro Audit Log Viewer for Umbraco

**Documentation:** <https://docs.utpro.dev/uTPro.Feature.AuditLog/>

> **The missing audit log & content log viewer for the Umbraco backoffice.** Browse, search, filter, sort, and export every login, save, publish, move, and delete in your Umbraco site — straight from the Settings section, with no SQL queries. Supports **Umbraco 17 and 18**.

[![NuGet](https://img.shields.io/nuget/v/uTPro.Feature.AuditLog.svg)](https://www.nuget.org/packages/uTPro.Feature.AuditLog)
[![NuGet Downloads](https://img.shields.io/nuget/dt/uTPro.Feature.AuditLog.svg)](https://www.nuget.org/packages/uTPro.Feature.AuditLog)
[![Umbraco Marketplace](https://img.shields.io/badge/Umbraco-Marketplace-blue)](https://marketplace.umbraco.com/package/utpro.feature.auditlog)
[![Umbraco 17 | 18](https://img.shields.io/badge/Umbraco-17%20%7C%2018-3544B1)](https://umbraco.com)
[![License: Free (proprietary)](https://img.shields.io/badge/License-Free%20(proprietary)-green.svg)](LICENSE.txt)

<img src="https://raw.githubusercontent.com/T4VN/uTPro.Feature.AuditLog/refs/heads/main/Image/Screenshots-v3.0.0/Screenshot-Timeline.png" alt="Umbraco audit log viewer - Timeline of audit and content log activity in the backoffice" width="100%" />

---

## Contents

- [Overview](#overview)
- [Key features](#key-features)
- [Where to find it](#where-to-find-it)
- [The three views](#the-three-views)
- [Screenshots](#screenshots)
- [Installation](#installation)
- [Compatibility](#compatibility)
- [How it works](#how-it-works)
- [Security & privacy](#security--privacy)
- [FAQ](#faq)
- [Changelog](#changelog)
- [Keywords](#keywords)
- [License](#license)

---

## Overview

Umbraco records every backoffice action — user logins, content saves, publishes, moves, deletes, and user/security events — in the `umbracoLog` and `umbracoAudit` database tables. But the backoffice has **no built-in screen** to read them, so answering questions like *"who unpublished this page?"*, *"when did this user last log in?"*, or *"what changed last week?"* usually means writing raw SQL.

**uTPro Audit Log Viewer** adds that missing screen to Umbraco. It turns your audit and content log data into a fast, searchable, filterable, and exportable view inside **Settings → Advanced** — ideal for **debugging, content auditing, user activity tracking, security review, and compliance reporting**.

This is a lightweight, **read‑only** package: it creates no new database tables and never modifies your data.

## Key features

- 🧭 **Three views** — a unified **Timeline** (audit + content logs merged chronologically), a **Content Logs** view (`umbracoLog`), and an **Audit Trail** view (`umbracoAudit`).
- 🔎 **Full‑text search** across details, user, IP address, event type, comment, and node ID.
- 🎚️ **Rich filtering** — by performing user, affected user, event type / log header, and date range.
- ⚡ **Quick date ranges** — *This month* (default), *Last 30 days*, *Last 7 days*, *Today*, or *Custom*.
- ↕️ **Sortable columns** — click any header to sort ascending/descending (server‑side, fast on large tables).
- 🔗 **Quick edit links** - jump from a Document, Media, Dictionary, Document Type, Media Type, Member Type, Data Type, Template, or Member log entry straight to its editor in the backoffice.
- 🕐 **Local / UTC time toggle** — switch the whole table between your local timezone (shown as e.g. `GMT+7`) and UTC.
- 📄 **Server‑side pagination** with jump‑to‑page.
- ⬇️ **Export to CSV** — download the current, filtered result set (up to 50,000 rows).
- 🔖 **Shareable & bookmarkable filters** — the active filter, sort, and page are saved in the URL, so you can refresh, bookmark, or share a link and land on the exact same view.
- 🔒 **Secure by default** — access is restricted to backoffice **administrators** (requires both the Settings‑section permission and membership of the built‑in Administrators group).
- 🗄️ **Works on SQL Server, SQLite and PostgreSQL.**

## Where to find it

After installing, open:

> **Settings → Advanced → Audit Log Viewer** (in the left sidebar, just below the built‑in *Log Viewer*).

Only backoffice **administrators** can open and use it — a non‑admin user with Settings‑section access will receive a *Forbidden* response.

## The three views

| View | What it shows | Source table |
|------|---------------|--------------|
| **Timeline** | Audit and content log entries merged and sorted by time — the full activity flow in one list | `umbracoAudit` + `umbracoLog` |
| **Content Logs** | Content & media actions (Save, Publish, Move, Delete…) with user, node, and entity type | `umbracoLog` |
| **Audit Trail** | User & security events (sign‑in, password reset, profile changes…) with performing user, affected user, and IP | `umbracoAudit` |

## Screenshots

| Timeline | Content Logs | Audit Trail |
|---|---|---|
| ![Umbraco audit log timeline](https://raw.githubusercontent.com/T4VN/uTPro.Feature.AuditLog/refs/heads/main/Image/Screenshots-v3.0.0/Screenshot-Timeline.png) | ![Umbraco content log viewer](https://raw.githubusercontent.com/T4VN/uTPro.Feature.AuditLog/refs/heads/main/Image/Screenshots-v3.0.0/Screenshot-ContentLogs.png) | ![Umbraco audit trail](https://raw.githubusercontent.com/T4VN/uTPro.Feature.AuditLog/refs/heads/main/Image/Screenshots-v3.0.0/Screenshot-AuditTrail.png) |

| Filtering | UTC / Local time | Export CSV |
|---|---|---|
| ![Filter audit log](https://raw.githubusercontent.com/T4VN/uTPro.Feature.AuditLog/refs/heads/main/Image/Screenshots/Screenshot-4.png) | ![UTC time toggle](https://raw.githubusercontent.com/T4VN/uTPro.Feature.AuditLog/refs/heads/main/Image/Screenshots/Screenshot-5.png) | ![Export audit log to CSV](https://raw.githubusercontent.com/T4VN/uTPro.Feature.AuditLog/refs/heads/main/Image/Screenshots/Screenshot-6-exportCSV.png) |

**Dictionary quick link** — dictionary item log entries show the dictionary key and link straight to the item's editor (Translation section) instead of a bare node id.

<img src="https://raw.githubusercontent.com/T4VN/uTPro.Feature.AuditLog/refs/heads/main/Image/Screenshots-v3.0.0/Screenshot-LinkItemDictionary.png" alt="Umbraco audit log - dictionary item entry linking directly to its editor" width="100%" />

## Installation

Install from NuGet:

```bash
dotnet add package uTPro.Feature.AuditLog
```

Then run your site. The package registers itself automatically and the **Audit Log Viewer** item appears under *Settings → Advanced*. **No configuration required.**

## Compatibility

| Umbraco | .NET | Package version line | Database |
|---------|------|----------------------|----------|
| 17.x | 10.0 | `17.*` | SQL Server · SQLite · PostgreSQL |
| 18.x | 10.0 | `18.*` | SQL Server · SQLite · PostgreSQL |

The package ships **one version line per Umbraco major**: install `17.*` on Umbraco 17 and `18.*` on Umbraco 18. Each line's `Umbraco.Cms.Api.Management` dependency is boxed to a single major (`[17.0.0, 18.0.0)` / `[18.0.0, 19.0.0)`), so installing on an Umbraco 17 site never pulls your project up to Umbraco 18. NuGet picks the highest version line compatible with your Umbraco automatically.

> **PostgreSQL note:** All queries quote their table/column identifiers through Umbraco's `SqlSyntax` provider, so they run correctly against a case‑sensitive PostgreSQL database — for example when using the community [`Our.Umbraco.PostgreSql`](https://github.com/idseefeld/PostgreSqlForUmbraco) provider. No provider‑specific configuration is required.

## How it works

uTPro Audit Log Viewer is a self‑contained Razor Class Library:

- A **Management API controller** (`/umbraco/management/api/v1/utpro/audit-log/…`) reads the data, guarded by the Settings‑section policy AND an administrators‑group check (admin‑only).
- A **scoped service** queries `umbracoAudit` and `umbracoLog` using Umbraco's scope provider with parameterized SQL, joining `umbracoUser` and `umbracoNode` for friendly names. All identifiers are quoted through Umbraco's `SqlSyntax` provider, so the same code runs on SQL Server, SQLite and PostgreSQL, and it auto‑detects the provider for correct timeline date handling.
- A **Lit‑based backoffice extension** registers a Settings menu item plus three workspace‑view tabs, a shared workspace context, and a workspace footer (Export + time toggle).

## Security & privacy

- All endpoints require access to the **Settings** section AND **Administrator** membership, so only administrators can read audit data.
- **CSV export neutralizes spreadsheet formula injection** — cells beginning with `=`, `+`, `-`, `@`, tab, or carriage return are prefixed with a single quote — and the search term escapes SQL `LIKE` wildcards.
- The package is **read‑only** apart from generating the CSV file you choose to download. It does not add tables, columns, or migrations and does not change existing data.

## FAQ

**Does it modify or delete any data?**
No. It only reads from `umbracoAudit` and `umbracoLog`; the only output is the CSV you download.

**Who can see the audit data?**
Only backoffice **administrators** (users in the Administrators group with Settings‑section access).

**Why are some users shown as `SYSTEM` or `UNKNOWN`?**
Those entries were written by Umbraco itself (background tasks) or by an account that no longer resolves — they are shown exactly as recorded.

**Can I export more than 50,000 rows?**
The export is capped at 50,000 rows per file to stay responsive. Narrow the result with filters and export in batches.

**Does it work with SQL Server, SQLite and PostgreSQL?**
Yes — all three are supported, including correct chronological ordering on the Timeline. For PostgreSQL, use it together with a PostgreSQL provider such as [`Our.Umbraco.PostgreSql`](https://github.com/idseefeld/PostgreSqlForUmbraco).

## Changelog

### 17.5.3 / 18.5.3
- Updated package icon (v2 Vietnam S-map design), fixed Umbraco Marketplace metadata, and synced backoffice package manifest version.

### 17.5.2 / 18.5.2
- Package title cleanup - the NuGet package title no longer carries the "for Umbraco N" suffix, so the marketplace listing shows the plain product name. No functional, API, UI, or database changes.

### 17.5.1 / 18.5.1
- **Version lines per Umbraco major** (`17.x` for Umbraco 17, `18.x` for Umbraco 18). Each line's `Umbraco.Cms.Api.Management` dependency is boxed to a single major (`[17.0.0, 18.0.0)` and `[18.0.0, 19.0.0)` respectively) to prevent cross-major drift.
- Umbraco 16 (the old `net9.0` target) is no longer supported.
- Packaging/compatibility change only - no functional, API, UI, or database changes.

### 4.1.2
- **Expanded quick edit links.** Links now resolve from the node's real Umbraco object type (`umbracoNode.nodeObjectType`) instead of the often-empty `umbracoLog.entityType`, so Document and Media entries link reliably even when the log row carries no entity type.
- Added quick edit links for **Document Types**, **Media Types**, **Member Types**, **Data Types**, **Templates**, and **Members** in the **Timeline** and **Content Logs** views, each opening its corresponding backoffice editor.
- Read-only; no database schema or breaking API changes.

### 4.1.0 (security hardening)
- **Access tightened to administrators only** (previously any user with Settings‑section access). The controller now additionally requires membership of the built‑in Administrators group, because audit logs expose every user's activity, emails, and IP addresses.
- **CSV formula‑injection neutralization** on all three exports — cells beginning with `=`, `+`, `-`, `@`, tab, or carriage return are prefixed with a single quote.
- **SQL `LIKE` wildcard escaping** on the search term.
- Internal refactor of the query service into partial files. **No UI or database changes.**

### 4.0.4 & 4.0.5
- Internal refactor — the monolithic `AuditLogModels.cs` was split into one‑type‑per‑file DTOs and view models, with small service‑interface tidy‑ups. No functional, API, UI, or database changes versus 4.0.3.

### 4.0.3
- **Dictionary quick links.** Dictionary item log entries now resolve to the dictionary key and link straight to the item's editor in the backoffice (Translation section), instead of showing only the numeric node id. Applies to the **Timeline** and **Content Logs** views.

### 4.0.2
- Maintenance release — clean rebuild from a wiped output to guarantee the shipped assembly is current (packaging now goes through a deterministic clean‑pack step). No source, API, UI, or database changes versus 4.0.1.

### 4.0.1
- Republish of the PostgreSQL‑compatibility release under a new version number (the 4.0.0 artifact on the feed/cache predated the identifier‑quoting fix). Contents are identical to 4.0.0 below.

### 4.0.0
- **PostgreSQL support.** All queries now quote their table and column identifiers through Umbraco's `SqlSyntax` provider (`GetQuotedTableName` / `GetQuotedColumnName`), so they run correctly against a case‑sensitive PostgreSQL database — for example with the community [`Our.Umbraco.PostgreSql`](https://github.com/idseefeld/PostgreSqlForUmbraco) provider — in addition to SQL Server and SQLite.
- Removed hard‑coded SQL Server square‑bracket identifiers (`[Text]`, `[User]`) that PostgreSQL does not understand.
- Fixed a column‑casing issue (`umbracoLog.Datestamp`) that only worked by chance on case‑insensitive engines.
- No UI, feature, or database‑schema changes — this is purely a database‑compatibility release.

### 3.0.0
- Support for Umbraco 16, 17 and 18 (multi‑target `net9.0` / `net10.0`).
- Moved to a Settings menu item with three workspace tabs (Timeline, Content Logs, Audit Trail).
- Added sortable columns, quick edit links to Document/Media, quick date ranges with *This month* default, GMT/UTC toggle in the workspace footer, jump‑to‑page, and shareable/bookmarkable URL filters.

## Keywords

Umbraco audit log, Umbraco audit log viewer, Umbraco content log, Umbraco log viewer, Umbraco audit trail, `umbracoLog`, `umbracoAudit`, backoffice user activity tracking, content change history, security logging, compliance & GDPR reporting, export audit log to CSV, Umbraco 17 / 18 package, Umbraco developer tools.

## Author

**T4VN** — [GitHub](https://github.com/T4VN) · [t4vn.com](https://t4vn.com)

## License

Free to use — including in commercial projects — under a proprietary [End User License Agreement](LICENSE.txt).

The package is distributed as a compiled NuGet package. You may install and use it on unlimited sites, but the source is not published, and modifying, reverse engineering, or redistributing the package is not permitted. See the [LICENSE.txt](LICENSE.txt) for full terms.
