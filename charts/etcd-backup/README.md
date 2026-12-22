

# etcd-backup

  [![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/openshift-bootstraps)](https://artifacthub.io/packages/search?repo=openshift-bootstraps)
  [![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
  [![Lint and Test Charts](https://github.com/tjungbauer/helm-charts/actions/workflows/lint_and_test_charts.yml/badge.svg)](https://github.com/tjungbauer/helm-charts/actions/workflows/lint_and_test_charts.yml)
  [![Release Charts](https://github.com/tjungbauer/helm-charts/actions/workflows/release.yml/badge.svg)](https://github.com/tjungbauer/helm-charts/actions/workflows/release.yml)

  ![Version: 1.0.17](https://img.shields.io/badge/Version-1.0.17-informational?style=flat-square)

 

  ## Description

  Create a CronJob that performs ETCD Backup and stores the backup to a PV.

This Helm Chart can be used to create a backup of ETCD. In addition, a key-pruner Cronjob can be enabled that will cleanup old secrets.
It will execute a CronJob on one of the control planes in order to dump ETCD and store it to a PV.

**WARNING**: In order to create this backup, the CronJob must run a **privileged** pod on a **control-plane** node.

**CAUTION**: The backup contains two files: the etcd DB and a tar.gz. If etcd is encrypted, then the tar.gz will contain the keys to decrypt the DB. It is up to the storage team to be sure that the access to the share is secure.
(Maybe in the future I can extend the Chart ... or just create a pull request :) )

## Why privileged access and control-plane placement are required

OpenShift etcd backups are taken **on the control plane**, not from an ordinary application pod. The chart schedules work on a control-plane node and runs `/usr/local/bin/cluster-backup.sh` in the host context via `chroot /host`.

That workflow requires capabilities a restricted pod cannot have:

1. **Control-plane scheduling** — the CronJob uses `nodeSelector: node-role.kubernetes.io/control-plane` so the backup logic runs where etcd and the backup script live.
2. **Host access** — the pod uses `hostNetwork`, `hostPID`, `hostIPC`, a hostPath mount of `/`, and `securityContext.privileged: true`, the same host access `oc debug node` uses.
3. **Host script execution** — the container runs `chroot /host /usr/local/bin/cluster-backup.sh ...` directly, so no extra debug pod is needed.
4. **OpenShift SCC** — item 5 below binds the ServiceAccount to `system:openshift:scc:privileged`. Without that SCC binding, the scheduler rejects the pod or the backup script cannot access the host paths it needs.

This is **not optional hardening debt**: a non-privileged, worker-node-only design cannot perform the supported control-plane etcd backup path. Treat the backup namespace, ServiceAccount, PVC, and privileged binding as highly sensitive infrastructure.

The following objects/settings will be created:

1. Namespace: where will the cronjob be scheduled. (Default etcd-backup)
2. ClusterRole: get/list nodes and namespaces; get `infrastructures.config.openshift.io` (fallback folder name when the console URL cannot be read).
3. ServiceAccount: The ServiceAccount the CronJob will use (Default etcd-backup).
4. ClusterRoleBinding: A binding that binds the ServiceAccount to the ClusterRole.
5. ClusterRoleBinding-Privileged: A binding that binds the ServiceAccount to the SCC `system:openshift:scc:privileged` (required for control-plane host access as described above).
6. PersistentVolumeClaim: The Claim to the Storage where the backup will be stored.
7. Optional: PersistentVolume: A dedicated PV, used by the PVC. This is optional and might be automatically created, depending on the StorageClass.
8. CronJob: The actual CronJob runs the host backup script on a control-plane node.
9. Optional: key-pruner CronJob + Role/RoleBinding (and optional PrometheusRule) to clear stuck encryption-config finalizers.

## CronJob Workflow

The CronJob will perform the following:

1. It runs **on one of the Control Planes**.
2. Via `chroot /host`, it executes **/usr/local/bin/cluster-backup.sh** and stores the backup in a run-specific directory below **/home/core/backup**.
3. Then a target folder is created (mode `700`). The name is `cronjob.clusterName` when set. Otherwise it is the cluster name taken from the console URL, which is the directory name used before 1.0.16. `Infrastructure.status.infrastructureName` is used only when that URL cannot be read. That value includes a suffix, so it starts a new directory and retention no longer removes files from the previous one. Set `cronjob.clusterName` to the existing folder name before upgrading a cluster that already has backups.
4. The backup files are moved from the run-specific directory below /host/home/core/backup to the target folder.
5. The uncompressed `snapshot_*.db` is gzip'd. `static_kuberesources_*.tar.gz` is already compressed by the upstream script.
6. Finally, backup files older than **retention** (default 30 days) are removed from the PVC target folder **and** from `/home/core/backup` on the Control Plane (including leftover failed runs).

The Job fails if the backup, snapshot verification, move, or compression fails. If moving files to the PVC fails, they stay on the Control Plane.

## Key-pruner

When enabled, the key-pruner only removes finalizers from `encryption-config-*` secrets in `openshift-kube-apiserver` that already have a `deletionTimestamp` older than `retention` days. Active keys are never patched. Listing of skipped keys is informational; set `failOnMaxSkipped: true` if you want the Job to fail when too many secrets are still pending deletion but younger than retention.

The key-pruner image must provide `oc` and `jq` (default: pinned `ose-cli`). It does not need control-plane placement.

## Dependencies

This chart has the following dependencies:

| Repository | Name | Version |
|------------|------|---------|
| https://charts.stderr.at/ | tpl | ~1.0.31 |

This chart has no dependencies on other charts.

It is best used with a full GitOps approach such as Argo CD does. For example, https://github.com/tjungbauer/openshift-clusterconfig-gitops (folder clusters/all/etcd-backup)

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| tjungbauer | <dev@stdin.at> | <https://blog.stderr.at/> |

## Sources
Source:
* <https://github.com/tjungbauer/helm-charts>
* <https://charts.stderr.at/>
* <https://github.com/tjungbauer/openshift-clusterconfig-gitops>

Source code: https://github.com/tjungbauer/helm-charts/tree/main/charts/etcd-backup

## Parameters

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| additionalAnnotations | object | {} | Additional annotations on chart resources (merged with Argo CD sync metadata) |
| additionalLabels | object | {} | Additional labels on chart resources |
| backup_storage_size | string | `"100Gi"` |  |
| clusterrolebindingPrivileged_name | string | etcd-backup-scc-privileged | Name of the PRIVILEGED cluster role binding |
| clusterrolebinding_name | string | etcd-backup | Name of the cluster role binding |
| clusterrolename | string | cluster-etcd-backup | Name of the cluster role |
| cronjob.activeDeadlineSeconds | int | 3600 | Seconds before the Job pod is terminated (large etcd DBs need more than a few minutes) |
| cronjob.clusterName | string | "" | Folder name under mountpath. Set this to pin the directory across upgrades. When empty, the CronJob uses the cluster name from the console URL (the name used before 1.0.16). Infrastructure.status.infrastructureName is only a fallback. That name has a suffix, so it creates a new directory and retention no longer deletes the previous one. |
| cronjob.image | string | registry.redhat.io/openshift4/ose-cli-rhel9:v4.20 | Image to use for the CronJob (pin a tag for reproducible runs) |
| cronjob.mountpath | string | /etcd-backup | mount point inside the cronjob pod |
| cronjob.name | string | etcd-backup | Name of the CronJob |
| cronjob.resources | object | {} | Pod resources for the backup container (tpl.resources) |
| cronjob.retention | int | 30 | Retention period for backup files on the PVC and under /home/core/backup on the node (in days). Aged files under the host backup root are deleted as well (including leftover failed runs). |
| cronjob.schedule | string | 0 */4 * * * | Schedule of the Cronjob, for example: Every 4 hours |
| cronjob.startingDeadlineSeconds | int | 200 | startingDeadlineSeconds for the CronJob |
| cronjobKeyPruner.activeDeadlineSeconds | int | 600 | Seconds before the key-pruner Job pod is terminated |
| cronjobKeyPruner.alerting.enabled | bool | false | Create a PrometheusRule for the key-pruner CronJob |
| cronjobKeyPruner.alerting.noSuccessHours | int | 24 | Hours without a successful run before the alert fires |
| cronjobKeyPruner.clusterrolebinding_name | string | key-pruner | Name of the RoleBinding in openshift-kube-apiserver |
| cronjobKeyPruner.enabled | bool | false | Enable Key Pruner CronJob. |
| cronjobKeyPruner.failOnMaxSkipped | bool | false | Fail the Job when pending-young secrets exceed maxSkipped (default: warn only; active keys are always "skipped") |
| cronjobKeyPruner.image | string | registry.redhat.io/openshift4/ose-cli-rhel9:v4.20 | Image for the key-pruner (needs oc + jq). Override if your ose-cli tag has no jq. |
| cronjobKeyPruner.maxSkipped | int | 50 | When failOnMaxSkipped is true, fail if more than this many secrets are still pending deletion but younger than retention |
| cronjobKeyPruner.name | string | key-pruner | Name of the CronJob |
| cronjobKeyPruner.nodeSelector | object | {} | Optional nodeSelector (tpl.nodeSelector). Key-pruner only needs API access; leave empty for any node. |
| cronjobKeyPruner.resources | object | {} | Pod resources for the key-pruner container (tpl.resources) |
| cronjobKeyPruner.retention | int | 30 | Days an encryption-config secret must be pending deletion before its finalizer is removed |
| cronjobKeyPruner.schedule | string | 55 */6 * * * | Schedule of the Cronjob, for example: Every 6 hours at minute 55 |
| cronjobKeyPruner.serviceAccount | string | key-pruner | ServiceAccount for the key-pruner CronJob |
| cronjobKeyPruner.tolerations | list | [] | Optional tolerations list (tpl.tolerations.override) |
| enabled | bool | false | Enable ETCD backup. |
| name | string | `"etcd-backup"` |  |
| namespace.create | bool | false | Create the Namespace? |
| namespace.description | string | "Openshift Backup Automation Tool" | Description of the Namespace |
| namespace.displayname | string | "Backup ETCD Automation" | DisplayName of the Namespace |
| namespace.name | string | etcd-backup | Name of the Namespace |
| pv.accessMode | string | ReadWriteOnce | Access mode of the PV |
| pv.enabled | bool | false | Enable PV creation? |
| pv.name | string | etcd-backup | Name of the PV |
| pv.path | string | none | Path of the NFS share for example |
| pv.reclaimPolicy | string | Retain | Reclaim policy |
| pv.server | string | none | Server address of the NFS share for example |
| pv.size | string | 100Gi | Size of the Storage |
| pv.storageClass | string | gp3-csi | StorageClass for the PV (often "" for static NFS PVs) |
| pvc.accessMode | string | ReadWriteOnce | using RWO accessMode, which is usually sufficient |
| pvc.name | string | etcd-backup | Name of the PVC |
| pvc.setVolumeName | bool | false | Set the name of the PV, only required if the PV will be created (see below) |
| pvc.size | string | 100Gi | Size of the Storage |
| pvc.storageClass | string | gp3-csi | StorageClass for the PVC. Leave empty only when binding a pre-provisioned PV. |
| pvc.volumeName | string | etcd-backup | Name of the PV |
| rolename | string | key-pruner | Name of the key-pruner Role in openshift-kube-apiserver |
| serviceAccount | string | etcd-backup | Name of the ServiceAccount for the backup CronJob |
| syncwave | int | 0 | Syncwave for Argo CD (applied via tpl.argocdMetadata on chart resources) |

## Example values

```yaml
---
name: &bu_name etcd-backup
backup_storage_size: &backup_storage_size "100Gi"

enabled: true
clusterrolebinding_name: *bu_name

namespace:
  create: true
  name: *bu_name
  displayname: "Backup ETCD Automation"
  description: "Openshift Backup Automation Tool"
serviceAccount: *bu_name

cronjob:
  name: *bu_name
  schedule: "0 */4 * * *"
  retention: 30
  mountpath: /etcd-backup
  # clusterName: my-cluster   # pin the directory; empty uses the console URL name, then infrastructureName
  activeDeadlineSeconds: 3600
  image: registry.redhat.io/openshift4/ose-cli-rhel9:v4.20

pvc:
  name: *bu_name
  accessMode: "ReadWriteOnce"
  size: *backup_storage_size
  storageClass: "gp3-csi"
  setVolumeName: false
  volumeName: *bu_name

cronjobKeyPruner:
  enabled: false
```

## Installing the Chart

To install the chart with the release name `my-release`:

```console
helm install my-release tjungbauer/<chart-name>>
```

The command deploys the chart on the Kubernetes cluster in the default configuration.

## Uninstalling the Chart

To uninstall/delete the my-release deployment:

```console
helm delete my-release
```

The command removes all the Kubernetes components associated with the chart and deletes the release.

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
