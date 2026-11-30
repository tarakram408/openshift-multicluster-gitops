# Hub backup and restore

`hub-a` is the active hub and `hub-b` the passive one. Both run the RHACM `cluster-backup` component (OADP) with the
same backup location (`dpa.yaml`): one S3 bucket at the standby site, so the backups survive the loss of the main site.

| File | Hub | What |
|---|---|---|
| `hub/backup/dpa.yaml` | both | Backup storage location (bucket, endpoint, CA) |
| `hubs/hub-a/backup-schedule.yaml` | hub-a | Backups every 2 hours, kept 5 days |
| `hubs/hub-b/restore.yaml` | hub-b | Passive restore every 10 minutes: credentials and resources, not the managed clusters |

## S3 requirements (ONTAP S3 or any S3 service)

- **One bucket for the backups** (both hubs) and, with Observability, **one bucket per hub for metrics**. A bucket
  user with GetObject, PutObject, DeleteObject, ListBucket, GetBucketLocation, ListBucketMultipartUploads and
  ListMultipartUploadParts. Versioning and object locking off.
- **Network path.** With ONTAP S3 on the storage subnet, pods reach the LIFs only with common feature 16
  (`routing-via-host`); a routed path is asymmetric because the SVM default-routes out of its management network.
- **The server certificate needs a Subject Alternative Name.** Velero and Thanos (Go) ignore the Common Name. ONTAP's
  default S3 certificate has only a CN, so reissue it with `-dns-name <fqdn>` and sign it with the SVM's own root CA.
  Check: `openssl s_client -connect <fqdn>:443 | openssl x509 -noout -ext subjectAltName`.
- **Clients trust the CA of the server they talk to.** Every ONTAP SVM generates its own root CA named
  `SVM_SYSMGR_CA`, so a CA from the wrong SVM fails with `x509: certificate signed by unknown authority`. The same error
  appears when a client is sent to the wrong endpoint, so check its bucket and endpoint before its CA.
- **ONTAP rejects the AWS SDK's default checksum header** (`x-amz-content-sha256 must be UNSIGNED-PAYLOAD`, HTTP 400).
  `dpa.yaml` sets `AWS_REQUEST_CHECKSUM_CALCULATION` and `AWS_RESPONSE_CHECKSUM_VALIDATION` to `when_required` on the
  Velero pod, and `checksumAlgorithm: ""`.
- **`caCert` in `dpa.yaml` is required** when the endpoint is signed by a private CA: without it the
  BackupStorageLocation goes Unavailable and every backup ends FailedValidation.

## What the passive restore must not bring over

The passive Restore excludes `applications.argoproj.io`, `applicationsets.argoproj.io` and `appprojects.argoproj.io`.
Without that, `hub-a`'s Argo CD Applications (including `root` and `hub-config`) land on `hub-b`, which then syncs
`hub-a`'s hub configuration: its storage address, its BackupSchedule (a collision in the shared bucket) and the
production apps. Use ACM's `Restore`, not the OADP console's "Create Restore" (no ACM logic, no exclusions).

The observability operator labels `thanos-object-storage` for backup by itself, so `hub-b`'s passive restore brings
`hub-a`'s copy, pointing `hub-b`'s Thanos at `hub-a`'s bucket (two compactors on one bucket). On `hub-b`, create its
own `thanos-object-storage` (own bucket, endpoint and keys) without velero labels, and check it after restores.

Secrets created by hand on `hub-a` reach `hub-b` through the credentials backup when they carry the label
`cluster.open-cluster-management.io/backup` (existing secrets on `hub-b` are not overwritten):

```
oc -n policies label secret htpasswd ldap-bind cluster.open-cluster-management.io/backup=""
oc -n policies get secret -o name | grep -E 'ontap-credentials|vcenter-credentials|shift-credentials' | xargs -r -I{} oc -n policies label {} cluster.open-cluster-management.io/backup=""
oc -n cluster-install-secrets label secret --all cluster.open-cluster-management.io/backup=""
```

## Checks

On `hub-a`:

```
oc get backupstoragelocation -n open-cluster-management-backup                 # Available
oc get backupschedule -n open-cluster-management-backup -o jsonpath='{.items[0].status.phase}{"\n"}'   # Enabled
oc get policy -n local-cluster | grep backup                                   # Compliant
```

On `hub-b`, after any restore:

```
oc get applications.argoproj.io -n openshift-gitops -o custom-columns=NAME:.metadata.name,PATH:.spec.source.path
#   only root (argocd-apps-hub-b), hub-config (hubs/hub-b), common-config
oc get applicationsets.argoproj.io -n openshift-gitops          # none
oc get backupschedule -n open-cluster-management-backup         # none on hub-b
oc get restore.velero.io -n open-cluster-management-backup -o custom-columns=NAME:.metadata.name,EXCL:.spec.excludedResources
oc get secret thanos-object-storage -n open-cluster-management-observability \
  -o jsonpath='{.data.thanos\.yaml}' | base64 -d | grep -E "bucket|endpoint"    # hub-b's own bucket
```

`hub-a`'s production policies, placements and policy sets in `policies` on `hub-b` are expected (restored hub
resources; their placements select no cluster while managed clusters are skipped). Do not delete them.

## Failover (main site lost)

1. Confirm `hub-a` is down and stays down. Two active hubs fight over the same clusters.
2. In git: in `hubs/hub-b/restore.yaml` set `veleroManagedClustersBackupName: latest`; in
   `argocd-apps-hub-b/kustomization.yaml` uncomment `policies.yaml`, `trident-protect-appset.yaml`, `workloads-appset.yaml`. Push.
3. On `hub-b`: `oc get managedcluster` until `ocp-a` and `ocp-b` are `Available` (`useManagedServiceAccount` lets them reconnect).
4. Copy `hubs/hub-a/backup-schedule.yaml` to `hubs/hub-b/` and list it, so `hub-b` becomes the backup source.
5. Copy the `cnv-mtv-integrations` patch from `hubs/hub-a/kustomization.yaml` into `hubs/hub-b/kustomization.yaml`
   (MTV on the hub for VM migrations; the `mtv-hub-*` policies come with `policies.yaml`).
6. Enable `clusters.yaml` only after a DR test has shown the restored install records do not trigger a reinstall.

## Failback

Remove the schedule from `hubs/hub-b/`, set `hubs/hub-b/restore.yaml` back to passive (`skip`) only after `hub-a`
holds the clusters again, and check that `hub-a`'s schedule does not report `BackupCollision`.
