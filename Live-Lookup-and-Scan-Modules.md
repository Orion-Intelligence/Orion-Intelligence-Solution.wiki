← [Stealer Logs](Stealer-Logs) · [Orion Core](Orion-Core) · [Graph Investigation Modules](Graph-Investigation-Modules) →

## Entity Lookup

Entity Lookup is used for targeted live lookups rather than passive indexed browsing. The sidebar label is `Entity Lookup`, and the module groups focused enrichment workflows in one place.

Available lookup types:

- `Email Breach`
- `Social Scanner`
- `Wanted List`
- `National Identity`
- `Playstore Scanner`
- `Software Scanner`
- `File Scanner`
- `Text Analysis`
- `Crypto Scanner`
- `DKIM Lookup`

![Entity Lookup view](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/entity-api-email-breach-20260326.png)

<sub>Entity Lookup interface for live lookup workflows.</sub>

### Common Entity Lookup Use Cases

- breach validation for a single email
- identity enrichment
- app and software lookups
- file analysis
- text analysis for spam or malicious URL detection
- crypto-address context
- email-authentication (DKIM/DMARC/SPF) posture checks
- email forensics and delivery tracing for a received message

## DKIM Lookup

DKIM Lookup is part of Entity Lookup. It inspects email-authentication posture (DKIM, SPF, and DMARC) and can trace how a message was delivered. The page has two tabs: **Domain Lookup** and **Raw Email Forensics**.

### Domain Lookup

Discovers DKIM selectors for a domain, validates each DKIM DNS record, and runs the related DMARC and SPF checks.

Inputs:

- `Domain` (required), for example `example.com`
- `Selector` (optional)

If a selector is provided, only that selector is checked. If the selector field is left empty, the lookup discovers selectors automatically from public archives and common selector names, then validates each discovered selector one at a time.

For each selector the result shows whether the record was found, the syntax and public-key checks, the key type and size, the source (live DNS or archive), any warnings (such as a weak 1024-bit key or a record seen only in archives), and the raw record. A `Domain Security` panel summarizes the domain's DMARC policy and SPF record. Completed lookups can be exported as a report.

Use Domain Lookup for:

- confirming a domain's DKIM selectors and record validity
- reviewing DMARC policy and SPF publication for a domain
- spotting weak keys or selectors no longer published in live DNS

### Raw Email Forensics (Email Trace)

Analyzes a single received message from its raw source instead of from a domain. In your email client, open the message, view its original source, and paste the full message — headers **and** body — into the box. A **How to get this?** button at the top-right of the panel shows step-by-step instructions for Gmail, Outlook / Microsoft 365, Apple Mail, Yahoo, and Thunderbird.

For that specific message the result reports:

- **DKIM Signature** — the signing domain and selector, and whether the receiving server recorded a `dkim=pass`.
- **SPF Check** — the SPF result, the sending server's originating IP, and the envelope sender.
- **DMARC Policy** — the DMARC result, the `From` domain, and the published policy (for example `p=quarantine`).
- **Network Hops** — the delivery route rebuilt from the `Received` headers, shown as a timeline (source at the bottom, destination at the top).

Use Raw Email Forensics for:

- checking whether a specific message was authenticated (spoofing and phishing triage)
- tracing where a message actually originated and which servers it passed through
- confirming the SPF, DKIM, and DMARC results for a message you received

The results reflect the authentication verdicts recorded in the message headers and the routing they describe; they are a fast forensic read of the message rather than an independent re-verification of the DKIM signature.

## Text Analysis

Text Analysis is part of Entity Lookup. It is used when the artifact is text rather than a file, domain, username, or IP address.

Use Text Analysis for:

- suspicious message bodies
- text that may contain malicious URLs
- spam or phishing-style content checks
- short copied snippets that do not justify a full file upload

The output depends on the configured analysis service, but the workflow follows the same scan-oriented pattern: provide the input, run the analysis, review the result, and use the result in a broader investigation if needed.

## File Scanner

File Scanner is the upload-based analysis area inside `Entity Lookup`.

### Main Modes

The workflow supports two related use cases:

- file IOC extraction
- APK analysis

### Supported Behavior

The File Scanner workflow includes:

- file-type validation
- size validation
- upload and processing progress
- grouped IOC output
- export and print for supported scan types

### IOC Extraction Output

For file IOC extraction, Orion groups indicators into categories such as URLs, packages, permissions, tampering markers, and other extracted values based on the uploaded content.

![File scanner result](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/file-scanner-report-20260326.png)

<sub>File-scanner workflow after upload and successful analysis.</sub>

## Web Scans

