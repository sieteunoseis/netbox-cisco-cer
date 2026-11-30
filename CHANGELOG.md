# Changelog

## [0.3.1] - 2026-11-30

### Fixed
- Site tab: the **Open CER Admin** button sits on its own line under the ERLs title instead of crowding it.

## [0.3.0] - 2026-11-20

### Added
- **ERLs without a site** card on CER Import / Sync. Unmatched ERLs are grouped by name prefix, with a **Create site** button that opens NetBox's Add Site form prefilled with the prefix and CER's address.
- **Re-match sites** button: assigns Sites to site-less ERLs using the import's rules, without uploading the export again.
- `erl_site_map` setting maps an ERL name prefix to a Site name or slug (e.g. `{"POB1": "POB"}`).
- **Create site** button on the ERL page when the ERL has no site.
- Site matching also accepts the Site slug.

### Fixed
- The dry run / saved badge on import results sits on its own line above the title.

## [0.2.0] - 2026-11-17

### Added
- **CER Import / Sync** page (dry run by default). Upload CER's own ERL export CSV unchanged:
  - National E911 ERLs import as Migrated, Conventional ones as In CER, and the `Default` ERL is skipped.
  - ERLs are matched by name, so re-importing updates them in place.
  - Each ERL gets a "last seen in export" date. The results list ERLs of the same type that are missing from the newer export.
- **ELIN Pool** (entered by hand), used to suggest the next available ELIN.
- New ERLs are matched to a Site by name prefix, then by unique street address.
- ERLs can exist without a site (filter: Has site = No).
- The ERL form shows the next available ELIN from the pool and rejects duplicate ELINs.
- New ERL fields: ALI comments, ERL type, last seen in export.
- CER Class/Type of Service codes (NENA) are mapped to CER's display names.
- ELIN API: `/api/plugins/cisco-cer/elins/`.
- "Open CER Admin" link (from `cer_host`) on the Site tab and the import page.

### Changed
- Deleting a Site keeps its ERLs, which become "no site", instead of deleting them.

## [0.1.0] - 2026-11-16

### Added
- ERL model tied to NetBox Sites, with ELIN, route pattern, ALI address fields and status.
- "Cisco CER" Site tab:
  - shows linked ERLs and their status in CER;
  - pushes or updates ERLs in CER;
  - opens a new-ERL form prefilled from the site address;
  - searches CER to link existing Conventional ERLs.
- ERL list, detail, edit, CSV import and REST API.
- Address lookup for Sites without an address (US Census geocoder and OpenStreetMap Nominatim). Picking a result saves the address and coordinates on the Site.
- "Link all address matches" button, to link several floor ERLs at once.
- Onsite alerts per ERL. A `default_onsite_alerts` setting attaches IDs (e.g. `PublicSafety`) to every pushed ERL.
- Off-Premises ERL status, for records only; pushing is disabled for it.
- `tab_weight` setting controls where the Site tab appears among other plugin tabs (default 9008).
- New ERLs always start as Planned; pushing or linking sets In CER.
- Pushing no longer requires an ELIN. An ELIN or onsite alerts added in the CER web page are kept when updating from NetBox.

### Fixed
- Route patterns are read from CER's XML export, because the JSON API drops the last character (`#911` comes back as `#91`).
