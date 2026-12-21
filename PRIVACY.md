# Counterfoil Privacy Policy

Last updated: December 21, 2026

Counterfoil is an Atlassian Forge application maintained by Raghav Sharma (`https://github.com/Yatsuiii/counterfoil-samples`).

## Zero External Egress (Runs on Atlassian)

- Counterfoil declares **zero** `permissions.external.fetch` backend or client egress domains and zero external webtriggers in `manifest.yml`.
- All backend logic executes strictly inside Atlassian's managed Forge runtime (`nodejs22.x`).
- When matching defect signatures against FDA device safety precedents (`GWQ` and `DPS`), Counterfoil queries a **bundled 7-record snapshot** inside the app package with zero outbound network requests. Clicking an `api.fda.gov` reference link in the UI opens that public URL directly from your own web browser.

## Data Accessed and Processed

When installed on an Atlassian Cloud site, Counterfoil accesses only the least-privilege scopes declared in `manifest.yml`:

- **Jira (`read:jira-work`, `write:jira-work`, `read:object:jira`, `write:object:jira`):**
  - Issue summaries, workflow statuses, labels, Fix Versions, issue links, remote links to Confluence pages, and attached files of any type (EDF/BDF recordings, CSV/TSV/JSON test results, and other files, which are only hashed), tenant site URL (`/rest/api/3/serverInfo`), and comments posted by reviewers or Evidence Watch.
  - Permission checks (`GET /rest/api/3/mypermissions?permissions=ADMINISTER_PROJECTS`) and server-derived `context.accountId` identity used strictly to authorize compliance sign-offs (with default separation of duties), project policy updates, and Confluence specification approvals.
  - The `tracegate-eeg` Jira issue property and Teamwork Graph objects (`tracegate-eeg:<issueKey>`) synced strictly within your Atlassian workspace.
- **Confluence (`read:confluence-content.summary`, `read:page:confluence`):**
  - Page titles, version numbers, and storage-format XHTML tables (device spec, Acceptance Criteria and regression limits) for linked spec pages, hashed with SHA-256 for version pinning and Evidence Watch drift detection.

## Client-Side Header & TAL Scrubber Scope

- When a user selects a local `.edf` or `.bdf` file in the **Upload** tab, the browser parses the file locally in memory, clears fixed 80-byte **Patient ID** (`bytes 8..87`) and **Recording ID** (`bytes 88..167`) header fields, resets **startDate / startTime** (`bytes 168..183`) to EDF+ standard `01.01.85` / `00.00.00`, and strips free-text **EDF+/BDF+ TAL annotation strings** while preserving primary record onsets and bit-exact waveform data before uploading the scrubbed copy to Jira.
- **Scope limitation:** Files previously uploaded directly via Jira's native attachment dialog are not modified retroactively, though residual header identifiers trigger `PII_ALERT` during server verification and block transition to `Done`.
- When you request an attachment check, the Forge backend reads the file from Jira with your permissions using `api.asUser().requestJira`. If Jira denies access, the check cannot read the file. Background updates and workflow validation run separately with the app’s permissions. Forge inspects recording files up to `55 MB` in full and reads header metadata (`bytes 0..65535`) for larger recordings. Counterfoil checks or hashes attachment bytes in memory and discards them. It stores summary findings, SHA-256 hashes, sign-offs and evidence manifests. The original files remain in Jira.

## Data Storage & Retention

- **Atlassian-hosted storage (`storage:app`):** Per-issue and per-attachment inspection summaries, finding metadata, compliance sign-off records, Confluence spec snapshots, project policies, Evidence Watch deduplication markers, and the SHA-256 audit hash chain are stored exclusively inside your Atlassian Cloud site's isolated Forge SQL (MySQL/TiDB) and Forge Key-Value Store (`@forge/kvs`) partitions.
- **Browser storage:** Counterfoil does not store reviewer names, file bytes, PII, or credentials in `localStorage`.
- Counterfoil does not operate any external database, analytics tracker, or telemetry service. Uninstalling Counterfoil from your Atlassian site removes app access to all stored site data under Atlassian Forge's managed storage lifecycle.

## Contact

For questions or deletion requests, open an issue at `https://github.com/Yatsuiii/counterfoil-samples/issues`.
