← [Live Lookup and Scan Modules](Live-Lookup-and-Scan-Modules) · [Orion Core](Orion-Core) · [Result and Report Workflows](Result-and-Report-Workflows) →

## CTI Graph

CTI Graph is the relationship-mapping module for cyber threat intelligence pivots.

It opens in its own tabbed workspace and supports multiple sessions.

Key concepts:

- `Cluster` nodes
- `Document` nodes
- `Property` nodes
- grouped nodes
- directional connections

### Core CTI Features

- session tabs
- sidebar filters
- graph and list views
- node search and highlighting
- physics toggle
- expand or collapse controls
- right-side listings panel
- import and export support
- report export

The listings panel provides a document-oriented summary of the current graph state, while the legend explains node and edge types.

![CTI graph workspace](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/cti-graph-20260326.png)

<sub>CTI graph workspace with filter controls, graph canvas, listings, and session actions.</sub>

### Advanced Graph Builder

The Advanced Graph Builder is used when a single CTI filter is too broad. It opens from the CTI Graph advanced filter control and lets the analyst combine multiple graph fields in one search.

The builder supports:

- up to eight filter rows
- searchable field selection
- `AND` and `OR` joins after the first row
- direct text values for property-style fields
- searchable cluster values for cluster-style fields
- removing individual rows
- clearing the active builder chips after execution

The first row acts as the initial condition. Additional rows refine or broaden the graph query depending on the selected join operator. Use `AND` when all conditions should be present in the graph result, and use `OR` when any of the selected conditions should be enough to bring related nodes into the result.

Typical Advanced Graph Builder workflow:

1. Open `CTI Graph`.
2. Expand the advanced builder control.
3. Choose the first field, such as country, actor, IP, domain, cluster, or another available graph field.
4. Enter a value or choose a cluster value.
5. Add another row when the investigation needs a second condition.
6. Choose `AND` or `OR` for the new row.
7. Execute the search.
8. Review the generated filter chips and graph result.
9. Clear the builder chips when returning to a broader graph view.

The builder is useful for questions such as:

- show graph records tied to a country and a specific infrastructure value
- find relationships that match either of two indicators
- narrow a noisy graph to a cluster plus one supporting property
- prepare a cleaner graph before exporting JSON or a PDF report

The tested CTI workflow also confirms the following operator-visible actions:

- switching filter type to `Cluster`
- applying graph filters
- searching and highlighting matching nodes
- switching between graph and list views
- collapsing and reopening the listings panel
- toggling physics simulation
- opening the Advanced Graph Builder
- adding multiple builder rows
- joining builder rows with `OR`
- executing builder filters and clearing generated filter chips
- creating, renaming, importing, exporting, and closing sessions
- exporting report options such as JSON and graph PDF
- opening canvas context-menu actions

![CTI export modal](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/cti-export-modal-20260326.png)

<sub>CTI export modal with tested report-export options such as JSON and graph PDF.</sub>

![CTI context menu](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/cti-context-menu-20260326.png)

<sub>CTI graph context-menu actions opened directly from the graph canvas.</sub>

## Social Intel

Social Intelligence has three workspaces. **Profile Intelligence** is the profile-search and investigation workspace at `/dashboard/social-intel`. **Social Monitoring** opens **Manage Profiles** at `/dashboard/manage-profiles`, where you manage captured browser sessions, personas, monitors, and run results. **Identity Resolution** at `/dashboard/identity-resolution` compares two profiles for impersonation.

| Workspace | Use it for |
| --- | --- |
| Profile Intelligence / profile search | Find accounts from a username or image, inspect saved and live profile data, and explore relationships. |
| Social Monitoring / Manage Profiles | Capture platform sessions, create personas and monitors, run posting, ad, hate-speech, or keyword monitoring, and review results. |
| Identity Resolution | Compare a reference profile with a suspected impersonator and review the impersonation-risk and same-person scores with their evidence. |
| Social indexed search | Search already indexed social content. This is separate from profile discovery and monitoring. |

The **Manage Profiles** candidate popup inside profile search selects discovered profiles for an investigation. It is different from the full **Manage Profiles** monitoring page.

### Profile Search (Profile Intelligence)

