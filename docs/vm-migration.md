# VM migration

Three ways a VM moves onto or between the production clusters, all with the Migration Toolkit for Virtualization (MTV):

| Path | Where MTV runs | Provider and maps | Disks | VM downtime |
|---|---|---|---|---|
| **VMware → OpenShift, cold, NetApp Shift** | primary cluster | `vcenter01`, maps `vcenter01-to-ocp` | Cloned in place on the datastore's SVM (no copy), PVCs on `ontap-nas-vmw-*` | Shut down for the whole run |
| **VMware → OpenShift, warm, VDDK** | primary cluster | `vcenter01-vddk`, maps `vcenter01-vddk-to-ocp` / `vcenter01-vddk-storagemap` | Copied over the network to `ontap-nas` while the VM runs | Minutes, at cutover |
| **Cluster → cluster, cold or live** | active hub | providers `ocp-a`, `ocp-b`, maps `ocp-a-to-ocp-b` / `ocp-b-to-ocp-a` | Copied over the network to `ontap-nas` (cold), or synchronized while running (live) | Cold: the copy; live: none |

![VMware to OpenShift with Shift](images/07-shift.svg)

## What git provides

| Piece | Policy | Folder |
|---|---|---|
| MTV operator and settings | `mtv-operator`, `mtv-config` | `policies/manifests/mtv-operator/`, `mtv-config/` |
| Shift Trident backends + StorageClasses, one per VMware SVM | `shift-backends` | `policies/manifests/shift-backends/` |
| Shift operator (namespace, credentials, PVCs, NetApp bundle, TLS from the service CA) | `shift-operator` | `policies/manifests/shift-operator/` |
| vCenter providers, network and storage maps, VDDK image pull access | `mtv-vmware-source` | `policies/manifests/mtv-vmware-source/` |
| VM networks: one localnet NAD per VMware port group | `vm-networks` | `policies/manifests/vm-networks/` |
| Readable disk names `<vm>-disk-<n>` on every plan | `common-mtv-pvc-naming` (switch 19) | `common/manifests/mtv-pvc-naming/` |
| Hub MTV providers, maps, live migration settings, KubeVirt CA exchange | `mtv-hub-providers`, `mtv-provider-access`, `mtv-hub-maps`, `mtv-hub-settings` | `policies/manifests/mtv-hub-*/`, `mtv-provider-access/` |
| Migration plans | none: by hand, one per wave | `migration/` |

## Prerequisites

Hub secrets in the `policies` namespace (never in git; `read -s` for passwords):

| Secret | Keys | Used by |
|---|---|---|
| `vcenter-credentials-<cluster>` | `user`, `password` | `mtv-vmware-source` (vCenter account for MTV) |
| `shift-credentials-<cluster>` | `username`, `password` | `shift-operator` (Shift admin login) |
| `ontap-credentials-vmw-a`, `-vmw-b`, `-vmw-c` | `username`, `password` | `shift-backends` (Trident account on each VMware SVM) |

```
read -p "vCenter user (user@vsphere.local): " U; read -s -p "Password: " P; echo
oc $H -n policies create secret generic vcenter-credentials-ocp-a --from-literal=user="$U" --from-literal=password="$P"; unset P
read -p "Shift admin user [admin]: " U; U=${U:-admin}; read -s -p "Password: " P; echo
oc $H -n policies create secret generic shift-credentials-ocp-a --from-literal=username="$U" --from-literal=password="$P"; unset P
oc $H -n policies label secret vcenter-credentials-ocp-a shift-credentials-ocp-a cluster.open-cluster-management.io/backup=""
```

Values to fill in:

- `vcenterFQDN` and `vddkInitImage` in `policies/site-values/ocp-a.yaml`; the vCenter CA chain as `cacert` in
  `policies/manifests/mtv-vmware-source/provider.yaml`.
- Each VMware SVM in `policies/manifests/shift-backends/vmw-*.yaml` (management LIF, data LIF, SVM name). On ONTAP:
  an account with the http and ontapi applications, and the datastores' export policy allowing the clusters' storage
  subnet read-write with superuser.
- Every datastore in `storagemap.yaml` (Shift) and `storagemap-vddk.yaml` (warm), by vCenter id and name:
  `OC="oc $W" scripts/datastore-ids.sh '^nfs_ds_' ontap-nas-vmw-a` prints ready-to-paste entries.
- Every port group as a NAD in `vm-networks.yaml` and in both `networkmap*.yaml`.

## Cold migration with Shift

1. Primary cluster console → Migration for Virtualization → Migration plans → Create plan (or copy
   `migration/plan-wave-1.yaml`): source `vcenter01`, target `host`, target project.