Web Scans is the live scanning area for web-facing targets. Depending on the selected scan, the workflow may run through Entity Lookup, Network Intel, or the scan report view used to reopen completed scan jobs.

### Available Scan Types

- `Basic Scan`
- `Port Scan`
- `Repository Scan`
- `SEO Scan`
- `APK Scan`

### Standard Workflow

The standard web-scan flow is:

1. enter a target domain or repository-style URL
2. run the scan
3. wait for loading-step progress
4. review the generated report
5. reopen the report from scan-job notifications if needed

### Report Structure

The resulting report commonly includes:

- a security grade
- host and port
- TLS status
- scan metadata such as `Scanned On` and `Scanned By`
- categorized findings
- evidence or proof blocks
- download and print actions

### Findings and Error States

Finding sections also show severity and confidence labels, so the report can be used for quick triage as well as export.

Scan failures are handled with retry guidance and error messaging.

![Web scan report](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/web-scan-report-20260326.png)

<sub>Web scan report with security posture, findings, and metadata.</sub>

![APK scan result](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/apk-scan-report-20260326.png)

<sub>APK scan workflow after file upload, analysis, and report generation.</sub>

## Tracked Scan Jobs

Long-running scan and lookup actions are tracked as scan jobs. This applies to several Entity Lookup, Web Scan, Network Intel, crypto, dynamic social, wanted-list, and national-identity workflows.

Scan jobs can appear in the left home menu and notification surfaces with states such as queued, running, done, or error. Users can reopen completed scan reports, resume incomplete jobs, and poll running jobs without starting the same scan from scratch.

User-visible scan job actions include:

- opening the completed scan report
- returning to an incomplete job
- polling a running job for fresh status
- marking a scan notification as seen
- deleting one completed scan notification
- clearing all completed scan notifications

Duplicate scan handling follows these rules:

- if an identical scan is already running, Orion reuses the existing running job
- if an identical scan completed in the last three days, Orion opens the previous result automatically
- if the last identical completed scan finished more than three days ago, Orion asks whether to use the previous result or run a new scan
- choosing to run a new scan sends the request with `force_new=true`

Notification controls allow terminal scan jobs to be marked seen, deleted individually, or cleared in bulk. Incomplete jobs are prioritized so users can continue active work before reviewing completed scans.

Scan reports open from notifications, result links, or completed scan workflows. Users normally do not need to type a direct address manually.

## Network Intel

Network Intel provides live recon workflows for domains and IPs.

Tabs:

- `Host Recon`
- `IP Scan`
- `Vulnerability Scan`

![Network intelligence view](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/network-intel-host-recon-20260326.png)

<sub>Network Intel module for recon and vulnerability review.</sub>

### Host Recon

Host Recon looks up the DNS records of a domain or host name: addresses, mail servers, name servers, TXT, CNAME, SOA and CAA records, and the SPF and DMARC records. When a host name such as `scanme.nmap.org` is searched, the records of its parent domain are listed as well, and a DMARC policy published on the parent domain is shown with the domain it comes from. Every search is a fresh lookup. Each resolved IP can be opened to see its IP Scan details.

### IP Scan

IP Scan is reconnaissance for a single IP address. It lists the open ports, the service and software on each port, TLS certificates, HTTP details, and where the address is hosted. The selector next to the search box sets how many of the most common ports are checked: 100, 1,000 or 5,000.

IP Scan does not report CVEs, vulnerabilities or misconfigurations. Use Vulnerability Scan for those.

![Network Intel IP scan](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/network-intel-ip-scan-20260326.png)

<sub>IP-scan result view with service and infrastructure context for a resolved address.</sub>

### Vulnerability Scan

Vulnerability Scan reviews security issues for a supplied target and includes:

- progress feedback
- elapsed time
- downloadable report output
- cancel support during scanning

After a target is resolved, the vulnerability view lists the primary domain and any discovered subdomains as selectable targets. Each target can be scanned with a depth level before opening the target result:

| Depth | Intended use | Tool coverage shown in the UI |
| --- | --- | --- |
| `Low` | fast first-pass review when the analyst needs quick signal | URL probes and heuristic checks |
| `Medium` | broader validation when the target needs passive security review | URL probes, heuristic checks, ZAP passive checks, and CVE lookup |
| `High` | deeper review when the analyst accepts a longer scan | URL probes, ZAP spider, heuristic checks, ZAP passive checks, and CVE lookup |

Changing the depth prompts the user to confirm the scan before the selected target is run. The selected depth is stored per target in the current view, so one target can be scanned at `Low` while another target is reviewed at `Medium` or `High`.