1. Open **Social Intelligence > Profile Intelligence**.
2. Enter a username or handle and select **Search**, or use **Scan by image** to upload a PNG, JPEG, WebP, or GIF.
3. Follow the scan in **Scan History**. Open a completed entry to return to its results; use the available cancel, retry, or delete controls on the relevant entry.
4. Review the discovered platforms. When candidate selection is offered, open the **Manage Profiles** popup, filter platforms or usernames, and select the profiles to investigate.
5. Select a platform to open its profile. Use **Open Profile** to compare the result with the source account.
6. Review **Details**, **Online Presence**, **Stealer Logs**, and the platform's supported content or relationship tabs. A tab is available only when the platform and returned data support it.
7. Use the **Relationship graph** button to explore connections, or return to the profile list for detailed review. Where **Normal** and **Darkweb** source tabs appear, use them to switch result sources.

A matching username is a candidate identity, not proof that two accounts belong to the same person. Compare profile links, names, images, published content, and relationships before treating a match as confirmed.

### Saved Results, Live Fetching, and Login

A discovery scan can save basic profile details, online-presence matches, and exposure results before a live browser fetch succeeds. These saved results remain visible when available, even if the extension cannot fetch additional data. A failed live fetch does not erase them.

Live fetching needs the Orion browser extension and, for platforms that require authentication, a valid login to that platform in the same browser. When **Login required** appears:

1. Select **Login** to open the platform in a separate tab.
2. Complete the platform's login, then return to Orion.
3. Select **Reload** for the affected section after login has completed.
4. Continue reviewing saved results while live data is unavailable.

The **Details**, **Online Presence**, and **Stealer Logs** panels have their own reload controls. Content and relationship sections expose their own sync state and supported fetch controls. A running indicator means work is still in progress; it does not mean the displayed saved data has already been refreshed. A profile with no saved details or enrichment still shows the fetch prompt or error until data becomes available.

| What you see | What to do |
| --- | --- |
| Extension install or update prompt | Follow the browser-specific instructions, then return to the profile. |
| Login required with saved results below | Log in to the source platform and reload the section; the saved results can still be reviewed. |
| No saved results and a fetch error | Check the extension, platform session, and profile URL, then retry. |
| Empty or unavailable content tab | Check whether that platform supports the section and whether the source returned any data. |

### Exposure Results and Exports

The dashboard's **Exposure Signals** panel shows stealer-log matches for the investigated identity across domains. Inside an individual platform, **Stealer Logs** narrows those matches to that platform's domain when its host can be resolved. These two views can therefore show different counts.

Where an export menu is available, choose PDF, CSV, or JSON. Stealer-log exports use the credentials report layout: each source record retains its labeled fields instead of being squeezed into one wide table. The selected view determines the records included. Treat a saved exposure record as evidence to review, not as confirmation that a credential still works.

### Social Intel Layout

The workspace includes:

- a tab bar for multiple social-analysis sessions
- a collapsible left home menu for created scans and saved jobs
- a graph toolbar for search, mode switching, export, and scan actions
- a central graph canvas or list view
- modal workflows for profile management, metadata, aliases, and follower scans

This is not a single-screen graph. It is a multi-state workspace where the user can move among:

- graph view
- list view
- summary popups
- profile-management modals
- follower/following import popups
- metadata search results

### Core Entry Points

Social Intel supports several starting paths:

- direct username scanning
- image-based and reverse image profile discovery
- manual custom-entity entry
- guided entity lookup submission from the add-entity modal
- reopening previously created scan jobs from the left home menu

This makes Social Intel useful for both:

- known-profile investigations
- unknown-profile discovery from an uploaded image

![Social Intel workspace](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/social-intel-20260326.png)

<sub>Social Intel graph workspace used for username and relationship mapping.</sub>

### Graph and List Views

The graph view is intended for structural relationship analysis. The list view is intended for profile-by-profile inspection and management.

Common view actions include:

- switching between graph and list views
- searching within the graph toolbar
- clearing graph search input
- enabling or disabling graph physics where available
- opening relationship popups directly from graph nodes
- opening list rows to review platform-specific detail

Use graph view when you want to understand how entities connect. Use list view when you want a more structured review of profiles, links, summaries, and platform records.

The graph is a view of the Social Intel dashboard rather than a separate page. The round diagram button beside the gear switches between the profile list and the graph, and lights up while the graph is shown. Everything around it — scan history, scan box, breadcrumb — stays in place.

