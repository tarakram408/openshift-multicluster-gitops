# Architecture

![Reference architecture](images/architecture.svg)

Two sites, four OpenShift clusters, one Git repository:

| Cluster | Site | Role | Size (template) | Managed by |
|---|---|---|---|---|
| `hub-a` | DC1 | Main RHACM hub, single-node OpenShift. Runs Argo CD, RHACM governance, the SiteConfig/assisted installer, MTV for cluster-to-cluster moves, Observability and the hub backups | 1 node | Installed by hand, then `bootstrap/hub-a/` and `argocd-apps/` |
| `hub-b` | DC2 | Standby hub, single-node. Restores `hub-a`'s backups passively; takes over if DC1 is lost | 1 node | `bootstrap/hub-b/` and `argocd-apps-hub-b/` |
| `ocp-a` | DC1 | Primary production (`dr-role: primary`): VMs, MTV, the NetApp Shift operator, the vCenter source | 3 control plane + 2 workers (schedulable control plane) | `clusters/ocp-a/` + policies |
| `ocp-b` | DC2 | Failover production (`dr-role: failover`) | 3 control plane | `clusters/ocp-b/` + policies |

Add or remove nodes in `clusters/<cluster>/clusterinstance.yaml` and `policies/manifests/storage-network/<cluster>.yaml`.

## How a change flows

![GitOps loop](images/01-gitops-loop.svg)

1. A change is merged to `main`.
2. Argo CD on each hub polls the repository (every 3 minutes) and syncs its Applications:
   `hub-config` (the hub itself), `clusters` (ManagedClusters / ClusterInstances), `policies` (production day-2
   configuration), `common-config` (day-2 configuration shared by every cluster), plus ApplicationSets for Trident
   Protect and workloads.
3. `policies/` and `common/` are plain manifests turned into RHACM Policies by the PolicyGenerator plugin. RHACM
   enforces them on every cluster whose labels match the policy's Placement, and reverts drift.
4. Per-cluster differences are never in the manifests: they come from hub templates that read
   `<cluster>-site-values` ConfigMaps (`policies/site-values/`, `hubs/<hub>/site-values.yaml`) and hub secrets.

![Placement by labels](images/03-placement.svg)

## Policy order

Policies wait for the ones they depend on (`dependencies` in the generators), so a new cluster converges in order:

![Policy dependencies](images/04-deps.svg)

## Secrets

No secret is ever committed. Passwords and keys are created by hand on each hub in the `policies` namespace (or
`cluster-install-secrets`) and copied to the clusters by policy templates. Labelled for the hub backup, they reach the
standby hub automatically.

![Secrets flow](images/05-secrets.svg)

## Networking (per node)

| Bond | Carries | Configured by |
|---|---|---|
| `bond0` | Management network (machine network, API and ingress VIPs) | Install (`ClusterInstance` / Assisted Installer) |
| `bond1` | Storage VLAN: NFS to ONTAP, OVS bridge `br-storage` (localnet `storage-trunk` for in-guest NFS VLANs) | `storage-network` policy; `hubs/<hub>/storage-network.yaml` on the hubs |
| `bond2` | VM VLANs: OVS bridge `br-vm`, localnet `vm-trunk`, one NAD per port group | `node-network` + `vm-networks` policies |
| `bond3` | Live migration VLAN: OVS bridge `br-lm`, localnet `lm-trunk`, NAD `openshift-cnv/live-migration` | `migration-network` policy |

The NIC names (`ens5f0`…`ens5f7`), VLAN IDs and addresses are placeholders (`CHANGEME`). With fewer NICs, carry
several networks on one bond as VLANs and adjust the NNCPs.

## Network flows

| # | From | To | Port | Why |
|---|---|---|---|---|
| 1, 2 | Argo CD on each hub | Git server | 443 (or 22) | Read the repository |
| – | Every hub and node | registry.redhat.io, quay.io, registry.connect.redhat.com | 443 | Release images, operator catalogs, Trident and Shift images (or a mirror registry) |
| – | Admin workstation | API of every cluster | 6443 | `oc`, `argocd`, `virtctl`; 443 to `*.apps` |
| 3 | `hub-a` | Each server's BMC | 443 | Redfish power control and virtual media (hub-driven installs only) |
| 3 | Managed clusters | `hub-a` API and ingress | 6443, 443 | Registration, policy status, Search, Observability metrics |
| 3 | `hub-a` | Managed cluster APIs | 6443 | Argo CD push (Trident Protect, workloads), MTV between clusters |
| 4 | Every node | Its SVM's NFS data LIFs | 2049 | NFS v4.1 on the storage VLAN |
| 4 | Trident controller | Its SVM's management LIF | 443 | Provisioning, snapshots, clones |
| 5 | `hub-a` (OADP), hub Observability | ONTAP S3 (or any S3) | 443 | Hub backups, metrics |
| 6 | ONTAP DC1 intercluster LIFs | ONTAP DC2 intercluster LIFs | 11104, 11105 | SnapMirror (Trident Protect replication) |
| 7 | MTV and Shift on `ocp-a` | vCenter, ESXi hosts, ONTAP management | 443, 902 | VM inventory, disk transfer (VDDK), in-place conversion (Shift) |
| 8 | `ocp-a` nodes | `ocp-b` nodes | live migration VLAN, 9185 | Cross-cluster live migration (stretched VLAN) |
| 9 | Users | Ingress VIPs, VM VLANs | 443, 80, app ports | Routes and VM services at the active site |
| – | Every node | NTP, DNS | 123/udp, 53 | Time and name resolution |
| – | Every node (log collector) | Syslog servers | 514/tcp | Infrastructure and audit logs (switch 20) |

## Failover model

- **Hubs:** `hub-a` backs up every 2 hours to S3 at DC2; `hub-b` restores passively (credentials and hub resources,
  not the managed clusters). On loss of DC1, `hub-b` is activated and takes over both clusters. `hub/backup/README.md`.
- **VMs:** Trident Protect replicates VM namespaces from `ocp-a` to `ocp-b` with SnapMirror (`examples/trident-protect/`);
  promotion makes them runnable at DC2. Planned moves use MTV (cold or live) from the hub.
- **Platform configuration** needs no replication: both production clusters receive the same policies from git.

![Hub backup and restore](images/08-hubdr.svg)

## VM lifecycle

![VM standards](images/10-vm-standards.svg)

- Templates in `policies/manifests/vm-templates/` name the root disk `<vm>-disk-0` (ONTAP volume named after the VM)
  and carry the required tag keys (`docs/vm-disk-naming.md`, `docs/vm-tagging.md`).
- Migration from VMware: Shift (cold, in place) or VDDK (warm, copy), `docs/vm-migration.md`.

![Cluster to cluster](images/06-xcluster.svg)

## Diagram sources

Mermaid sources are in `docs/diagrams/` (render with `mmdc -c cfg.json -i <file>.mmd -o ../images/<file>.svg`).
The reference architecture (`images/architecture.svg`) is a plain SVG: edit it directly.