Completed vulnerability results can show severity summary cards, extracted response details, scanned URLs, request metadata, and individual findings. Findings may include title, category, risk, description, affected URL, reference URLs, and evidence snippets when those fields are returned by the scanner.

![Network Intel vulnerability scan](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/network-intel-vulnerability-scan-20260326.png)

<sub>Vulnerability-scan result view with severity summary and findings.</sub>

### Common Toolbar Features

The Network Intel toolbar can include:

- query input
- status indicators
- result count
- elapsed time
- download report
- cancel current run
- optional geo search support for relevant views

Geo support is especially relevant when working from host-oriented results and wanting to pivot from a location or coordinates into nearby IP discovery.

![Network Intel geo modal](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/network-intel-geo-modal-20260326.png)

<sub>Geo-assisted pivot modal used from network results.</sub>

## Satellite Intel

Satellite Intel is Orion's geo-fencing map workspace for infrastructure, facilities, transportation tracking, and satellite imagery review. It combines a Leaflet map, indexed map entities, nearby facility discovery, live aircraft and ship overlays, and comparison imagery in one operational view.

Satellite Intel can be opened from the sidebar as `Satellite Intel`. It is also embedded inside the consolidated results `Geo Fencing` tab, where the top toolbar can switch between `Satellite Map` and `Threat Lens`.

![Satellite Map overview](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/satellite-map-overview-20260326.png)

<sub>Satellite Map overview with indexed map entities, facility filters, search, tracking controls, selection state, and the map renderer.</sub>

### Access and Licensing

The sidebar entry is available to admins and users with the `osint_advanced` module. If the module is unavailable, the sidebar entry remains gated by the subscription prompt.

Satellite Intel can be opened from the Geo Fencing sidebar entry or from consolidated geo-fencing flows.

The embedded view exposes the `Satellite Map` and `Threat Lens` toggle. The map view keeps its own panel menu, layer switcher, facility dashboard, imagery-analysis panel, location modal, and tracking overlays.

### Map Renderer and Layers

The map renderer uses Leaflet. The `Street` layer uses the Carto Voyager tile set, while the `Satellite` layer uses ArcGIS World Imagery.

Map behavior includes:

- world-bounds limiting so the map does not wrap horizontally
- dynamic minimum zoom based on the rendered container
- map movement events that update the active viewport
- feature focusing from search results
- selected-location rendering after a geocode or coordinate lookup
- marker sizing refresh after zoom changes
- sidebars for aircraft and ship details

![Satellite Map satellite imagery layer](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/satellite-map-satellite-layer-20260326.png)

<sub>Satellite imagery layer selected from the map layer control.</sub>

### Indexed Map Entities

On load, the dashboard requests indexed map entities and converts them into map features with name, type, source, coordinates, optional capacity, and a stable feature identifier.

The dashboard can show power and infrastructure facility categories, including:

- hydro
- solar
- wind
- gas
- coal
- oil
- nuclear
- geothermal
- biomass
- waste
- storage
- cogeneration
- petcoke
- wave and tidal
- airport
- port
- warehouse
- industrial
- military
- other

The `All Facilities` panel shows loaded and visible counts. Users can select all categories, clear all categories, or toggle individual categories to control which indexed points render on the map.

### Search and Selection

The dashboard search box filters loaded map entities and nearby facilities. Selecting a result focuses the map on that feature and updates the `Selection` panel.

The selection panel can show:

- facility or entity name
- normalized type
- source, such as `WRI` or `OSM`
- capacity in megawatts when available
- coordinates in latitude and longitude form

### Location Search and Nearby Facilities

The `Location` button opens the shared geocode modal. Users can search for a place, enter coordinates, adjust the map coverage delta, and apply the location to the Satellite Map.

![Satellite Map location modal](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/satellite-map-location-modal-20260326.png)

<sub>Location modal used to scope Satellite Map facilities and tracking overlays.</sub>

After a location is applied, Satellite Intel:

- focuses the map on the selected coordinates
- records the active viewport
- loads nearby facilities for the selected viewport
- refreshes enabled aircraft and ship tracking against the scoped viewport
- enables the location-target control so the user can return to the selected location

Nearby facilities are normalized into the same map-feature shape used by indexed entities. Point, line, polygon, and multipolygon geometries are converted into renderable coordinates. Facility kinds are normalized into Orion map categories such as airport, port, warehouse, industrial, military, solar, wind, hydro, coal, gas, oil, storage, and other.

![Satellite Map nearby facilities](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/satellite-map-location-facilities-20260326.png)

