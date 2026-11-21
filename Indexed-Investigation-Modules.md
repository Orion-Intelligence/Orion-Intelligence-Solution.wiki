← [Navigation Reference](Navigation-Reference) · [Orion Core](Orion-Core) · [Stealer Logs](Stealer-Logs) →

## Consolidated

The consolidated view is Orion's combined investigation workspace. It is designed for users who want one query to drive multiple result channels instead of searching each module separately.

The consolidated workspace can expose three major tabs:

- `IOCs`
- `Deep Search`
- `Network Intel`

Depending on the query and license state, this view can combine:

- grouped indexed results
- stealer-log matches for qualifying queries such as emails or URLs
- embedded network or scan-style pivots

Use consolidated search for first-pass triage when you want breadth before moving into a dedicated module.

![Consolidated investigation results](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/consolidated-results-20260326.png)

<sub>Combined result workflow used for broad first-pass triage.</sub>

## General Intelligence

General Intelligence is the primary broad-spectrum indexed search area. Use it when you want to search topics, entities, or keywords across multiple kinds of sources.

Subcategories:

- `All`
- `General`
- `Forums`
- `News`
- `Stolen`
- `Drugs`
- `Hacking`
- `Marketplaces`
- `Cryptocurrency`
- `Leaks`

![General intelligence results](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/general-intelligence-results-20260326.png)

<sub>General Intelligence result workflow.</sub>

Typical use cases:

- surveying discussions around a topic
- reviewing leak mentions
- exploring dark-web marketplace activity
- scanning mixed-source intelligence for a keyword

## Data Breach

The Data Breach module is used for known breach data, identity exposure checks, leak references, and breach-related listings gathered from monitored sources.

Subcategories:

- `All`
- `Databases`
- `Tracking`

Use `Databases` when you want structured breach records. Use `Tracking` when checking whether a specific email or identity appears in known breach data. Use breach report fields and URL/link pivots when the key artifact is a leak URL, dump reference, or channel-style source mention.

![Email breach tracking](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/data-breach-tracking-20260326.png)

<sub>Example of a breach tracking workflow.</sub>

## Marketplace

The Marketplace module lists individual product and service listings collected from underground marketplaces, most of them on the onion network. Each record is one listing rather than one web page, so it can carry listing details such as the market name, vendor, listing category, price, currency, and availability status.

The sidebar entry is `Marketplace` and appears directly below `Data Breach`. Opening it loads `/dashboard/marketplace/all`. The module has no subcategories, so `All` is the only view.

### What a Listing Contains

Marketplace records are stored in their own index and can include the following fields:

| Field | Meaning |
| --- | --- |
| Title | Listing title as published on the market |
| URL and base URL | Listing page and the market site it belongs to |
| Content and important content | Listing description and the key extracted text |
| Network | Network layer of the market, normally `onion` |
| Market name | Name of the marketplace |
| Vendor | Seller account that published the listing |
| Category | Listing category assigned by the market |
| Price and currency | Advertised price and the currency it is quoted in |
| Status | Listing state reported by the market |
| First seen and last seen | When the collector first and last observed the listing |
| Date | Listing or publication date |
| Tags and team | Labels and group attribution, when available |
| Screenshot, images, web links, and dump links | Supporting evidence captured with the listing |

Which fields are populated depends on what the source market exposes. A listing is identified by its market site and title, so a relisted item with the same title on the same market updates the existing record instead of creating a new one.

### Search and Filters

1. Open `Marketplace` from the sidebar.
2. Enter a keyword, product, brand, or entity in the global search box.
3. Narrow the results with the filters, then review the result cards.

The module uses the same filter set as Data Breach:

- `Network Type`: `All`, `Onion`, `I2P`, or `Clearnet`
- `Creation Date Range`: limits results by listing date, update date, or creation date
- `Content Type`: the shared threat content filter

Results are sorted by date. When no date range is set, Orion searches roughly the last 150 days.

Each result card shows the listing title, URL, description, network, published date, and freshness status, with `Open Report` and `Open CTI Graph` actions.

### Listing Detail View

