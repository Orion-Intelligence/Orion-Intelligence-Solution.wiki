← [System Administration](System-Administration) · [Orion Core](Orion-Core) · [Practical Workflows](Practical-Workflows) →

This appendix documents exact user-visible behaviors verified during documentation coverage. It is intended to close the gap between a feature overview and the concrete interactions that an operator, tenant user, or administrator can perform in the current product.

## Authentication and Session Lifecycle

The tested authentication lifecycle includes:

- loading the login page from the public entry point
- signing in as an administrator
- keeping the browser access token in an encrypted HTTP-only cookie rather than local storage
- applying progressive delays after consecutive unsuccessful login attempts
- opening the profile menu and signing out
- requesting a password-reset email
- receiving the same reset-request result regardless of whether an account exists
- requesting recovery with a registered email and global recovery key
- opening a tokenized reset-password screen
- validating that the new password cannot match the old password
- applying a new password successfully
- signing in again with the updated password
- encountering a two-factor prompt after enabling `2FA`
- viewing the 2FA QR image and OTP input state
- requiring the current password before password, 2FA, or recovery-key changes

## Sidebar and Global Navigation States

The automation covers both content navigation and structural sidebar behavior.

Supported navigation behaviors include:

- expanding and collapsing sidebar groups
- collapsing the whole sidebar
- re-expanding the whole sidebar
- visiting all major search, scan, graph, tenant, and admin groups that are available to the current role
- opening external or support-oriented entries from the main navigation where configured

For user documentation purposes, that means the sidebar is not only a static menu. It is expected to support:

- nested group expansion
- condensed and expanded display modes
- role-based visibility
- license-based visibility

The profile menu is also part of this navigation model. Tested behavior includes:

- opening the profile menu
- reaching Help & Support from the profile menu
- signing out from the profile menu

## Homepage, Heatmap, and Support Interactions

The homepage is validated as more than a search landing page. The automated flow covers:

- world heatmap rendering
- tooltip visibility on country hover
- tooltip hide behavior on pointer leave
- opening a country-level report from the map
- closing the country report with the close button
- closing the same report by clicking the overlay
- fallback behavior when heatmap data or world data changes

The support workflow is also covered directly from the profile menu:

- opening the Help & Support modal
- filling email, subject, and message fields
- submitting the support request

## Search Behavior and Result Expectations

Documentation coverage validates that indexed modules are not only searchable but also return stable, inspectable result structures.

Covered search behavior includes:

- general keyword searching
- module-specific searching
- result opening from cards and table rows
- returning from a report to the original listing
- opening reports in both modal-style and page-style layouts
- validating first-result content against fixtures in key modules

The search-result verification suite explicitly checks stable first-result expectations for:

- `General Intelligence`
- `Data Breach`
- `Compromise Monitoring`
- `Social`
- `Exploit`
- `Feed`

This means the manual should treat these modules as search-first experiences with expected, stable result-card or row-based layouts, not as experimental views.

## Indexed Module and Tab Coverage

The suite covers more module variations than the earlier manual described explicitly.

`General Intelligence` coverage includes:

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

`Data Breach` coverage includes:

- `All`
- `Databases`
- `Tracking`
- leak URL and dump-reference fields inside breach reports

`Compromise Monitoring` coverage includes:

- `All`
- `Hacked`
- `Phishing`
- `Databases`

`Social` coverage includes:

- `All`
- `Telegram`
- `Twitter`
- `Mastodon`
- `Pastebin`
- `Forum`
- `Reddit`

`Exploit` coverage includes:

- `All`
- `CVE`
- `Tools`
- `ZeroDay`

`Feed` coverage includes:

- `News`

`Stealer Logs` coverage includes:

- `IOCS`

## Report Opening, JSON Review, and Chat Workflows

Report handling is one of the most deeply exercised areas of the suite.

Covered behaviors include:

- opening the first available report from multiple modules
- verifying that a report can open as a page or modal, depending on module layout
- opening JSON-backed report viewers
- closing modal reports with escape
- opening chat from a report
- sending a chat message
- verifying that a chat response area renders messages

The manual should therefore treat chat and JSON review as first-class report features, not optional side notes.

## Search Tools and Advanced Filters

The suite covers two layers of filtering:

- toolbar-level search tools
- sidebar filter drawers

Toolbar-level coverage includes:

- toggling `Advance`
- opening `Tools`
- changing result sort order
- switching search behavior between semantic, OR, AND, and full-query modes
- clearing entity-filter selections

Sidebar-filter coverage includes:

- network filtering
- safe-search filtering
- content-type filtering
- date-range filtering
- reset
- apply
- auto-apply and manual-apply variations

The tests also verify these filters across multiple modules, including:

- `General Intelligence`
- `Data Breach`
- `Compromise Monitoring`
- `Social`
- `Exploit`
- `Feed`

Advanced resilient filter validation also scans report detail and metadata after filtering, which means filtering is expected to affect downstream report inspection, not just the list page.

For users, that means the filtering model should be understood as end-to-end rather than cosmetic. The tested behavior confirms:

- search-tool mode changes affect the actual returned result set
- sort order changes are preserved into refreshed searches
- side filters can be applied repeatedly across different modules
- date filters support both matching and intentionally empty result windows
- filtered state is expected to remain meaningful when opening report detail and metadata panels

## Pagination, Load More, and Result Expansion

The suite validates navigation through large result sets rather than assuming a single-page result view.

Covered pagination and expansion behaviors include:

- next-page navigation in `General Intelligence`
- next-page navigation in `Data Breach`
- next-page navigation in `Compromise Monitoring`
- next-page navigation in `Social`
- next-page navigation in `Exploit`
- next-page navigation in `Feed`
- directory pagination
- directory page-number navigation
- directory lazy expansion by scrolling to the bottom
- stealer-log row expansion
- IOC row expansion in consolidated tables
- consolidated `See More` and `See Less` toggles where present

This matters operationally because the interface is tested as a browsing workspace, not only a single-query landing page. Users should expect:

- multi-page navigation in indexed modules
- progressive loading where directory-style surfaces support it
- expandable rows and cards in result-heavy modules
- persistence of the browsing context while moving in and out of details

## Stealer Logs: Full Tested Behaviors

In addition to the broader description above, the stealer-log suite covers:

- tag-based basic searching
- advanced row-based condition building
- validation of empty or invalid search states
- result download initiation
- password-scheme modal opening
- password-length and character-class filtering
- helper-driven pivots from results
- expansion of matched credential rows
- review of email and telemetry fields inside expanded rows

This means Stealer Logs should be understood as a full hunting workspace with both simple and compound-query modes.

## Consolidated: Full Tested Behaviors

The consolidated area is one of the deepest tested surfaces in the application.

Covered behaviors include:

- opening `Deep Search`
- opening `IOCs`
- using the profile-scoped consolidated view
- searching from the homepage into consolidated
- reviewing defacement-style threat cards inside deep search
- expanding and collapsing grouped threat cards
- inspecting keyword and coverage insight sections
- expanding all insight sections
- searching inside the threat-actor insight panel
- testing no-match behavior inside insight search
- opening report details from consolidated results and returning
- filtering consolidated results by network
- validating that filtered result cards reflect the chosen network
- opening the domain-scanner modal
- running subdomain scans
- running IP lookup when available
- running wayback-style scans when available
- closing the domain-scanner modal
- opening IOC tables for stealer and threat entries
- expanding the first several IOC rows
- switching IOC search terms and validating both non-empty and empty states
- downloading IOC results
- applying password-scheme filters from the consolidated IOC context
- applying date filters that produce both non-empty and empty results

The consolidated right-side insight panel should therefore be considered part of the documented workflow, not an ancillary convenience.

## CTI Graph: Full Tested Behaviors

The CTI suite covers substantially more than opening the graph.

Covered CTI behaviors include:

- switching graph filter type to `Cluster`
- applying CTI filters
- opening the Advanced Graph Builder
- adding multiple advanced-builder rows
- selecting searchable advanced-builder fields
- joining builder rows with `OR`
- executing advanced-builder filters
- clearing generated builder filter chips
- searching the graph toolbar
- validating highlighted results
- opening export-report modals
- switching between graph and list views
- collapsing and expanding the listings panel
- toggling physics simulation
- creating a new CTI session
- renaming a CTI session
- exporting the current session through the `Export Current Session` action
- importing a session from JSON
- closing a session tab
- selecting export format options such as JSON and graph PDF
- opening a context menu from the graph canvas

There is also component-level branch coverage for:

- graph-change handling
- empty category handling
- rotated category sets
- report retrieval by country

Those coverage points confirm fallback and re-render behavior in the current UI.

## Social Intel: Full Tested Behaviors

The social graph area is also extensively exercised.

Covered behaviors include:

- scanning a username
- switching between graph and list views
- clearing graph search
- creating and renaming a social session
- exporting a social report
- opening the add-entity modal
- validating disabled and enabled submit states
- submitting both guided lookup and manual entity entries
- triggering a graph context-menu path
- opening image-based profile search
- uploading an image for recon
- reviewing the manage-profiles modal
- filtering discovered platforms
- fetching profiles
- selecting all discovered profiles and pushing them into the graph
- opening summary popups
- searching profile metadata with tokens
- opening external profile links
- fetching followers
- fetching following
- fetching images
- rescanning a profile
- reopening manage-profiles and cancelling
- opening follower/following scan popups
- switching among followers, following, and connections tabs
- selecting discovered related accounts
- confirming follower/following imports
- opening relationship popups from graph nodes
- opening related account links
- setting an alias through the context menu

This is one of the richest modules in the product and should be documented as a multi-step graph, list, and modal workflow rather than only as a graph view.

## Entity Lookup and Scan Modules: Full Tested Behaviors

Documentation coverage includes every documented live lookup workflow currently present in the main product:

- `Email Breach`
- `Social Scanner`
- `Wanted List`
- `National Identity`
- `Playstore Scanner`
- `Software Scanner`
- `File Scanner`
- `Crypto Scanner`

It also covers the web-scan routes:

- `Basic Scan`
- `Port Scan`
- `Repository Scan`
- `SEO Scan`
- `APK Scan`

Specific validated actions include:

- submitting text lookups
- submitting file uploads
- showing success badges
- downloading reports
- printing reports
- resetting file-upload flows with `Analyze Another File`
- re-uploading and re-running the same scanner after reset

The tested scan and lookup journeys are therefore more specific than a single generic “scan” action. They include:

- email-driven breach validation
- social handle lookups
- wanted-person lookups
- national identity checks
- Playstore package lookups
- software-name searches
- file-upload IOC extraction
- cryptocurrency address or hash lookups
- web-target scans for basic, port, repository, SEO, and APK workflows

## Network Intel: Full Tested Behaviors

The Network Intel suite covers:

- host recon search
- IP scan search
- vulnerability scan search
- target selection inside vulnerability scanning
- depth-aware vulnerability scanning controls
- detail row expansion and collapse
- downloading reports from each main network-intel tab
- export-trigger validation

The Geo IoT modal is also covered end to end, including:

- opening the modal
- closing with the close control
- closing with the cancel control
- switching between map mode and manual mode
- zooming in and out on the map
- editing coordinates manually
- editing radius
- editing max-IP count
- switching back to map mode
- starting a geo scan
- reusing the selected coordinates as the active network-intel query

## Satellite Map: Full Tested Behaviors

The Satellite Map documentation flow covers the embedded Geo Fencing map workspace inside consolidated results.

Covered behaviors include:

- loading the Satellite Map from the dashboard
- loading indexed map entities
- rendering the Leaflet map before screenshots are captured
- selecting all loaded map-entity categories
- showing loaded and visible entity counts
- switching from the street map layer to the satellite imagery layer
- searching loaded map entities from the dashboard panel
- selecting a search result and updating the selection panel
- opening the geocode location modal
- applying coordinates from the location modal
- loading nearby facilities
- showing nearby facility counts and type breakdowns
- enabling aircraft tracking
- enabling ship tracking
- showing aircraft and ship counts in the tracking and facilities panels
- opening the panel menu
- switching to `Imagery Analysis`
- loading comparison imagery from the satellite imagery flow
- running anomaly analysis
- rendering comparison and anomaly output before capture

## Threat Lens: Full Tested Behaviors

The Threat Lens documentation flow covers the standalone Threat Lens workspace.

Covered behaviors include:

- loading the Threat Lens page from the dashboard
- rendering the map fallback during documentation capture
- loading consolidated Threat Lens data
- ranking top highlighted countries from consolidated country metadata
- rendering category-layer rows for leak, tracking, news, exploit, defacement, chat, social, and generic records
- rendering live news feed records
- rendering archive feed records
- running the default IP exposure scan through the Network Intel geo scanner
- showing IP scan scope, radius, status, and marker count
- searching Threat Lens with a keyword
- showing the active keyword state
- applying local archive-feed search
- switching feed range filters
- opening and capturing the Threat Lens filter drawer

## Directory: Full Tested Behaviors

The directory workflow is covered as an operational browsing surface rather than a search-first module.

Covered behaviors include:

- initial page load
- table and empty-state validation
- progressive loading by scrolling
- pagination to page two and back to page one
- filtering by network
- filtering by index
- filtering by content type
- applying and clearing date ranges
- full filter reset

## Account Settings, Preferences, and Reset Journey

The suite covers more account behavior than the current summary described.