<sub>Nearby facilities loaded for a selected location, with facility counts and category breakdowns.</sub>

### Aircraft and Ship Tracking

The `Tracking` panel controls live transportation overlays.

Aircraft tracking uses the active map bounds and can include OpenSky credentials when configured.

Ship tracking uses the active map bounds. Bounds are clamped to valid latitude and longitude ranges, and the request can include an AISStream API key when configured.

Tracking behavior includes:

- separate toggles for `Aircraft` and `Ships`
- loading indicators per tracking source
- visible counts in the tracking buttons
- matching aircraft and ship counts in the facilities summary
- marker rendering on the map
- detail sidebars when a tracking marker is selected
- aircraft detail lookup by ICAO
- aircraft track lookup
- ship detail lookup by MMSI
- viewport refreshes for ships after the map moves

If a tracking feed is pending or busy, the polling helper keeps waiting. If a feed returns an error, the dashboard shows the tracking-specific error while preserving the rest of the map context.

![Satellite Map aircraft and ship tracking](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/satellite-map-tracking-20260326.png)

<sub>Aircraft and ship tracking enabled with counts shown in the dashboard panels.</sub>

### Imagery Analysis

The panel menu opens `Imagery Analysis`. This view is used for satellite image comparison and anomaly review at a selected location.

The imagery workflow supports:

- selecting or reusing a location
- choosing an image type from the advanced controls
- choosing a timeline date
- resetting the date to the default
- loading a comparison set
- opening generated images in a lightbox

When `Load comparison` is clicked, the view runs a combined comparison flow. If no explicit month is selected, Orion can also request a year-ago image for comparison. Anomaly analysis runs against the selected imagery set.

The result panel can show:

- number of comparison images loaded
- image labels for each returned month
- anomaly alert level
- NDVI delta score
- scan coordinates
- month count for the anomaly scan
- empty-image and failed-request states

![Satellite Map imagery analysis](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/satellite-map-imagery-analysis-20260326.png)

<sub>Imagery Analysis panel with comparison output and anomaly summary for the selected map location.</sub>

### Empty and Error States

Satellite Intel keeps map and dashboard state visible while individual data sources load or fail.

Common states include:

- the main loading overlay while large map or entity requests are in progress
- `Select location to load facilities` before nearby facility lookup
- `Loading facilities...` while a facility request is running
- `No facilities found` when a scoped lookup returns no renderable records
- request-failed messaging in Imagery Analysis
- aircraft and ship feed warnings beside the affected tracking control

Clearing the selected location resets the focused feature, selected feature, nearby facilities, tracking data, and location overlay while keeping the base indexed map entities available.

## Geo Fencing Threat Lens

Threat Lens is the geo-fencing threat-intelligence workspace. It turns consolidated threat records into a country-oriented map, overlays category relationships as arcs, and runs an IP exposure scan for the active map scope.

Threat Lens can be opened directly from the dashboard sidebar as `Threat Lens`. It is also available inside Satellite Intel as the `Threat Lens` tab, where it shares the geo-fencing map workspace without showing the standalone filter button.

![Threat Lens overview](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/threat-lens-overview-20260326.png)

<sub>Threat Lens overview with map, country ranking, category layers, live feed, archive, and IP scan status.</sub>

### Access and Licensing

The sidebar entry is available to admins and users with the `osint_advanced` module. When the module is not available, the sidebar item remains visible but gated by the subscription prompt.

Threat Lens can be opened as its own geo-fencing workspace or from the Satellite Intel tab switcher.

### Data Request and Filtering

Threat Lens requests consolidated map, feed, and category data based on the currently selected dashboard filters.

Before the request is sent, empty values, default values, empty arrays, and `all` selections are removed. The keyword field `q` and page field are kept so that an empty search can still load the complete Threat Lens dataset.

The standalone filter drawer uses the Threat Lens filter model:

- network type
- date range
- content type
- platform
- platform result count

Changing filters refreshes the Threat Lens search. In the embedded Satellite Intel tab, the parent geo-fencing shell controls the surrounding map toolbar and opens the same filter behavior from its side panel.

![Threat Lens filters](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/threat-lens-filters-20260326.png)

<sub>Threat Lens filter drawer for network, date, content, platform, and platform-count filtering.</sub>

### Consolidated Category Coverage

The implementation reads these consolidated result categories:

- `Leak`
- `Tracking`
- `News`
- `Exploit`
- `Defacement`
- `Chat`
- `Social`
- `Generic`

Each category has its own map color. Result records are deduplicated by hash, document id, id, URL, title, and creation date. If those fields are missing, the raw document body is used as the fallback identity.

