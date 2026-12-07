# Haiti Radio — station catalogue

Verified station catalogue for **Haiti Radio – FM Mob** (AppSavvy),
iOS + Android.

- `stations.json` — every stream verified live with ffprobe + strict
  TLS from the fleet QA box on 2026-12-07; per-URL bitrates are
  measured, never estimated. 158 stations in Haitian Creole, French,
  English and Spanish, grouped by department.
- Schema mirrors the fleet's other `<country>-radio-stations` repos.
- The app refreshes from this file at runtime (bundled snapshot →
  last-good cache → remote), so catalogue fixes land without an app
  release. Dead streams are pruned by the weekly catalogue cycle; a
  station is only ever deactivated, never deleted.