In graph view:

- clicking a scan in the left history adds that user's node instead of opening the profile
- the `Find a username in this graph...` box lists only users already in the graph, and offers `Add @handle` for one that is not
- each account node carries badges for the relationship sets found on it, such as `Followers` and `Commenters`
- right-clicking an unscanned contact offers `Scan @handle`, which starts a normal scan and refreshes the graph when it finishes
- removing a user is done from its own node panel

The set of users in the graph is saved per account, so reopening Social Intel restores the same relationship picture.

![Social Intel relationship graph view](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/social-relationship-graph-20260326.png)

<sub>Relationship graph view showing a scanned account, its platform node, and follower and commenter badges.</sub>

### Session Management

Use the left **Scan History** to reopen saved investigations and the graph controls to retain the relationship view for your account. Reopening a saved scan is different from capturing a browser login session: browser sessions are managed under **Social Monitoring > Sessions** and are used to authenticate platform requests.

Export the current investigation from the available report controls when you need to share its findings. A report export is not a browser session file or a tenant backup.

### Add-Entity Workflow

The add-entity modal supports more than one submission mode.

Available tested behavior includes:

- opening an entity type such as `Phone`
- using an API query mode
- validating that the submit button stays disabled until a valid input is present
- switching from API mode to manual mode
- entering a manual value
- submitting the new entity into the social workspace

This matters because Social Intel is not limited to scraped social accounts. It can also be used to place analyst-defined entities into the investigative graph.

### Image-Based Profile Discovery

The image-based workflow is one of the more advanced Social Intel paths.

It supports:

- uploading an image
- waiting for image recon processing
- opening the manage-profiles modal
- filtering candidate platforms
- reviewing discovered usernames
- opening direct profile links for discovered accounts
- fetching the selected profile into the workspace
- reopening completed profile jobs from the left home menu
- selecting multiple discovered profiles and updating the graph with them

Use this workflow when a screenshot, avatar, or reused profile image is the starting point instead of a known handle.

### Manage Profiles Modal

The manage-profiles modal is the main control surface for discovered or queued profile candidates.

From this modal, users can:

- filter platforms
- search usernames
- review discovered profile links
- fetch profile data
- select all fetched profiles
- update the graph with the selected profiles
- cancel without applying changes

This modal is central to the Social Intel workflow and should be treated as part of the main graph system, not as a secondary helper.

Profile detail panels can expose platform-specific sections for profile search results, posts, videos, shorts, followers, following, images, online presence, metadata, wanted-list context, forum profile matches, saved profile candidates, and stealer-log matches. Availability depends on the platform and on which data was found for the selected username.

Use the profile detail panels to move from broad identity mapping into source-by-source review. Posts, videos, and shorts help review published content; followers and following show relationship context; images and online presence help validate whether the same identity appears elsewhere; stealer-log and wanted-list sections highlight risk context that may require a case or tenant alert follow-up.

![Social Intel manage profiles modal](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/social-manage-profiles-20260326.png)

<sub>Manage-profiles modal used to filter, inspect, fetch, and push discovered accounts into the graph.</sub>

![Social Intel list view](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/social-intel-list-view-20260326.png)

<sub>Social Intel list-view mode for profile-by-profile review after graph ingestion.</sub>

### Browser Extension and Captured Sessions

Live profile fetching runs through the Orion browser extension. Saved recon results can remain available when live fetching fails; profiles with no saved data still need a successful fetch. When it is missing, Social Intel and the Manage Profiles page show an install prompt: Firefox installs the signed build in one click, while the Chrome package is downloaded and loaded manually from `chrome://extensions` with Developer mode on.

![Orion extension install prompt](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/social-extension-install-20260326.png)

<sub>Install prompt shown while the Orion extension is not available to the browser.</sub>

The **Sessions** tab on the Social Monitoring / Manage Profiles page lists the platforms returned by the extension and the number of sessions saved for each. From here users can fetch a session for a platform, and expand a platform to verify, re-capture, or delete an individual saved session.

![Manage Profiles captured sessions](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/social-manage-profiles-page-20260326.png)

<sub>Manage Profiles page listing supported platforms and their captured session counts.</sub>

### Summary Popup and Metadata Search