Country labels are extracted from the available country and location fields, including `m_country`, `m_country_name`, `m_location`, `country`, and `location`. Comma, semicolon, and pipe-separated values are split into individual countries. Two and three letter region codes are normalized through browser region display names when possible.

The map data builder then produces:

- total result count
- ranked country counts
- per-category country counts
- document country groups used for arc generation
- feed items sorted by timestamp

### Search Panel

The search panel supports free-text keyword searches and country pivots.

Search actions:

- type a keyword and press `Enter`
- type a keyword and click `Search`
- click a top highlighted country

When the keyword matches a country known by the map layer, Threat Lens converts the search into a country-filtered request. In that case it sends an entity filter for `m_country`, enables strict matching, disables full search, and focuses the country on the map. For other keywords, the value is sent as `q`.

![Threat Lens search](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/threat-lens-search-20260326.png)

<sub>Threat Lens keyword search with active keyword state and refreshed country/category context.</sub>

### Map, Countries, and Arcs

The map renderer uses ArcGIS SceneView with a global dark basemap. It loads a country feature layer, highlight styling, tooltip handling, arc graphics layers, and IP marker layers.

The country layer provides the selectable geographic surface. Hovering a country shows the country name, total count, and category breakdown. Clicking a country selects it, focuses the map on the country geometry, updates the summary panel, and starts a country-scoped IP exposure scan when boundary data is available.

Threat arcs are generated from records that mention more than one country. The renderer builds animated connections between country pairs, groups them by category color, and rotates visible arcs in batches of up to five. When a country search is active, the map shows only arc connections linked to the selected country.

The renderer also watches zoom and interaction state:

- close zoom switches to a street-oriented night basemap
- map movement pauses arc animation while interacting
- completed navigation can request a new viewport IP scan
- resize handling keeps the scene stable inside dashboard layouts

Documentation capture can use a fallback map state so screenshots remain stable while preserving the same visible panel flow.

### Summary Panel

The summary panel reports the active Threat Lens state:

- selected country, when one is selected
- current status message
- visible arc count
- per-category selected-country breakdown
- IP scan status, scope, range, and marker count

Both the search panel and summary panel can be collapsed to clear map space.

### News Feed and Archive

Threat Lens converts result documents into feed cards. Each card can include title, summary, source link, date, category label, category color, and up to four highlights such as platform, risk, channel, attacker, IOC, CVE, or content type.

There are two feed panels:

- `News Feed` shows only `News` category records
- `Archive` shows leak, tracking, exploit, defacement, chat, social, and generic records

Feed controls:

- collapse or expand each feed
- local text search inside the loaded feed records
- range filtering for `1 Day`, `1 Week`, and `All Time`
- auto-scroll while the pointer is away
- temporary pause during hover, wheel, or touch interaction
- safe link opening for HTTP and HTTPS source URLs

The feed range buttons filter data already loaded into the browser. The side filter date range requests refreshed data for the selected time window.

![Threat Lens feeds](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/threat-lens-feeds-20260326.png)

<sub>Threat Lens feed panels with local archive search and feed range filtering.</sub>

### IP Exposure Scan Overlay

Threat Lens automatically uses the Network Intel geo scanner to look for exposed IP-backed camera or IoT records near the active map scope.

Default behavior:

- initial coordinates are `20, 0`
- default radius is `12,000 km`
- default max IP count is `200`
- the summary label is `Global view`

Viewport and country behavior:

- map movement can request a viewport-based scan
- country selection changes the scope to the selected country
- country boundary data is passed to marker rendering when available
- repeated scans with the same scope, center, and radius are deduplicated

The scan posts coordinates, radius, and max-IP count through the Network Intel geo-camera scan flow. Completed results are normalized from returned IP arrays or camera arrays, limited to renderable records, and displayed as map markers. Selecting an IP marker opens the Threat Lens IP detail popup.

The IP scan panel shows:

- running, ready, complete, or error state
- marker count
- scope label
- radius label
- progress/status text
- previous markers kept when a later scan returns no renderable records

### Empty and Error States

If the Threat Lens data request fails, the map is cleared and the status message explains that the data source could not be loaded. If records load but no country metadata is present, the workspace reports the loaded record count and explains that no country highlights were found.

If records contain countries but no multi-country co-occurrence, the country ranking still appears while the arc count remains zero.

If an IP exposure scan fails, the IP scan panel changes to the error state and preserves the map context.

---

← [Stealer Logs](Stealer-Logs) · [Orion Core](Orion-Core) · [Graph Investigation Modules](Graph-Investigation-Modules) →
