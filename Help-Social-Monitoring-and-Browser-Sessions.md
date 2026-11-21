← [Social Intel Followers, Following, Relationships, And Context Menu](Help-Social-Intel-Followers-Following-Relationships-And-Context-Menu) · [Help Manual](Help-Manual) · [Identity Resolution And Impersonation Detection](Help-Identity-Resolution-And-Impersonation-Detection) →

## Overview

Social Monitoring opens **Manage Profiles**, with **Sessions**, **Monitoring**, and **Results** tabs. **Monitoring** holds personas and monitors, grouped as **Private Monitors** and **External Monitors**. It is separate from selecting discovered candidates in the profile-search popup.

**Search terms:** Social Monitoring, Manage Profiles, capture session, upload session, verify session, expired session, Add a Monitor, persona, external account, posting, ad monitoring, hate speech, keywords monitoring, cron job, stop daily run.

## Navigation

Social Intelligence > Social Monitoring (`/dashboard/manage-profiles`).

## Steps

1. Install or update the browser extension if prompted, and sign in to the intended social platform account in the same browser.
2. In **Sessions**, use **Fetch session** (or **Upload** a saved `.zip`/`.json` session file), then expand the platform and verify the session. Use **Edit** to recapture an expired session. The limit is 10 sessions per platform.
3. In **Monitoring**, select **Add a Monitor**. Choose the **Account**: **Persona** (your persona's own account) or **External Account** (someone else's profile by URL).
4. Choose the **Activity Type**: **Posting**, **Ad Monitoring**, **Hate Speech Monitoring**, or **Keywords Monitoring** (external accounts support only the last two). The drawer opens with **Ad Monitoring** selected.
5. Select the platform and a session, enter a **Label**, and for external accounts the **Profile URL**. For keyword monitoring add at least one target keyword. Turn on **Automated Cron Job** to include the monitor in daily runs.
6. For a **Persona** account, fill in the persona name, age group, gender, and up to three interests, then save. To create only a persona, choose **Posting** and save without a platform.
7. Use the monitor's **Post**, **Ad**, or **Scan** control and follow the activity in **Results**. **Post publishes externally**; it is not a profile-data fetch.
8. In **Results**, filter by Account and choose **Ads Monitoring**, **Posts**, **Hate Speech Monitoring**, or **Keywords Monitoring** under Show. Expand rows to inspect findings; keyword rows show matched keywords and can show the other posts.
9. **Stop** cancels a manual run. **Stop daily run** also stops the remaining scheduled batch; completed work is not undone.

## Troubleshooting

- Tabs unavailable: check that the extension is ready and its platforms loaded. Only platforms that support automation are listed; X appears as `x`.
- No session in the drawer: capture or upload a session for that platform in **Sessions**. Sessions used by another monitor with the same activity are marked as already in use.
- **No session attached** on a monitor: use **Attach session**; it needs a verified, unused session for the platform.
- **No persona assigned**: posting monitors need a persona. A persona can be assigned to only one monitor.
- Save rejected: the drawer names the first missing item, such as age group, label, profile URL, session, or keyword.
- Own-account ad, hate-speech, and keyword monitors open read-only (eye icon); delete and recreate them to change settings.
- Monitor skipped in the daily run: turn on **Automated Cron Job** and make sure a readable session (and, for posting, a persona) is attached.
- Session Expired: sign in again, recapture/verify the session, and reattach it.
- No post content available: review the persona's age group and interests. Only one successful manual post per profile is allowed per UTC day.
- Daily scheduler running: wait before retrying a manual trigger, or use the explicitly labeled stop control if you intend to stop the daily batch.

Deleting a session removes it from the monitors using it and marks them disconnected. Deleting a persona removes its assignment. Review those confirmations before proceeding. Full instructions are in [Social Monitoring](Graph-Investigation-Modules#social-monitoring).

---

← [Social Intel Followers, Following, Relationships, And Context Menu](Help-Social-Intel-Followers-Following-Relationships-And-Context-Menu) · [Help Manual](Help-Manual) · [Identity Resolution And Impersonation Detection](Help-Identity-Resolution-And-Impersonation-Detection) →
