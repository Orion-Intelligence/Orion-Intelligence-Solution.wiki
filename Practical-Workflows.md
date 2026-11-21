← [Detailed UI Coverage Appendix](Detailed-UI-Coverage-Appendix) · [Orion Core](Orion-Core) · [Notes and Limitations](Notes-and-Limitations) →

## Workflow 1: Broad Investigation

1. Start in `Homepage` or `General Intelligence`.
2. Enter a keyword or topic.
3. Use `Advance` and sidebar filters to narrow the results.
4. Switch search mode if the results are too broad or too narrow.
5. Open a report for the most relevant record.
6. Review metadata and open CTI Graph if a relationship pivot is needed.

## Workflow 2: Identity Exposure Check

1. Open `Data Breach` or `Entity Lookup`.
2. Search for an email or identity value.
3. Review breach details or live lookup results.
4. Use Stealer Logs if deeper credential evidence is required.

## Workflow 3: Infrastructure Review

1. Open `Network Intel` or `Web Scans`.
2. Enter a domain or IP.
3. Run the appropriate recon or scan view.
4. For vulnerability scans, choose the target and scan depth that match the investigation need.
5. Review the report, severity, scanned URLs, request details, and evidence.
6. Export the report if it needs to be shared externally.

## Workflow 4: Profile Mapping

1. Open `Social Intel`.
2. Scan a username.
3. Review the graph or list view.
4. Open profile summaries and metadata popups.
5. Add custom entities or manage connections if needed.

## Workflow 5: Tenant Monitoring

1. Configure IOC values in `Profile > IOC`.
2. Review alert summaries from the tenant homepage.
3. Open category alert reports for the highest-risk items.
4. Export alerts when sharing findings with teammates.
5. Adjust `Profile > Alert Scanners` if future scans should include or exclude specific categories.
6. Create or link a case when an alert needs ownership, tasking, or closure tracking.

## Workflow 6: Actor Or Malware Investigation

1. Open `Actors & Malware`.
2. Search by actor name, alias, malware family, country, signature, reporter, or related keyword.
3. Switch between `APT`, `Malware`, and `Compromised-Actors` when the result type is unclear.
4. Open the actor or malware report.
5. Pivot to related indicators, infrastructure, reports, or graph views when relationship context is needed.

## Workflow 7: Geo-Fencing Review

1. Open `Geo Fencing` or `Satellite Intel`.
2. Search for a place or enter coordinates.
3. Review indexed facilities and nearby facility results.
4. Enable aircraft or ship tracking if transportation context matters.
5. Use `Imagery Analysis` for comparison or anomaly review.
6. Switch to `Threat Lens` when country-level threat records or map arcs are more relevant than facilities.

## Workflow 8: Long-Running Scan Review

1. Start the scan from `Entity Lookup`, `Web Scans`, `Network Intel`, or a geo camera workflow.
2. Leave the page only after the scan job has been created.
3. Use the notification or scan-job surface to reopen incomplete or completed scans.
4. Reuse recent completed results when the application offers them.
5. Choose a new scan only when a fresh result is required.

## Workflow 9: Case Handoff

1. Create a case from `Profile > Case-Management`.
2. Add the primary entity and the first set of artifacts.
3. Attach uploaded files, linked reports, or raw alerts as separate artifacts.
4. Verify uploaded artifact-file integrity before handoff where the action is available.
5. Assign analysts or tasks.
6. Use the case filters and analytics view to monitor open, stale, high-risk, or unassigned work.
7. Move the case through the tracking board as work progresses.
8. Close the case only after it reaches `resolved`.
9. Export a PDF or generate a share link for review, then revoke the share when review ends.

---

← [Detailed UI Coverage Appendix](Detailed-UI-Coverage-Appendix) · [Orion Core](Orion-Core) · [Notes and Limitations](Notes-and-Limitations) →