Covered account behaviors include:

- avatar upload
- theme toggle
- two-factor toggle
- current-password confirmation for sensitive changes
- one-time recovery-key generation and replacement
- post-update persistence
- returning to login after logout
- viewing the 2FA challenge screen
- requesting password reset from login
- switching between Reset password and Account recovery without retaining fields or errors
- validating email and recovery-key formats before submission
- returning a generic result for validly formatted reset and recovery requests
- reading the reset email flow
- submitting an invalid reused password
- submitting a valid new password
- logging in again with the updated password

## User Management, License Visibility, and Subscription States

The user-management suite covers both admin and non-admin behavior.

Covered behaviors include:

- creating multiple users with different roles
- assigning licenses during creation
- logging in as those users
- verifying sidebar visibility based on assigned licenses
- verifying that some users see only indexed modules
- verifying that some users also see breach, social, exploit, feed, stealer-log, or scanner modules
- updating account preferences as a non-admin user
- triggering the stealer-logs subscription or paywall flow for a demo user
- showing a near-expiry trial banner for a member user
- deleting managed users until only protected system users remain

This means license-aware UI visibility and paywall/subscription behavior are part of the documented product behavior.

In practical terms, the tested product states include:

- users whose sidebar is limited to core indexed modules only
- users who gain additional breach, social, exploit, feed, stealer-log, or scanner visibility through license assignment
- users whose role grants scanner and entity-API access
- demo or limited users who are redirected into subscription/paywall flows instead of full module access
- expiring users who receive warning banners before access changes

## Tenant Provisioning and Tenant Operations

The tenant suite covers the full tenant lifecycle, including both admin-side and tenant-side workflows.

Covered provisioning and onboarding behaviors include:

- tenant signup
- email verification
- admin review of tenants
- tenant verification state changes
- enterprise-license assignment
- tenant onboarding wizard completion
- tenant IOC initialization during onboarding
- creating a tenant sub-user
- editing tenant user quota

Covered tenant-home behaviors include:

- tenant homepage navigation
- alert export
- notification sidebar opening
- opening alert details from notifications
- exporting alert reports from multiple alert contexts
- opening category alert cards
- creating a custom alert
- date filtering for tenant alerts
- flushing all alerts after confirmation through the `Flush All` workflow

The tenant-alert workflow therefore includes both content review and alert-maintenance controls, not only passive monitoring.

## Audit Logs and Administrative Operations

Administrative audit coverage includes:

- opening the audit-log page
- exporting audit records
- applying a date range that intentionally yields no rows
- resetting filters to return to populated records
- using the audit-log page in both tenant-management and standalone admin contexts

## System Settings and Error States

System Settings coverage includes both successful edits and validation failures.

Covered behaviors include:

- opening the system settings page
- entering edit mode
- changing the application name
- editing external URLs such as data sources, adversaries, and pricing
- saving the updated configuration
- attempting to upload an oversized authentication-dashboard icon
- showing the `File too large` validation error for files above `1 MB`

This should be documented explicitly because it is one of the tested administrative guardrails in the platform.

## Case Management: Full Tested Behaviors

The case-management suite covers the active investigation workflow from creation through evidence handling, status movement, closure, sharing, and archive review.

Covered behaviors include:

- opening Case Management from the profile area
- creating a case with core fields and a primary entity
- assigning an analyst when an eligible analyst is available
- opening the created case detail page
- filtering the case list by case ID or text
- filtering by status, severity, priority, and case type
- changing sort order
- switching between open and archived case lists
- switching between `Case List` and `Analytics`
- rendering the analytics panel
- editing case details
- editing the primary entity
- adding and editing related entities
- adding file artifacts
- uploading artifact files
- verifying artifact-file integrity
- showing verified file integrity state
- editing artifact metadata
- adding linked-report artifacts through report source and search controls
- adding raw-alert artifacts
- deleting artifact files
- adding and editing tasks
- adding and editing linked cases
- adding comments
- exporting a case PDF
- creating a public case share link
- revoking case share links
- moving a case through the tracking board with required reasons
- closing a resolved case
- enforcing read-only controls after closure
- archiving a closed case and reviewing it from the archived list

This means Case Management should be documented as a complete investigation workspace rather than only a form for saving case metadata.

## Chatbot and Report Conversation Flow

The tested chatbot and report conversation behaviors are listed in [DeepIntel](DeepIntel#chatbot-and-report-conversation-flow).

---

← [System Administration](System-Administration) · [Orion Core](Orion-Core) · [Practical Workflows](Practical-Workflows) →