The summary popup provides deeper profile inspection beyond the main graph or list node.

Supported summary actions include:

- opening the summary popup from a list entry
- reviewing all detected platforms for the selected subject
- opening `Profile Metadata Results`
- entering metadata search tokens
- validating no-token error states
- running metadata searches with terms such as leaked email or other keywords
- reviewing returned external links
- pivoting into a selected platform from within the popup
- reopening external profile links

This popup is where profile-level enrichment becomes operationally useful. It combines raw profile context with searchable metadata and quick pivots.

![Social Intel summary popup](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/social-summary-popup-20260326.png)

<sub>Summary popup used for platform review, enrichment actions, and detailed subject inspection.</sub>

![Social Intel metadata results](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/social-metadata-results-20260326.png)

<sub>Metadata-search results inside the Social Intel summary workflow.</sub>

### Followers, Following, and Connections

The followers/following workflow is more than a read-only count view.

Covered actions include:

- opening the followers-and-following popup
- switching among `Followers`, `Following`, and `Connections`
- filtering discovered related accounts
- fetching more followers from inside the popup
- selecting discovered related accounts
- confirming selection to import those accounts back into the main workflow
- reopening created follow-based jobs from the left home menu
- selecting all imported results and updating the graph

In practice, this means Social Intel can expand an investigation outward from one profile into a broader relationship set rather than staying limited to the original target.

A `connection` is someone who **engaged** with the profile, not someone who follows it. Orion reads the commenters off each of the profile's own posts and deduplicates them into a single people list, remembering which posts each person commented on. One handle therefore appears once in `Connections` even when it commented on several posts, and the count of those posts is kept with it.

The graph carries the same relation. Commenters hang off the account node as a `Commenters` badge; an individual commenter's edge reads `commented on @handle`, and the edge weight and its node panel show how many distinct posts that person commented on. When a commenter is also a scanned user, the two users are joined through the platform node they share. One that has not been scanned yet can be added to the graph as its own user, or scanned directly from its node.

Each fetch section keeps its own state: a band above the results shows whether the section is up to date and when it was last synced, `Sync all` refetches it, and the section resumes on its own if the page is reloaded while a fetch is still running.

![Social Intel profile fetch tabs](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/social-followers-popup-20260326.png)

<sub>Profile fetch tabs with the per-section sync band, alongside exposure, wanted-list, and phone-lookup panels.</sub>

### Images, Followers, and Re-Scan Controls

Within the summary popup, the suite covers several enrichment actions:

- `Fetch Followers`
- `Fetch Following`
- `Fetch Images`
- `Re-scan profile`

These actions make the popup a live enrichment console rather than only a static summary.

### Aliases and Context Menus

The graph canvas supports right-click or context-menu style interaction paths.

Covered behavior includes:

- triggering a context menu from the canvas
- opening the `Set Alias` action
- editing an alias value
- saving the alias
- seeing the alias reflected in later list or summary views

Aliases are useful when the analyst wants a cleaner investigation label than the raw discovered username.

### Relationship Popups

Social Intel also supports relationship-specific popups from graph nodes.

These popups can expose:

- related-account information
- external account links
- quick-close controls

This makes it possible to inspect a connection without leaving the graph canvas.

### What the Legend Represents

The legend distinguishes visual object types such as:

- user profiles
- platforms
- platform groups
- custom entities
- relationship or connection types

Understanding the legend is important when the graph becomes dense. It tells the user whether they are looking at:

- a discovered profile
- a platform wrapper
- a manually added entity
- or a relationship generated by enrichment

### Recommended Social Intel Workflow

1. Start with a known username or an uploaded image.
2. Fetch the initial profile set into the workspace.
3. Review the manage-profiles modal and push selected profiles into the graph.
4. Switch between graph and list views as needed.
5. Open the summary popup for metadata and platform review.
6. Fetch followers, following, or images where useful.
7. Rename aliases or add custom entities if the graph needs cleanup.
8. Export the session when the relationship picture is complete.

## Social Monitoring

Open **Social Intelligence > Social Monitoring** (`/dashboard/manage-profiles`). The page heading is **Manage Profiles**. It has three tabs:

