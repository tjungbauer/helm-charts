# Changelog

All notable changes to the **etcd-backup** Helm chart are documented in this file.

---

## [Unreleased]

### Added

- (nothing yet)

### Changed

- (nothing yet)

### Fixed

- (nothing yet)

---

## [1.0.17] - 2026-12-22

### Changed

- Remove hardcoded openshift.io/prometheus-rule-evaluation-scope from PrometheusRule

### Fixed

- When cronjob.clusterName is empty, use the console URL cluster name again and fall back to infrastructureName only if that URL cannot be read

---

## [1.0.16] - 2026-12-15

### Added

- Key-pruner skipped-key reporting, optional failOnMaxSkipped, optional PrometheusRule alerts

### Changed

- Run cluster-backup.sh via chroot instead of oc debug, fail the Job on backup errors, drop pod RBAC, safer defaults, pin ose-cli-rhel9:v4.20, scheduling/docs polish

### Fixed

- Key-pruner fails on errors, only patches secrets pending deletion longer than retention, Role get/list/patch, RoleBinding uses rolename

---

## [1.0.14] - 2026-06-10

### Changed

- POD_ManualBackupCheck.yaml pins ose-cli to v4.15, imagePullPolicy, and automountServiceAccountToken false

---

## [1.0.13] - 2026-06-07

### Added

- CHANGELOG.md for release notes

### Changed

- enabled, namespace, pv, pvc, and key-pruner guards use tpl.isEnabled

### Fixed

- POD_ManualBackupCheck.yaml defines CPU, memory, and ephemeral-storage requests

---

## [1.0.12] - 2026-03-30

### Changed

- Document why privileged SCC and control-plane access are required for etcd backup.

---

## [1.0.11] - 2026-03-30

### Changed

- Added `Chart.lock` for reproducible installs and refreshed resolved dependencies.
- Updated maintainer email in `Chart.yaml`.

---

## [1.0.0] - 2023-09-25

### Added

- Initial chart: etcd backup CronJob with PVC storage.
- Key-pruner CronJob for old encryption-config secrets in `openshift-kube-apiserver`.
- **`tpl`** subchart dependency.

---

[1.0.17]: https://github.com/tjungbauer/helm-charts/compare/etcd-backup-1.0.16...etcd-backup-1.0.17
[1.0.16]: https://github.com/tjungbauer/helm-charts/compare/etcd-backup-1.0.14...etcd-backup-1.0.16
[1.0.14]: https://github.com/tjungbauer/helm-charts/compare/etcd-backup-1.0.13...etcd-backup-1.0.14
[1.0.13]: https://github.com/tjungbauer/helm-charts/compare/etcd-backup-1.0.12...etcd-backup-1.0.13
[1.0.12]: https://github.com/tjungbauer/helm-charts/compare/etcd-backup-1.0.11...etcd-backup-1.0.12
[1.0.11]: https://github.com/tjungbauer/helm-charts/compare/etcd-backup-1.0.0...etcd-backup-1.0.11
[1.0.0]: https://github.com/tjungbauer/helm-charts/tree/etcd-backup-1.0.0/charts/etcd-backup