Select `Open Report` on a card to open the listing at `/dashboard/marketplace/all/<record-id>`. The listing opens in the standard report layout described in [General Report Page](Result-and-Report-Workflows#general-report-page): title, description, web reference, network, published and last-checked dates, content-type tags, screenshot preview, and the expandable [Metadata Panel](Result-and-Report-Workflows#metadata-panel). Report translation, export, sharing, and graph pivots behave as in the other indexed modules.

### Marketplace Results in Other Views

Marketplace records also appear outside the dedicated module:

- Consolidated search includes a `Marketplace` result group, and its `Platform` filter has a `Marketplace` option.
- Geo Fencing Threat Lens includes `Marketplace` as a category.
- Feeder statistics count marketplace records under `Breached and stolen data`.

### Marketplace Module Compared with the Marketplaces Filter

General Intelligence also offers a `Marketplaces` subcategory. The two are different:

| | `Marketplace` module | General Intelligence `Marketplaces` |
| --- | --- | --- |
| Data | Structured listings collected by the marketplace collector | Crawled web pages classified as marketplace sites |
| Unit of result | One listing | One page |
| Listing fields | Vendor, market name, category, price, currency, status | Not available |
| Use it for | Finding what is being sold, by whom, and for how much | Finding marketplace sites and general page content about them |

Use the `Marketplace` module when you need listing-level detail. Use the General Intelligence `Marketplaces` view when you want broader coverage of marketplace sites and pages.

### Access and Licensing

Marketplace has no license of its own. It follows the Data Breach module permission:

- the sidebar entry is shown to administrators and to users whose license includes the Data Breach module, such as `osint_basic`, `osint_advanced`, or `enterprise`
- search is available to the admin, member, analyst, and demo roles when their license includes the Data Breach module
- the listing detail view also opens for users holding the `maintainer` license

A user without the Data Breach module receives a `No license for module: breach` error if they open a marketplace route directly.

## Compromise Monitoring

Compromise Monitoring tracks defacement-style website incidents where sites were altered, hijacked, cloned, or otherwise compromised. Backend routes and some report names still use the `defacement` term, but the current sidebar label is `Compromise Monitoring`.

Subcategories:

- `All`
- `Hacked`
- `Phishing`
- `Databases`

The detail view commonly exposes:

- target URL
- date saved
- attacker or defacer
- team name
- server or IOC context
- breach or source reference
- IP and location

![Compromise Monitoring report view](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/defacement-report-20260326.png)

<sub>Compromise Monitoring result detail with target and attacker context.</sub>

## Social

The Social module aggregates intelligence from social and community platforms.

Supported views:

- `All`
- `Telegram`
- `Twitter`
- `Mastodon`
- `Pastebin`
- `Forum`
- `Reddit`
- `Facebook`
- `Instagram`
- `LinkedIn`
- `TikTok`
- `YouTube`

Use this module for:

- early warning and chatter monitoring
- leak discovery
- discussion tracking
- platform-specific searches

![Social or feed-style intelligence results](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/social-report-20260326.png)

<sub>Example of a stream-oriented social intelligence view.</sub>

### Discussion Route

Discussion opens discussion-style chat and social result contexts. It uses the current result container and can open chat, social, general, leak, exploit, and compromise-monitoring reports.

Use the Social module for normal sidebar navigation. Use Discussion when a workflow routes through discussion-style result paths.

## Exploit

Exploit focuses on vulnerability and exploit-related intelligence.

Key views:

- `CVE`
- `Tools`
- `ZeroDay`

This module is useful when starting from:

- a known vulnerability ID
- a product or platform with public exploit coverage
- a threat report mentioning exploit tooling

The E2E workflow covers all tested exploit entry points:

- `All`
- `CVE`
- `Tools`
- `ZeroDay`

![Exploit module results](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/exploit-results-20260326.png)

<sub>Exploit search workflow across the tested vulnerability and tooling views.</sub>

## Actors & Malware

Actors & Malware is the APT Intel workspace for actor and malware tracking. It is exposed as a licensed sidebar module when the user's license allows access.

Key views:

- `All`
- `APT`
- `Malware`
- `Compromised-Actors`

Use this module when starting from:

- an APT actor name or alias
- a malware family, signature, or reporter
- a country-linked threat actor question
- a need to compare actor and malware records in one search

Actor and malware results open into detail reports with the same report review, export, and pivot behavior used by other indexed investigation modules.

## News Feed

News Feed is the stream-oriented intelligence area for news-style content and current reporting. It is useful for users who want a curated readout without first building a structured query.

The tested feed workflow covers:

- opening the `News` feed view
- submitting a live query
- opening a report
- reviewing JSON-backed detail inside the report

![Feed report view](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/feed-report-20260326.png)

<sub>Feed report workflow with structured detail and raw response inspection.</sub>

## Help & Support

The profile menu exposes a support workflow that is part of the tested navigation model.

Covered user-visible behavior includes:

- opening Help & Support from the profile menu
- filling email, subject, and message fields
- submitting the support request

![Help and support modal](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/support-modal-20260326.png)

<sub>Support modal used for direct in-app support requests.</sub>

---

← [Navigation Reference](Navigation-Reference) · [Orion Core](Orion-Core) · [Stealer Logs](Stealer-Logs) →