| Tab | Purpose |
| --- | --- |
| Sessions | Capture, verify, replace, upload, download, or delete browser sessions for supported platforms. |
| Monitoring | Add and manage monitors: personas, posting and ad-monitoring accounts, and hate-speech or keyword monitors for your own or external profiles. |
| Results | Review running and completed activities, inspect findings, stop active runs, and clear saved results. |

Install or update the extension when prompted. **Monitoring** and **Results** become available once the extension is ready and the platform list has loaded successfully. While the extension is not ready, the page returns to **Sessions**.

### Supported Platforms

The platform list comes from the extension and is limited to the platforms that support automation: Facebook, Instagram, X, Threads, Reddit, Pinterest, YouTube, TikTok, Quora, Patreon, OK.ru, Hashnode, Behance, and MeWe. X is listed as `x`; older Twitter entries are not offered. Other platforms reported by the extension are not shown on this page. Posting is not available on MeWe and Behance, so their monitors do not show the **Post** control.

### Capture and Maintain Browser Sessions

1. In **Sessions**, find the platform and use `Fetch session` while signed in to the intended platform account in that browser. A successful capture is verified automatically.
2. Expand the platform row to inspect its saved sessions, capture time, verification state, and detected username. A session used by a monitor shows `Already in use`; hover over it to see which monitor uses it.
3. Use `Verify` to check a session. A successful check shows the detected account; a failed check shows the error to resolve before monitoring.
4. Use `Edit` to capture a replacement session when the login expires or the wrong account was captured.
5. Use `Upload` on the platform row to import a saved session file (`.zip` or `.json`), or `Download` on a session to export it.

The dot next to each platform and session shows its state: green for verified, red for a failed verification, and grey for a session that has not been checked yet.

Up to **10 sessions per platform** can be saved. When the limit is reached the fetch button reads `Max reached`; delete an unused session before capturing another. Session files contain authentication material; keep downloaded copies private. Deleting a session asks for confirmation. When monitors use it, the confirmation states how many; deleting it removes the session from those monitors and marks them disconnected, so capture or attach a replacement before running them again.

### The Monitoring Tab

**Monitoring** lists your monitors in two groups:

| Group | Contains |
| --- | --- |
| Private Monitors | Posting accounts, monitors that use your persona's own connected account, and personas that are not yet assigned to an account. |
| External Monitors | Hate-speech and keyword monitors that watch someone else's profile through its URL. |

Each monitor row shows the persona or label name, an activity badge (`Post`, `Ad Monitoring`, `Hate Speech Monitoring`, or `Keywords Monitoring`), `Cron: On` when daily runs are enabled, the connection status, the platform, the attached session, and the monitored profile URL for external monitors. Warning badges appear when something is missing:

- `No session attached`: the monitor cannot run until a session is attached. Use `Attach session` to attach a verified session for that platform that no other monitor with the same activity is using. The button is disabled when no such session exists; capture one in **Sessions** first.
- `No persona assigned`: a posting monitor needs a persona before it can post.

The row controls depend on the activity:

| Control | Shown for | Action |
| --- | --- | --- |
| `Post` | Posting monitors on platforms that support posting | Publishes a post through the connected account. Requires an assigned persona and an attached session. |
| `Ad` | Ad-monitoring monitors | Starts ad detection with the attached session. |
| `Scan` | Hate-speech and keyword monitors | Starts a hate-speech or keyword scan of the monitored profile. |
| Edit (pencil) | Posting and external monitors | Opens the monitor for editing. |
| View details (eye) | Monitors that use your persona's own account for ad, hate-speech, or keyword monitoring | Opens the monitor read-only. These monitors cannot be edited; delete and recreate them to change settings. |
| Delete (bin) | All monitors | Deletes the monitor after confirmation. |

Unassigned personas appear under **Private Monitors** with their age group, gender, location, and interests, and can be edited or deleted. While a scan runs, the monitor row shows the number of running scans and the current step.

### Add a Monitor

Select `Add a Monitor` to open the monitor drawer. Choose the **Account** first, then the **Activity Type**:

| Account | Meaning | Available activities |
| --- | --- | --- |
| `Persona` | Uses your persona and its connected account. No URL is needed. | `Posting`, `Ad Monitoring`, `Hate Speech Monitoring`, `Keywords Monitoring` |
| `External Account` | Monitors an external or target profile through its URL. | `Hate Speech Monitoring`, `Keywords Monitoring` |

