# Trident Protect: protecting and replicating the VMs

Nothing in this folder is applied. These are the objects that make the failover cluster useful for VMs.
`vm-workloads` stands for one VM namespace; repeat per namespace.

| File | Applied on | Purpose |
|---|---|---|
| `appvault.yaml` | both clusters | Where Trident Protect keeps application metadata and backups (an ONTAP S3 bucket) |
| `application.yaml` | primary | Declares the namespace as one protected application |
| `schedule-replication.yaml` | primary | Takes the snapshots that replication ships |
| `appmirrorrelationship.yaml` | failover | SnapMirror replication of the app from primary to failover |

## Prerequisites

Before anything in this folder is applied:

1. **Trident Protect installed on both clusters.** Argo CD installs it from NetApp's Helm chart
   ([argocd-apps/trident-protect-appset.yaml](../../argocd-apps/trident-protect-appset.yaml)), after the
   `trident-protect-prereqs` policy creates the `trident-protect` namespace and the
   `trident-protect-controller-manager` service account
   ([policies/manifests/trident-protect-prereqs/prereqs.yaml](../../policies/manifests/trident-protect-prereqs/prereqs.yaml)).
   Trident itself (the CSI driver) is installed by policy and must be healthy first.
2. **ONTAP peering.** The two ONTAP clusters and SVMs are peered (SnapMirror), and each cluster's
   storage class points at its own peered SVM.
3. **An S3 bucket for the vault**, on the ONTAP S3 service, plus its credentials as a secret named
   `appvault-s3` in the `trident-protect` namespace on both clusters, with keys `accessKeyID` and
   `secretAccessKey`. The bucket name and endpoint go in `appvault.yaml`; the secret itself is created
   by hand — it is not in git.
4. **The protected namespace exists** on both clusters — `vm-workloads` comes from
   [policies/manifests/vm-namespaces/vm-workloads.yaml](../../policies/manifests/vm-namespaces/vm-workloads.yaml).
5. **The `ontap-nas` StorageClass** exists on the failover cluster (it comes from
   [policies/manifests/trident-config/storageclass.yaml](../../policies/manifests/trident-config/storageclass.yaml));
   the mirror relationship restores volumes onto it.

## Walkthrough

Fill in every `CHANGEME` first: the bucket name and S3 endpoint in `appvault.yaml`, and the snapshot
interval in both recurrence rules (see "RPO" below). Then apply in this order:

1. **AppVault, both clusters.** `oc apply -f appvault.yaml` on the primary and on the failover cluster,
   after the `appvault-s3` secret exists. Check it: `oc get appvault -n trident-protect`.
2. **Application, primary only.** `oc apply -f application.yaml`. Check it:
   `oc get application -n vm-workloads`.
3. **Schedule, primary only.** `oc apply -f schedule-replication.yaml`. It takes a snapshot every 15
   minutes and keeps the last 2 (`snapshotRetention: "2"`); `backupRetention: "0"` means no backups are
   kept — snapshots only, for replication. Check it: `oc get schedule -n vm-workloads`.
4. **Mirror relationship, failover only.** Read the Application's UID from the primary first:
   `oc get application.protect.trident.netapp.io -n vm-workloads -o jsonpath='{.items[0].metadata.uid}'`,
   put it in `appmirrorrelationship.yaml` as `sourceApplicationUID`, then apply it on the failover
   cluster. Check it: `oc get appmirrorrelationship -n vm-workloads` — the relationship should reach
   `Established` once the first sync completes.

Repeat steps 2–4 per namespace, with that namespace's own Application, Schedule, and mirror relationship.

## Fail over

On the failover cluster, edit the mirror relationship and set `spec.desiredState: Promoted`. Trident Protect
restores the application from the replicated snapshots; confirm the relationship reports `Promoted` before
relying on the restored VMs.

## Fail back

Reverse the relationship: delete it, recreate it with source and destination swapped, let it sync, then
promote on the original primary. The UID in the recreated relationship is the failover cluster's Application
UID this time — read it the same way, from the cluster that is now the source.

## Notes

- **RPO.** The 15-minute interval is the agreed recovery point objective, and it appears twice: the
  Schedule's recurrence rule and the mirror relationship's recurrence rule. Keep them in step — changing
  one without the other leaves snapshots and replication on different cadences.
- **`sourceApplicationUID` is a runtime value.** It changes whenever the Application is recreated,
  including after a cluster rebuild, so this one field has to be updated by hand or by an AAP job.
