# Changelog

All notable changes to the **rhacs-backup** Helm chart are documented in this file.

---

## [1.0.9] - 2026-12-22

### Fixed

- Append port 443 when rox_endpoint has no port, which current roxctl requires

---

## [1.0.8] - 2026-12-22

### Added

- Optional container securityContext and optional CA volume for TLS verification
- CronJob concurrency policy, deadlines, history limits, and backoff limit

### Changed

- Backup job fails on error, writes postgres_db_<timestamp>.sql.zip and secrets/<timestamp>/, and deletes only those new files
- CronJob image is taken from values; the default image is a pinned UBI9 digest

### Fixed

- PersistentVolume renders storageClassName from pv.storageClass

---

## [1.0.7] - 2026-06-11

### Changed

- enabled guards use tpl.isEnabled; bump tpl to ~1.0.31; CHANGELOG.md

---

## [1.0.6] - 2026-03-30

### Changed

- Add Chart.lock for reproducible installs, refresh resolved dependencies, maintainer email

---

## Earlier releases

See `Chart.yaml` `artifacthub.io/changes` for history before CHANGELOG.md was introduced.

[1.0.9]: https://github.com/tjungbauer/helm-charts/compare/rhacs-backup-1.0.8...rhacs-backup-1.0.9
[1.0.8]: https://github.com/tjungbauer/helm-charts/compare/rhacs-backup-1.0.7...rhacs-backup-1.0.8
[1.0.7]: https://github.com/tjungbauer/helm-charts/compare/rhacs-backup-1.0.6...rhacs-backup-1.0.7
[1.0.6]: https://github.com/tjungbauer/helm-charts/tree/rhacs-backup-1.0.6/charts/rhacs-backup