A new monitor starts with `Persona` and `Ad Monitoring` selected. Switching to `External Account` while `Posting` or `Ad Monitoring` is selected changes the activity to `Hate Speech Monitoring`. Switching back to `Persona` clears the profile URL.

Complete the **Account Details**:

1. **Platform**: select a supported platform.
2. **Session**: select a captured session for that platform. Sessions already used by another monitor with the same activity are marked `(Already in use)`, and a warning offers `Go to Sessions` to capture another. When the platform has no sessions, the drawer shows `Go to Sessions` instead of the list.
3. **Profile URL** (`External Account` only): enter the full profile URL of the account to monitor. The URL must belong to the selected platform and point to a profile, not a post, video, or system page; a mismatch shows an explanation under the field.
4. **Label**: a name that identifies the monitor in lists and results.
5. **Target Keywords** (`Keywords Monitoring` only): type a keyword and press Enter or select `Add`. At least one keyword is required. Remove a keyword with its chip's remove control.
6. **Automated Cron Job**: turn on to include this monitor in the scheduled daily run.

With the `Persona` account, also complete the **Persona Details**:

- **Persona Name**, **Age Group**, **Gender**, and **Interests** (select up to three) are required.
- **Country** and **City** are optional.
- **Adult Status** is derived from the age group: `13-17` is shown as Minor, all other groups as Adult.

Select `Save`. Orion creates the persona first and then the monitor with that persona assigned. If a required field is missing, the drawer shows the first problem, for example `Age group is required`, `Label is required`, `Platform and Profile URL are required`, `Select a platform and available session`, or `At least one keyword is required for keywords monitoring`.

> **One account per persona**
>
> A persona can be assigned to only one monitor. Saving a second monitor with the same persona is rejected with "This persona is already assigned to another profile". Removing a persona clears its assignment; it does not create a replacement persona.

### Create a Persona Without an Account

To prepare a persona before an account is available, open `Add a Monitor`, keep the `Persona` account, set **Activity Type** to `Posting`, fill in the **Persona Details**, and save without selecting a platform. The persona appears under **Private Monitors** as unassigned. Persona-only saving is available only with the `Posting` activity; other activities require a platform and session.

### Run Monitors Manually

- **Post** publishes content through the connected account. It is an external posting action, not a read-only scan. It requires an assigned persona, a readable session, a supported platform, and content available for that persona's settings. A profile can have one successful manual post per UTC day.
- **Ad** starts ad detection using the monitor's session. Review the detected ads in **Results**.
- **Scan** on a hate-speech monitor collects the monitored profile's posts and classifies each as **Hate Speech** or **Normal**.
- **Scan** on a keyword monitor collects the monitored profile's posts and marks those that contain any target keyword as **Keyword Matched**. Keyword monitoring does not run the hate-speech classifier.

If the application reports that no post content is available, adjust the persona's age group or interests to a supported content set. If a session cannot be read or has expired, capture it again and reattach it. Manual triggers are refused while the daily scheduler is running; wait until it finishes before retrying.

### Scheduled Daily Runs

The daily scheduler processes only monitors with **Automated Cron Job** turned on. A monitor is skipped when it has no attached session, no activity, or a session that cannot be read; posting monitors are also skipped when they have no assigned persona. Monitors without the cron job enabled run only when triggered manually.

### Results

In **Results**:

- Filter by **Account** and choose what to show: `Ads Monitoring`, `Posts`, `Hate Speech Monitoring`, or `Keywords Monitoring`.
- Results are grouped into `Running now`, `Today`, `Last 7 days`, and `Earlier`. Running activities stay visible in every view.
- Each row shows the account, the persona when one is assigned, whether the run was `Manual` or `Automated`, and the time. Running rows show the current step. Unsuccessful runs show `Failed` or `Session Expired` and the reported reason.
- Expand a row to review ads or posts, source links, classifications, and available engagement statistics. Detected ads show whether they were classified as `Scam` or `Not Scam`, and any extracted indicators under `IOCs`.
- In `Keywords Monitoring`, an expanded row lists the posts that matched, with the matched keywords as chips. Use `Show other posts` to also see the posts that did not match.
- `Posts` lists successfully published posts with their links. Failed post attempts appear as rows with the failure reason.
- Use `Stop` to cancel a manual run. `Stop daily run` requests that the active scheduled run and the remaining daily batch stop; it is broader than cancelling one monitor's scan. Wait for the stopping state to finish. Stopping does not remove content already published or undo completed work.
- Use the bin control on a row to remove that record, or `Clear All ...` (or `Clear Profile ...` when an account is selected) to remove all results of the current view after confirmation. Clearing results is separate from deleting a monitor, persona, or session.

