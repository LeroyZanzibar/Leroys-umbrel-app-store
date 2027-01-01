# Leroy's Umbrel App Store

Community packages maintained by [LeroyZanzibar](https://github.com/LeroyZanzibar).
This is an independent community store, not an official Umbrel app-store endorsement.

## Add this store

1. Open **App Store** on your Umbrel.
2. Open **⋯ → Community App Stores**.
3. Add `https://github.com/LeroyZanzibar/Leroys-umbrel-app-store`.
4. Open **Leroy's App Store**, choose **SAM** or **Sol Diagnostics**, and install.

## SAM · System Advisor Model

[Browser desktop and source](https://github.com/LeroyZanzibar/sam-umbrel) · port **32178**.
The first launch downloads SAM directly from NLR. Keep Umbrel login enabled and
use `sam` plus the generated app password. Complete SAM registration in the desktop.
Only share with trusted users: all connections use the same desktop and files.
Save in **Home → Projects** and back up `data/home`. AMD64 is recommended;
ARM64 uses emulation. This independent community package is not an official NLR release.

## Sol Diagnostics installation

No terminal, GitHub account, or registry credentials are required to pull the public image.
This package opens on port **3090**; the standalone Docker edition defaults to
3080. Check your other custom apps for a 3090 conflict before installing.
This package does not import standalone data.

## Sol Diagnostics

- App ID: `leroys-sol-diagnostics` (keep this stable across updates).
- Package/application version: **2026.12.04.1** ([release notes](https://github.com/LeroyZanzibar/sol-diagnostics/releases/tag/v2026.12.04.1)).
- Source: https://github.com/LeroyZanzibar/sol-diagnostics
- Image: `ghcr.io/leroyzanzibar/sol-diagnostics`
- Browser launch port: **3090** through Umbrel's app proxy (internal server port 3080).
- Username: **admin**.
- Password: use the app password displayed by Umbrel. It is unique to the Umbrel
  installation/app ID, is not committed here, and remains stable across restarts/updates.
- Umbrel's **Require Umbrel login** protection remains enabled by default.
- Persistent data: `${APP_DATA_DIR}/data/storage`, visible as `/data/storage` inside
  the app. The bind mount is `${APP_DATA_DIR}/data:/data`; this deliberately avoids
  Umbrel's legacy rewrite of `/data/storage` in host mount sources.
- Bulk array-model upload is not included.
- No host Docker socket, host network, privileged mode, or extra capabilities.

The first install starts empty. Shared application metadata remains in SQLite;
cumulative performance data uses a separate versioned SQLite database per site
under `/data/storage/performance/`. Source files and saved analysis results/evidence
remain in object storage. Site settings, imported files, reviews, and analyses stay
on your Umbrel. Some map, postal-code, and font requests may use external services.

The package runs the image's Node process as UID/GID 1000 with a read-only container
filesystem, a limited `/tmp`, dropped Linux capabilities, and `no-new-privileges`.
The upstream linter's security-option warning is intentional: that option **reduces**
privileges rather than granting host access.

### Release 2026.12.04.1

- Retain known loss subtotals in mixed summaries, with a **Partial** label and distinct unknown-finding count. Keep all-unknown groups **Unknown** and known zero numeric.
- Align monthly/quarterly/annual summary sorting, filters, totals, and XLSX exports with the displayed known subtotal.
- Pin the verified AMD64/ARM64 index `sha256:88e8a0b7be9c3975f471e856d80bb6ff4016f76ea3ee509ba22aa4aac2cd1d4b` from source `c298ac59521c70d06bbebe4bcc84f46bb253961b`.
- Presentation only: loss calculations, capacity checks, backend, schemas, dependencies, and saved data are unchanged. No reanalysis is required. Back up the complete app data and private credential key before updating.

### Previous release 2026.12.01.1

- Refresh saved ROC status without restarting the map or triggering extra VCOM acquisition.
- Model multiple revenue-meter branches. Store import separately; use export-only data and site-wide Expected Production for Findings, with incomplete coverage labeled.
- Pin the verified AMD64/ARM64 index `sha256:ed806d04b9e55613995f148a25c133a11661faf617b0b012c507f244e3b07d34` from source `f226c3cf98346dc3bd5f4e9a9adb44465278212b`.
- Preserve the existing data mount, credentials, saved analyses, and single-meter behavior. Back up complete data, including the private VCOM key, before updating.

### Previous release 2026.11.29.2

- Keep site bubbles circular on desktop and touch devices while retaining accessible click/touch targets and keyboard focus.
- Show state/province boundaries and place labels above satellite imagery.
- Open with no selected site; load details only after deliberate selection. Rename the visible Map menu and page title to **ROC** without changing stored view identifiers or APIs.
- Pin two-platform index `sha256:94948cf9e4509e8c4bf76be40b69b0ffa77520296a9aeee51992507a48b77647` from source `f2e8118bdb9a6a57f86d1bb0362892aca4cf5b21`.
- No backend, schema or dependency changes. Native monitoring and separate Telegram updates remain independent and unchanged. Back up complete app data, including the private VCOM key, before updating.

### Previous release 2026.11.29.1

- Run VCOM monitoring inside the application server, independent of an open browser or Hermes status-file exports. Use protected app-owned credentials and exact system mappings; unresolved identities are not guessed.
- Preserve site-local hourly daylight checks, bounded fresh evidence, explicit Online/Offline/Unknown/Not monitored states, and confirmed Offline until a valid positive check. Keep actual check, evidence and attempt timestamps distinct.
- Retain the globe/satellite portfolio map, saved capacities/electrical hierarchy and existing menu/theme. The separate Hermes monitoring cron and Telegram updates remain independent and unchanged.
- Pin two-platform index `sha256:a3456fd72a5a053d6a1d46adf4f6cce4a1e9da96d1e0216b86e4b9ef3ec3e0b9` from source `e134fdd211946976bf007b28335d854afcd216ca`; tag CI `46269979611` passed 1,191 tests, native AMD64/ARM64 autonomous acquisition/restart/recreation/recovery checks and complete anonymous image downloads.
- Add five monitoring tables while preserving existing data. Back up complete app data, including the private VCOM key, before updating. No new mount or dependency is needed; publication does not update the installed app or reconcile its credentials/mappings.

### Previous release 2026.11.28.2

The external-feed setup below describes the previous release; native monitoring in 2026.11.29.1 supersedes it.

- Add continuous globe/satellite portfolio mapping, all configured sites and administrative filters, understated labels and independent saved site/model panels.
- Preserve the existing application menu/theme and display saved AC/DC capacities and DC/AC ratio.
- Read external monitoring through a bounded authenticated adapter; preserve actual status/check/evidence/attempt timestamps. Configure a dedicated read-only export-directory mount separately; do not mount credentials or raw acquisition data. Missing monitoring is explicitly unavailable/Unknown.
- Pin the tested two-platform image from source `577249381e01e0aae3227765c9e119435a563491`; tag CI `46225082352` passed 1,173 tests, native AMD64/ARM64 persistence checks and anonymous image downloads.
- No schema migration or dependency changes. Back up complete app data before updating; this store entry does not perform installation or activate a monitoring feed.

### Previous release 2026.11.23.1

- Add **Visuals → Charts** with compact date/metric controls, quick presets,
  inclusive monthly ranges, line/bar/table views and matching-month year comparisons.
- Inspect values using hover, keyboard or touch; preserve zero versus missing,
  partial coverage and source details. Keep different units on appropriate axes.
- Save complete setups in the **My views** dropdown, restoring chart settings
  without switching sites. Saved views persist across restart and recreation.
- Read authoritative monthly snapshots without changing formulas or saved inputs.
  Add only an independent saved-view table; retain source data, settings, analyses
  and reviews. No automatic imports or analysis runs.
- Back up complete app storage, including the private VCOM key, before updating.

### Previous release 2026.11.21.2

- Add an optional **Unpaid energy** utility input with exact saved precision.
  Production totals include whichever on-peak, off-peak and unpaid values are
  present; an unpaid-only month is valid and an empty month stays blank.
- Show twelve read-only monthly metrics in **Performance data → Projections →
  Monthly comparison**: specific yields, performance ratios, production,
  insolation and revenue comparisons, IAPR and IAR.
- Display specific yields to two decimals and percentages to the nearest whole
  percentage point, preserving exact inputs and underlying calculated values.
- Add a nullable storage column without inventing historical unpaid values.
  Preserve source data, settings, saved analyses and review history. Unpaid
  production does not create revenue or automatically rerun analysis.
- Back up complete app storage, including the private VCOM key, before updating.

### Previous release 2026.11.21.1

- Save monthly utility production, revenue, energy used and invoice cost with
  explicit Edit / Save / Cancel. Preserve entered precision; round display only.
- Maintain twelve calendar-month projection baselines and operations/degradation
  settings, with impact preview and a continuous 300-month projection schedule.
- Prorate the first partial month and weight production/revenue degradation at
  exact anniversaries. Insolation does not degrade; missing rates stay blank.
- Compare revision-pinned monthly Expected Production and Actual insolation;
  committed imports/corrections refresh the comparisons without an outage rerun.
- Add monthly storage tables while preserving saved actuals, source measurements,
  analyses and review history. No automatic import, analysis or review reset.
- Back up complete app storage, including the private VCOM key, before updating.

### Previous release 2026.11.20.1

- Focus new analyses on site, partial-site and inverter outages. Remove site/
  inverter underperformance calculations, their visual filters and the recurring
  inverter-underperformance section; retain telemetry/data-quality findings.
- Use supplied timestamped Expected Production as the outage-loss reference.
  Missing estimates stay unknown; genuine measured zero remains zero.
- Delete an individual analysis with confirmation in **Manage analyses**, without
  deleting source data, settings, other analyses or retained review evidence.
- Shorten the Findings Method explanation. Rerun an existing analysis explicitly
  to use the new method; this update does not rewrite saved analyses or reset
  analyst reviews automatically.
- Back up complete app storage, including the private VCOM key, before updating.

### Previous release 2026.11.19.4

- Fix VCOM historical downloads rejected with HTTP400 by sending whole-second
  UTC date parameters while preserving the exact requested instants.
- Preserve immutable saved plans, request IDs/hashes, completed responses,
  timezone boundaries, normalization and explicit preview/Apply.
- Keep credentials, mappings and retained data unchanged. No schema, dependency,
  scheduler or analysis changes; no automatic failed-download retry or import.
- Back up complete app storage, including the private VCOM key, before updating.

### Previous release 2026.11.19.3

- Fix **Download range** silently doing nothing on ordinary HTTP connections,
  including Umbrel's local-network URL, with secure compatible request IDs.
- Show a visible error if a request ID cannot be created before submission.
- Preserve exact-request verification, duplicate-action guards, explicit preview/
  Apply and existing data. No schema, dependency, provider or analysis changes.
- Back up complete app storage, including the private VCOM key, before updating.

### Previous release 2026.11.19.2

- Exclude individual VCOM fields; saved exclusions prevent new imports of those
  fields while preserving existing readings.
- Destination suggestions use the CSV equipment matcher and display confidence
  levels without overwriting saved or manual choices.
- Connection testing shows immediate progress and clear status through saved-state
  verification. Saved API key, username and password fields show safe fixed dots.
- Explicit preview/Apply, overlap approval, CSV imports and retained history remain
  unchanged. No SQL migration, scheduler or automatic analysis is introduced.
- Back up complete app storage, including the private VCOM key, before updating.

### Previous release 2026.11.19.1

- Manual VCOM imports share the **Data / API setup / Field mapping / Activity**
  workspace with existing CSV uploads. Save the connection and explicit mappings,
  select dates, download, review the preview, then explicitly **Apply**.
- Credentials stay encrypted on the server. Submitted downloads continue without
  an open browser, resume after restart, and retain provider quota/reset waits.
- Exact receipt recovery lets the next download proceed after a successful Apply
  whose shared status write failed, without applying data twice.
- Export all applied canonical data to a revision-pinned CSV. Existing omission,
  blank-correction, saved-analysis and review-history protections remain intact.
- No scheduled imports or automatic analysis. The one-calendar-year limit applies
  to each requested download, not to retained history.
- Backups must retain `manual-vcom-master.key` with the rest of app storage once
  the key has been created. Missing or mismatched keys fail closed.

### Previous release 2026.11.16.1

- CSV and JSON API imports accumulate performance data per site, with a preview
  and explicit approval before applying overlaps.
- Corrections replace only supplied matching timestamp/channel values. Omitted
  timestamps and channels remain intact, even inside the incoming date range;
  blank CSV cells and JSON `null` do not clear existing values.
- Saved analyses, pinned input revisions, evidence, and review history are retained.
  **Manage Analyses** selects current or historical results without rerunning or
  deleting them.
- **Performance issues** is now **Findings** under **Analysis**. Imports and
  **Manage Analyses** are under **Data management**.
- Findings, Summaries, Timeline, and supported exports share data-freshness filters.
  Results distinguish **Current data**, **Based on older data**, and **Freshness
  unknown** when legacy provenance or comparison inputs are insufficient. Unknown
  findings remain in **All items**, not **Current data only**.
- Failed or canceled reruns preserve the previous published result. After a failed
  first attempt, **Run analysis** uses current data and the current equipment model;
  **Retry analysis** uses that attempt's original saved inputs.

## Updates

Releases are deliberate, not automatic deployments of arbitrary source commits:

1. Test a new source version in the application repository.
2. Publish its versioned image for both `linux/amd64` and `linux/arm64`.
3. Verify anonymous pull access and successful container smoke tests.
4. Update this app's `docker-compose.yml` to the new tag **and multiarchitecture
   index digest**; update `version`, `releaseNotes`, and the versioned icon URL in
   `umbrel-app.yml`.
5. Push the reviewed store change to `main` and verify **Validate Umbrel packages**.
6. Refresh/check the community store on Umbrel and, after a complete backup,
   install the offered update.

Publishing this store entry does not install an update or migrate data on your
device. Back up all app storage before performing the actual update or migration.

The store workflow uses a pinned copy of Umbrel's official package linter, checks
image digests and public multiarchitecture availability, and compares launch ports
against that official-store snapshot. Refresh the pinned reference periodically.

### Existing data and migration

If a site has a retained legacy CSV but no cumulative performance-data revision,
open **Data management → Performance data**, review the migration preview, and
explicitly apply it before uploading unrelated cumulative data. This migration
retains the original CSV/import record, saved analyses, evidence, and reviews;
it does not silently replace the retained source.

Invalid or ambiguous legacy input may need correction before migration can
complete. Source files already deleted by an older version cannot be reconstructed
by this update. Legacy analyses without sufficient provenance remain **Freshness
unknown**, rather than being treated as current.

### Backup and rollback

Before the actual app update or migration, stop the app and back up **the entire
`${APP_DATA_DIR}/data/storage` directory together**: the shared application SQLite
database, every per-site database under `performance/`, their required SQLite state
files, all object files (including retained sources, results, and evidence), and
`manual-vcom-master.key` for encrypted VCOM credentials. Preserve that key; do not
regenerate it or move the databases without it.
Alternatively, use a verified Umbrel backup that includes all of this app storage.
Verify that the backup can be restored, and keep the previous image digest and manifest.
Do not run the source repository's standalone Compose backup/restore scripts against
an Umbrel-managed installation: they address a different Compose project and volume.

Schema migrations run at startup; legacy CSV migration still requires the explicit
preview/apply above. Reverting only the image after a schema change may not be safe;
restore a matching pre-update data backup as well. Never delete app data as an update
workaround. Use one application instance per storage directory. Retained revisions
and evidence consume disk; this release adds no automatic retention cleanup.

## Verification boundary

GitHub checks verify application tests, container startup/persistence, and package
metadata/image availability. They do not replace a real Umbrel install and upgrade
check. Confirm launch/login, one real import/analysis, restart persistence, and a
subsequent version upgrade on the target device before relying on this for production.
For 2026.11.16.1, also verify retained-CSV migration and full-data restoration on the
target device; publishing this listing is not evidence of a tested live upgrade,
migration, or restore.