2. Maps: `vcenter01-to-ocp` (each datastore to the Shift StorageClass of its SVM, each port group to the NAD of the same
   name). Migration type **Cold**, VM target power state **Power on**.
3. Start. MTV marks the PVCs (`forklift.konveyor.io/netapp-shift: "true"`), the Shift listener hands them to Shift,
   Shift clones and converts the disks on the datastore's SVM, MTV creates the VM and starts it.
4. Afterwards, detach the VM from the VMware storage: NetApp's clone split (ONTAP 9.17.1 or later) or `vol move`, then a
   storage live migration to `ontap-nas`. Then delete the Released Shift PV (the Shift classes use Retain) so Trident
   removes the clone. NetApp recommends Shift source datastores of 5 TB or less.

## Warm migration with VDDK

The VDDK image is not in git (VMware licence). Build it once per VDDK version from the official tarball:

```
scripts/build-vddk-image.sh ~/VMware-vix-disklib-<version>.x86_64.tar.gz <version>
```

The script builds the image on the cluster (BuildConfig `vddk` in `openshift-mtv`) and prints its digest: set
`vddkInitImage` in the site values to `…/openshift-mtv/vddk@sha256:<digest>` and push. Pinning by digest means a
rebuild cannot change what the provider runs.

1. vSphere: enable **Changed Block Tracking** on the VM and each disk, then take and delete a snapshot.
2. Create a plan: source `vcenter01-vddk`, maps `vcenter01-vddk-to-ocp` / `vcenter01-vddk-storagemap`, type **Warm**.
   Never map to a Shift StorageClass: MTV refuses warm plans to Shift storage.
3. Start. The full copy runs with the VM up; MTV then copies changed blocks about hourly. Cutover shows **Paused**.
4. **Schedule cutover**: the VMware VM shuts down, the last changes are copied, the VM is converted, created and started.

## Between the production clusters (from the hub)

MTV on the active hub comes from the MultiClusterHub component `cnv-mtv-integrations` (on for `hub-a` in
`hubs/hub-a/kustomization.yaml`, off for the standby). Each cluster labelled `config.example.com/mtv-provider: enabled`
becomes a provider through a ManagedServiceAccount with a rotating token; no credentials in git.

The clusters are deliberately **not** labelled `acm/cnv-operator-install`: that label makes ACM install OpenShift
Virtualization with its own HyperConverged CR, which would fight the `virtualization-config` policy.

1. Hub console → Migration for Virtualization → Create plan: plan project `openshift-mtv`, source `ocp-a`, target
   `ocp-b`, target project (must exist on the target).
2. Maps: *Use an existing map* → `ocp-a-to-ocp-b`. Type **Cold** or **Live**; VM target power state **Power on**.
3. MTV never deletes the source VM: delete it after validation, and never run both (same MAC and IP).

**Live migration between clusters** (generally available since OpenShift Virtualization 4.21.1) needs:

- both clusters' live migration NADs on one shared subnet and VLAN, stretched between the sites, each cluster using its
  own range (`liveMigrationSubnets` / `liveMigrationExclude` in the site values). After changing the ranges, restart
  the virt-handlers and synchronization controllers on both clusters.
- the feature gate `decentralizedLiveMigration: true` (HyperConverged, `virtualization-config`) and
  `feature_ocp_live_migration: "true"` in the hub's ForkliftController (`mtv-hub-settings`).
- mutual trust of the KubeVirt CAs: the hub CronJob `openshift-mtv/kubevirt-ca-exchange` copies each cluster's
  `kubevirt-ca` into the other's `kubevirt-external-ca` every 6 hours (the CA rotates every few days).
- the same CPU model on both clusters' hosts (label `host-model-cpu.node.kubevirt.io/…`), so a VM can move either way.

## Checks

```
oc $W get provider -n openshift-mtv                                   # vcenter01, vcenter01-vddk Ready
oc $W get networkmap,storagemap -n openshift-mtv                      # Ready
oc $W get pods -n shift                                               # shift-toolkit, shift-toolkit-listener Running
oc $W get tbc -n trident | grep vmw                                   # Shift backends Bound / Success
oc $H get provider,networkmap,storagemap -n openshift-mtv             # hub: host, ocp-a, ocp-b; 4 maps Ready
oc $H get managedserviceaccount -A | grep mtv-provider
oc $H get policy -A | grep -E "mtv|shift"                             # Compliant
oc get vmim -n <ns>                                                   # live migration progress, on both clusters
```

After every wave: remove VMware Tools (`scripts/Remove-VMwareTools.ps1.txt` on Windows), keep the source VM powered off
until the VM is accepted, and tag the VMs (`scripts/tag-vm.sh --list`, `docs/vm-tagging.md`).