If a scheduled batch was stopped, it is recorded as handled for that day; restarting the backend does not restart the same daily batch. Results and running indicators refresh automatically while the page is open.

## Identity Resolution

**Identity Resolution & Impersonation Detection** compares two social media profiles and estimates whether one is impersonating the other, and whether both belong to the same person. Open **Social Intelligence > Identity Resolution** (`/dashboard/identity-resolution`). The entry is listed below **Profile Intelligence** in the Social Intel group, which is available to administrators and to non-demo users whose licenses include the Social Intel module.

The two profiles can be on the same platform or on different platforms. Supported platforms are Instagram, Reddit, YouTube, TikTok, X (Twitter), Facebook, Pinterest, Threads, Quora, Patreon, MeWe, OK.ru, Hashnode, and Behance.

### Compare Two Profiles

1. Enter the **Reference** profile URL: the authentic or baseline account.
2. Enter the **Candidate** profile URL: the suspected copycat account being investigated.
3. Check the line under each field. A recognised profile shows the platform and handle, for example `Instagram · @brand`. An unusable link shows the reason instead.
4. Select `Compare Profiles`, or press Enter in either field. The button stays disabled until both URLs are valid profile links for two different accounts.

Use the swap control between the fields to exchange the reference and candidate. Profile pictures are always compared as part of the analysis.

The URL check runs before anything is sent and rejects links that do not point to a user profile, for example:

- a post, reel, pin, or video link instead of the profile
- a subreddit or other community page instead of a user
- a system page such as search, explore, or settings
- a domain that is not one of the supported platforms

When both fields point to the same account on the same platform, a warning explains that the comparison requires two distinct accounts.

### Read the Verdict

The **Verdict** panel shows two scores from 0 to 100:

| Score | Meaning | Levels |
| --- | --- | --- |
| Impersonation Risk | How likely the candidate is imitating the reference. Higher is more concerning. | `Low` below 40, `Moderate` 40–69, `High` 70 and above |
| Same-Person Likelihood | How likely both accounts are run by the same owner, for example an official secondary account. | Same thresholds |

Each score has a short summary. **Key findings** lists the most important observations behind both scores. A low impersonation risk together with a high same-person likelihood usually indicates a legitimate account owned by the same person or organisation.

### Side-by-side Profiles

**Side-by-side Profiles** places the collected public data of both accounts next to each other:

- profile picture, display name, verified badge, handle, and platform; select the handle to open the profile
- `Private` or a non-active account status when the platform reports one
- followers, following, and post counts, using the platform's own labels such as Subscribers, Pins, or Videos; a count that could not be collected shows its collection status instead
- bio and external links

### Structured Evidence Matrix

The **Structured Evidence Matrix** lists every signal used in the assessment. Each entry shows the signal name, its category (Identity, Visual, Content, Network, or Activity), the reference and candidate values, the comparison result, and an explanation. Each entry also shows:

- the direction: `Links accounts` when the signal connects the two profiles, `Sets apart` when it indicates they are different, or `Neutral`
- the strength, from weak to definitive, shown as a bar of up to four segments

Signals include platform scope (same or cross-platform), handle similarity and digit padding, display name, bio similarity and cross-references between the bios, external links, profile picture similarity, verification status, follower and following asymmetry, post history, privacy settings, and parody disclaimers. Signals whose data could not be collected for either profile are skipped.

> **Interpreting the result**
>
> Scores are probabilistic indicators derived from public profile metadata. They do not constitute legal identity verification. Review the evidence and both profiles before acting, for example before submitting a takedown. When profile pictures cannot be fetched, or fields are missing, the assessment uses fewer signals.

---

← [Live Lookup and Scan Modules](Live-Lookup-and-Scan-Modules) · [Orion Core](Orion-Core) · [Result and Report Workflows](Result-and-Report-Workflows) →
