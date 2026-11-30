# openshift-multicluster-gitops

A GitOps template for running **OpenShift Virtualization on bare metal across two sites**, managed by **Red Hat
Advanced Cluster Management (RHACM)** and **OpenShift GitOps (Argo CD)**, with **NetApp ONTAP** storage (Trident,
Shift) and **VM migration from VMware** with the Migration Toolkit for Virtualization (MTV).

Two single-node hubs (main and standby) manage two production clusters (primary and failover). Everything after the
first hub bootstrap is declared in this repository: cluster installs or imports, node networking, storage, OpenShift
Virtualization, VM networks and templates, migration tooling, and a set of day-2 features switched on per cluster
with a label.

![Reference architecture](docs/images/architecture.svg)

> **This is a template.** Every site-specific value is a placeholder: search for `CHANGEME` (addresses, MACs, VLANs,
> SVMs, host names, users) and replace it before use. `example.com` stands for your base domain. Secrets are never
> stored in git; the `*.example` files show their shape.

```
grep -rn CHANGEME --exclude-dir=.git . | wc -l      # what is left to fill in
```

## What you get

| Area | Included |
|---|---|
| **Cluster lifecycle** | Hub-driven bare metal installs (SiteConfig `ClusterInstance`, Redfish virtual media) or import of existing clusters; ClusterImageSet pinning; ClusterCurator upgrade example |
| **Hubs** | RHACM MultiClusterHub, assisted service, cluster set, GitOps integration, Observability, OADP hub backup (main) and passive restore (standby), kubelet sizing for single-node hubs |
| **Node networking (NMState)** | Storage bond with an OVS bridge, VM uplink bond (localnet `vm-trunk`), dedicated live migration network (localnet `lm-trunk`, whereabouts pool) |
| **Storage (NetApp)** | Certified Trident operator, two NFS backends per SVM (one per data LIF), `ontap-nas` RWX StorageClass, StorageProfiles, Trident Protect via Helm ApplicationSet, replication examples |
| **OpenShift Virtualization** | HyperConverged (live migration limits, cross-cluster live migration), descheduler (KubeVirtRelieveAndMigrate), Node Maintenance Operator, VM namespaces, VM templates with readable disk names, required VM tags (admission policy + report) |
| **VM migration** | MTV on the primary cluster with two vCenter providers: NetApp Shift (cold, in-place clone) and VDDK (warm); MTV on the hub for cluster-to-cluster cold and live migration; readable PVC names for every plan |
| **Day-2 features (`common/`)** | 21 switchable features: htpasswd break-glass, AD/LDAP login and group sync, etcd encryption, NTP, console branding, namespace template, RBAC, ingress certificate, multipath, LLDP, MetalLB, e-mail alerting, Observability, image registry, etcd backup, Tech Preview guard, routing via host, MTV provider, NetApp DII collector, MTV disk names, log forwarding to syslog, etcd defragmentation for single-node hubs |
| **Hardening** | Compliance Operator with scans, cluster hardening, GitOps guardrails (admission policies), Tech Preview guard |

## Repository layout

```
bootstrap/            Applied by hand, once per hub, until git takes over
  operators/            OpenShift GitOps and RHACM subscriptions
  argocd/               Argo CD RBAC and the PolicyGenerator plugin patch
  secrets/              Shape of the install secrets (pull secret, BMC login); real values never committed
  hub-a/, hub-b/        Trident on the hub (hub-storage/) and the root Application of each hub
argocd-apps/          Argo CD Applications for hub-a (app of apps)
argocd-apps-hub-b/    Argo CD Applications for hub-b (production apps commented out until a takeover)
hub/                  Configuration shared by both hubs: RHACM, assisted service, cluster set, GitOps integration,
                      NMState, Observability namespace, backup location, kubelet sizing
hubs/hub-a/, hub-b/   Per-hub additions: storage network, site values, switches (local-cluster-labels.yaml),
                      backup schedule (hub-a) or passive restore (hub-b)
clusters/             One folder per production cluster: managedcluster.yaml (import) or clusterinstance.yaml (install)
policies/             Production day-2 configuration as RHACM policies (PolicyGenerator)
  policy-generator.yaml   every policy, its placement and its dependencies
  site-values/            per-cluster values read by the policies (ONTAP, live migration pool, vCenter, banner)
  manifests/              one folder per policy
common/               Day-2 features for every cluster (hubs included), switched per cluster by labels
  policy-generator.yaml, values.yaml, manifests/, alerting/ ; see common/README.md
apps/                 Workloads fanned out to the production clusters by an ApplicationSet
migration/            Not synced: MTV migration plans, one per wave
scripts/              Helper scripts (VM tags, disk names, datastore ids, VDDK image); see scripts/README.md
examples/             Not applied: VM network options (NAD, UDN, CUDN) and Trident Protect replication
docs/                 Architecture, VM migration, VM tags, disk naming, DII collector; diagrams/ (Mermaid), images/
```

| Argo CD Application | Source | Auto-sync | Prune | Why |
|---|---|---|---|---|
| `root` | `argocd-apps/` on `hub-a`, `argocd-apps-hub-b/` on `hub-b` | yes | yes | Creates the others |
| `hub-config` | `hubs/hub-a/` or `hubs/hub-b/` | yes | no | Hub components are never deleted automatically |
| `clusters` | `clusters/` (`hub-a` only) | yes | **no** | Building or importing is automatic; removal is a deliberate prune sync |
| `policies` | `policies/` (`hub-a` only) | yes | yes | Git is the single source of truth for policy |
| `common-config` | `common/` (both hubs) | yes | yes | Shared day-2 features; on `hub-b` it applies only to `hub-b` itself |
| `trident-protect` | NetApp Helm chart (`hub-a` only) | yes | yes | Not an OLM operator, so Argo CD installs the chart on each cluster |
| `prod-workloads` | `apps/` (`hub-a` only) | yes | yes | Workloads from git |

## Where to change what

Every common change and the file that holds it. After a push, Argo CD applies it within about three minutes
([Making a change](#making-a-change)).

**Networking**

| To | Edit | Also |
|---|---|---|
| Add a VM network (VLAN / port group) | [policies/manifests/vm-networks/vm-networks.yaml](policies/manifests/vm-networks/vm-networks.yaml) | From VMware: [networkmap.yaml](policies/manifests/mtv-vmware-source/networkmap.yaml) **and** [networkmap-vddk.yaml](policies/manifests/mtv-vmware-source/networkmap-vddk.yaml); between clusters: [mtv-hub-maps/maps.yaml](policies/manifests/mtv-hub-maps/maps.yaml) |
| VM uplink NICs (`bond2` → `br-vm` → `vm-trunk`) | [policies/manifests/node-network/vm-uplink.yaml](policies/manifests/node-network/vm-uplink.yaml) | — |
| Storage network per node | [policies/manifests/storage-network/](policies/manifests/storage-network/) (one NNCP per node) | Hubs: [hubs/hub-a/storage-network.yaml](hubs/hub-a/storage-network.yaml), [hubs/hub-b/storage-network.yaml](hubs/hub-b/storage-network.yaml) |
| Live migration network | [policies/manifests/migration-network/migration-network.yaml](policies/manifests/migration-network/migration-network.yaml) | Pool per cluster: `liveMigrationSubnets` / `liveMigrationExclude` in [policies/site-values/](policies/site-values/) (pools must never overlap) |
| VM network options (UDN, CUDN, NAD) | [examples/vm-networks/](examples/vm-networks/) | Reference only |
| MetalLB address pool | `metallbAddresses` in [policies/site-values/](policies/site-values/) or [hubs/hub-a/site-values.yaml](hubs/hub-a/site-values.yaml) | Switch 10 |

**Storage**

| To | Edit | Also |
|---|---|---|
| Production ONTAP backends and `ontap-nas` | [policies/manifests/trident-config/trident.yaml](policies/manifests/trident-config/trident.yaml), [storageclass.yaml](policies/manifests/trident-config/storageclass.yaml) | SVM, LIFs, aggregates: `ontap*` keys in [policies/site-values/](policies/site-values/); login: hub secret `ontap-credentials-<cluster>` |
| Hub storage | [bootstrap/hub-a/hub-storage/](bootstrap/hub-a/hub-storage/), [bootstrap/hub-b/hub-storage/](bootstrap/hub-b/hub-storage/) | Applied by hand at build time |
| Add a Shift backend for another VMware SVM | Copy [policies/manifests/shift-backends/vmw-a.yaml](policies/manifests/shift-backends/vmw-a.yaml) | Shift annotations in [shift-operator/](policies/manifests/shift-operator/), StorageProfile in [storageprofile.yaml](policies/manifests/virtualization-config/storageprofile.yaml), map entries, hub secret `ontap-credentials-<svm>` |
| StorageProfiles | [policies/manifests/virtualization-config/storageprofile.yaml](policies/manifests/virtualization-config/storageprofile.yaml) | One per StorageClass used by VMs |
| Trident Protect | [argocd-apps/trident-protect-appset.yaml](argocd-apps/trident-protect-appset.yaml), [policies/manifests/trident-protect-prereqs/](policies/manifests/trident-protect-prereqs/) | Replication examples: [examples/trident-protect/](examples/trident-protect/) |

**VMware migration**

| To | Edit | Also |
|---|---|---|
| vCenter provider (Shift / VDDK) | [provider.yaml](policies/manifests/mtv-vmware-source/provider.yaml), [provider-vddk.yaml](policies/manifests/mtv-vmware-source/provider-vddk.yaml) | `vcenterFQDN`, `vddkInitImage` in [policies/site-values/ocp-a.yaml](policies/site-values/ocp-a.yaml); hub secret `vcenter-credentials-<cluster>` |
| Map a datastore | [storagemap.yaml](policies/manifests/mtv-vmware-source/storagemap.yaml) (Shift), [storagemap-vddk.yaml](policies/manifests/mtv-vmware-source/storagemap-vddk.yaml) (warm) | Ids: [scripts/datastore-ids.sh](scripts/datastore-ids.sh) |
| Build the VDDK image | [scripts/build-vddk-image.sh](scripts/build-vddk-image.sh) | Put the digest in `vddkInitImage` |
| A migration wave | Copy [migration/plan-wave-1.yaml](migration/plan-wave-1.yaml) | [docs/vm-migration.md](docs/vm-migration.md) |
| MTV disk names | [common/manifests/mtv-pvc-naming/pvc-naming.yaml](common/manifests/mtv-pvc-naming/pvc-naming.yaml) | Switch 19; [docs/vm-disk-naming.md](docs/vm-disk-naming.md) |

**Virtual machines**

| To | Edit | Also |
|---|---|---|
| HyperConverged settings | [policies/manifests/virtualization-config/hyperconverged.yaml](policies/manifests/virtualization-config/hyperconverged.yaml) | — |
| VM namespaces | [policies/manifests/vm-namespaces/](policies/manifests/vm-namespaces/) | Prefix rule: `namespacePrefix` in [common/values.yaml](common/values.yaml) |
| VM templates | [policies/manifests/vm-templates/](policies/manifests/vm-templates/) | [docs/vm-disk-naming.md](docs/vm-disk-naming.md) |
| Required VM tags | [policies/manifests/vm-tagging/vm-tagging.yaml](policies/manifests/vm-tagging/vm-tagging.yaml), [vm-tagging-report/](policies/manifests/vm-tagging-report/) | `vmTagEnforcement` (Warn/Deny) in site values; [docs/vm-tagging.md](docs/vm-tagging.md) |
| VM rebalancing | [policies/manifests/descheduler-config/](policies/manifests/descheduler-config/) | `deschedulerMode` in site values |
| Workloads | [apps/](apps/) | [argocd-apps/workloads-appset.yaml](argocd-apps/workloads-appset.yaml) |

**Clusters and hubs**

| To | Edit | Also |
|---|---|---|
| Install a cluster from the hub | [clusters/ocp-a/clusterinstance.yaml](clusters/ocp-a/clusterinstance.yaml), listed in its `kustomization.yaml` | Install secrets: [bootstrap/secrets/install-secrets.yaml.example](bootstrap/secrets/install-secrets.yaml.example) |
| Import an existing cluster | [clusters/ocp-a/managedcluster.yaml](clusters/ocp-a/managedcluster.yaml) | Hand-made `auto-import-secret` (header of the file) |
| Add a production cluster | Copy [clusters/ocp-b/](clusters/ocp-b/), list it in [clusters/kustomization.yaml](clusters/kustomization.yaml) | Site values in [policies/site-values/](policies/site-values/) + [policies/kustomization.yaml](policies/kustomization.yaml), storage NNCPs |
| Per-cluster values | [policies/site-values/](policies/site-values/), hubs: [hubs/hub-a/site-values.yaml](hubs/hub-a/site-values.yaml), [hubs/hub-b/site-values.yaml](hubs/hub-b/site-values.yaml) | — |
| OpenShift release | [hub/acm/clusterimageset-4.22.yaml](hub/acm/clusterimageset-4.22.yaml), `osImages` in [hub/acm/agentserviceconfig.yaml](hub/acm/agentserviceconfig.yaml) | Upgrades: `clusters/<cluster>/clustercurator-upgrade.yaml.example` |
| Hub backup / restore | [hub/backup/dpa.yaml](hub/backup/dpa.yaml), [hubs/hub-a/backup-schedule.yaml](hubs/hub-a/backup-schedule.yaml), [hubs/hub-b/restore.yaml](hubs/hub-b/restore.yaml) | [hub/backup/README.md](hub/backup/README.md) |

**Day-2 features (`common/`)**

| To | Edit | Also |
|---|---|---|
| Switch a feature on or off | Production: `clusters/<cluster>/managedcluster.yaml` (+ `clusterinstance.yaml`); hubs: [hubs/hub-a/local-cluster-labels.yaml](hubs/hub-a/local-cluster-labels.yaml) | [common/README.md](common/README.md) |
| Shared values (LDAP, groups, SMTP, schedules) | [common/values.yaml](common/values.yaml) | Secrets: [common/hub-secrets.yaml.example](common/hub-secrets.yaml.example) |
| Alert routing | [common/alerting/alertmanager.yaml](common/alerting/alertmanager.yaml) | Switch 11 |
| Log forwarding outputs | [common/manifests/log-forwarding/forwarder.yaml](common/manifests/log-forwarding/forwarder.yaml) | Switch 20 |
| Console logo and banner | [common/manifests/console/](common/manifests/console/) | Banner text in site values |
| Add a day-2 feature | New folder in [common/manifests/](common/manifests/) + an entry in [common/policy-generator.yaml](common/policy-generator.yaml) | A switch label on the clusters |
| Add an operator to production | Folders in [policies/manifests/](policies/manifests/) (operator + config) + entries in [policies/policy-generator.yaml](policies/policy-generator.yaml) | Use `dependencies` so the config waits for the operator |

## Prerequisites

**Infrastructure** (adapt the counts):

- Two sites with a routed management network, a storage VLAN, VM VLANs and a live migration VLAN (stretched between
  the sites for cross-cluster live migration).
- Bare metal servers with a Redfish BMC: 1 per hub, 3+ per production cluster. Four NIC pairs in this template
  (management, storage, VM, live migration); fewer work with VLANs on shared bonds.
- NetApp ONTAP 9.x with an SVM per site serving NFS v4.1 (and S3 for backups and metrics), a `vsadmin`-role account with
  the http and ontapi applications per SVM. SnapMirror peering between the sites for Trident Protect replication.
- DNS: `api`, `api-int` and `*.apps` for every cluster (on single-node hubs, all three point at the node), node names.
- Internet access to Red Hat and NetApp registries, or a mirror registry (then add the mirror configuration).

**Tools** on the admin workstation: `oc` matching the cluster version, `git`, `jq`, `yq`, `kustomize` with the
PolicyGenerator plugin (to render `policies/` locally), `argocd`, `helm`, `virtctl`, `mmdc` (diagrams, optional).

**Versions this template was written for:** OpenShift and OpenShift Virtualization 4.22, MTV 2.12, Trident 26.06,
OpenShift Logging 6.x, with the matching RHACM and OpenShift GitOps releases. Check the API versions against yours.

## Quick start

### 0. Make it yours

1. Fork or copy the repository, then set every `repoURL` to it:
   `grep -rln CHANGEME/openshift-multicluster-gitops . | xargs sed -i 's#github.com/CHANGEME/openshift-multicluster-gitops#<your git host>/<org>/<repo>#'`
2. Replace `example.com` with your base domain, and keep or rename the clusters (`hub-a`, `hub-b`, `ocp-a`, `ocp-b`):
   names appear in folder names, site values and placements.
3. Fill in the `CHANGEME` values file by file (the "Where to change what" tables above). Start with
   `clusters/`, `policies/site-values/`, `hubs/*/`, `bootstrap/hub-*/hub-storage/` and `common/values.yaml`.
4. Render locally before the first push: `kustomize build --enable-alpha-plugins policies/ >/dev/null` (and `common/`).

### 1. Build the main hub (`hub-a`), by hand, once

**1. Install a single-node OpenShift** (Assisted Installer or agent-based installer), with only the management network
configured. Check: `oc get nodes; oc get co`.

**2. Storage network (NMState).** The same file is owned by `hub-config` later, so it must match the node.

```
oc apply -f hub/network/nmstate-operator.yaml && oc get csv -n openshift-nmstate -w      # Succeeded
oc apply -f hub/network/nmstate.yaml
oc apply -f hubs/hub-a/storage-network.yaml && oc get nncp storage-network               # Available
```

**3. Trident on the hub.** The hub needs a default StorageClass before RHACM's assisted service can start.

```
cd bootstrap/hub-a/hub-storage
oc apply -f 01-trident-operator.yaml && oc get csv -n openshift-operators -w | grep -i trident   # Succeeded
oc create namespace trident && oc apply -f 02-tridentorchestrator.yaml
cp 03-backend-secret.yaml.example 03-backend-secret.yaml && vi 03-backend-secret.yaml            # git-ignored
oc apply -f 03-backend-secret.yaml -f 04-backend.yaml && oc get tbc -n trident                 # Bound / Success
oc apply -f 05-storageclass.yaml && oc get sc                                                    # ontap-nas (default)
cd -
```

**4. Operators.** `installPlanApproval` is `Manual`: approve the first install plan of each.

```
oc apply -f bootstrap/operators/
oc get installplan -n openshift-gitops-operator; oc get installplan -n open-cluster-management
oc patch installplan <name> -n <namespace> --type merge -p '{"spec":{"approved":true}}'
```

Do not create the MultiClusterHub by hand; git creates it.

**5. Argo CD with the PolicyGenerator plugin.**

```
oc -n open-cluster-management get deploy multicluster-operators-application -o jsonpath='{..image}{"\n"}'
vi bootstrap/argocd/argocd-policygenerator-patch.yaml          # set the init container image to that image
oc apply -f bootstrap/argocd/argocd-rbac.yaml
oc -n openshift-gitops patch argocd openshift-gitops --type merge --patch-file bootstrap/argocd/argocd-policygenerator-patch.yaml
```

**6. Repository access** (a read-only token) as an Argo CD repository secret in `openshift-gitops`
(`argocd.argoproj.io/secret-type: repository`, `url`, `username`, `password`).

**7. Hub secrets** (never in git):

```
oc create namespace cluster-install-secrets --dry-run=client -o yaml | oc apply -f -
cp bootstrap/secrets/install-secrets.yaml.example bootstrap/secrets/install-secrets.yaml && vi bootstrap/secrets/install-secrets.yaml
oc apply -f bootstrap/secrets/install-secrets.yaml             # pull secret and default BMC login
oc create namespace policies --dry-run=client -o yaml | oc apply -f -
read -s -p "ONTAP password for ocp-a: " P; echo
oc -n policies create secret generic ontap-credentials-ocp-a --from-literal=username=CHANGEME --from-literal=password="$P"; unset P
# same for ocp-b; then the secrets of the features you switch on: common/hub-secrets.yaml.example, docs/vm-migration.md
```

**8. Hand the hub to git.** This is the last manual `oc apply` of configuration:

```
oc apply -f bootstrap/hub-a/root-app.yaml
oc get applications.argoproj.io -n openshift-gitops       # root, hub-config, clusters, policies, common-config, …
oc get multiclusterhub -n open-cluster-management         # Running after 10-20 minutes
```

To bring the hub up without touching the production clusters yet, comment them out of `clusters/kustomization.yaml`.
On a hub, `oc get applications` returns RHACM's resource: use `applications.argoproj.io` for Argo CD.

### 2. Build the standby hub (`hub-b`)

The same steps with `hubs/hub-b/`, `bootstrap/hub-b/` and `bootstrap/hub-b/root-app.yaml`. `argocd-apps-hub-b/`
creates only `hub-config` and `common-config`; `hub-b` follows `hub-a`'s backups passively
([hub/backup/README.md](hub/backup/README.md)). Create the `common/` secrets on `hub-b` as well.

### 3. Bring in the production clusters

Choose per cluster in `clusters/<cluster>/kustomization.yaml`:

- **Import** an installed cluster (`managedcluster.yaml`): push, then create the `auto-import-secret` in the cluster's
  namespace on the hub (command in the file header).
- **Install from the hub** (`clusterinstance.yaml`): fill in the nodes (BMC, MACs, root disk, addresses) and push. The
  SiteConfig operator renders the install resources, boots each server over Redfish and imports the cluster.

```
oc get managedcluster                                      # JOINED / AVAILABLE True
oc get managedcluster ocp-a --show-labels                  # env=prod, dr-role, site, config.example.com/*
oc get policy -n ocp-a                                     # converging, then Compliant
```

The labels bind the policies; they converge in dependency order: operators, then NMState networks, Trident,
OpenShift Virtualization, the live migration network, descheduler, MTV and Shift (primary only), VM networks,
templates and tags. MachineConfigs (NTP, the descheduler's PSI kernel argument) reboot the nodes once, one at a time.

### 4. Day-2 features

Choose each cluster's switches (`config.example.com/<feature>: enabled`) and fill in `common/values.yaml` and the
site values. [common/README.md](common/README.md) lists every feature, what it needs and how to check it.

| # | Feature | # | Feature | # | Feature |
|---|---|---|---|---|---|
| 1 | `htpasswd` | 8 | `ingress-cert` | 15 | `techpreview-guard` |
| 2 | `ad` | 9 | `multipath`, `lldp` | 16 | `routing-via-host` |
| 3 | `etcd-encryption` | 10 | `metallb` | 17 | `mtv-provider` |
| 4 | `ntp` | 11 | `alerting` | 18 | `dii-collector` |
| 5 | `console` | 12 | `observability` (hubs) | 19 | `mtv-pvc-naming` |
| 6 | `namespace-template` | 13 | `image-registry` | 20 | `log-forwarding` |
| 7 | `rbac` | 14 | `etcd-backup` | 21 | `etcd-defrag` (single-node hubs) |

### 5. VM migration

[docs/vm-migration.md](docs/vm-migration.md): VMware → OpenShift with Shift (cold) or VDDK (warm), and between the
production clusters from the hub (cold or live).

## Production policies

Generated from `policies/policy-generator.yaml`; every cluster labelled `env=prod` gets them unless noted.

| Policy | What it does |
|---|---|
| `install-secrets` (hub) | Copies the pull secret and BMC login into each cluster namespace on the hub |
| `cluster-hardening`, `compliance-operator`, `compliance-scans`, `gitops-guardrails` | Hardening, Compliance Operator scans, admission guardrails |
| `schedulable-control-plane` | Control plane nodes also run VMs (remove for dedicated control planes) |
| `nmstate-operator`, `nmstate-config` | NMState |
| `storage-network`, `node-network`, `migration-network` | Storage bond and bridge, VM uplink, live migration network |
| `trident-operator`, `trident-config`, `trident-protect-prereqs` | Trident, ONTAP backends, `ontap-nas`; Trident Protect prerequisites |
| `shift-backends` | One Trident backend + StorageClass per VMware SVM (Shift sources) |
| `virtualization-operator`, `virtualization-config` | OpenShift Virtualization, HyperConverged, StorageProfiles |
| `descheduler-operator`, `descheduler-config` | Load-aware VM rebalancing (mode per cluster) |
| `node-maintenance-operator` | Planned node maintenance |
| `vm-namespaces`, `vm-networks`, `vm-templates`, `vm-tagging`, `vm-tagging-report` | VM namespaces, NADs, templates, required tags (Warn/Deny), untagged VM report |
| `mtv-operator`, `mtv-config`, `shift-operator`, `mtv-vmware-source` (primary) | MTV, NetApp Shift operator, vCenter providers and maps |
| `shift-toolkit-access` (opt-in label) | cluster-admin token for an externally run Shift Toolkit |
| `mtv-provider-access`, `mtv-hub-providers`, `mtv-hub-maps`, `mtv-hub-settings` | Cluster-to-cluster migration from the hub, KubeVirt CA exchange |
| `site-primary`, `site-failover` | Placeholders for site-specific configuration |

## Making a change

![Change flow](docs/images/09-change.svg)

1. Edit the file (tables above), render locally: `kustomize build --enable-alpha-plugins policies/ >/dev/null`.
2. Commit and push (or merge a pull request). Argo CD syncs within about three minutes; to sync at once:
   ```
   oc -n openshift-gitops annotate applications.argoproj.io <app> argocd.argoproj.io/refresh=hard --overwrite
   ```
   Each hub runs its own Argo CD: refresh the app on both when the change is in `common/`.
3. Check the policy: `oc get policy -A | grep <name>`. A NonCompliant policy names the missing value, secret or
   object in its status: `oc -n <cluster> get policy <policy> -o jsonpath='{.status.details[*].history[0].message}'`.
4. A switch change can take one more evaluation; force it with
   `oc -n policies annotate policy <policy> policy.open-cluster-management.io/trigger-update="$(date +%s)" --overwrite`.

Conventions used throughout:

- **Nothing per cluster in the manifests.** Values come from `<cluster>-site-values` and hub secrets through hub
  templates (`{{hub fromConfigMap … hub}}`, `{{hub fromSecret … hub}}`).
- **`musthave` vs `mustonlyhave`.** `musthave` merges lists and never removes fields; lists that must match git exactly
  (MTV maps, VM templates) use `mustonlyhave`.
- **Removal is deliberate.** `clusters` never prunes; most policies keep what they created when removed
  (`pruneObjectBehavior: None`), except where noted.

## Security notes

- No secret is committed. `.gitignore` covers the files made from the `*.example` shapes; read passwords with `read -s`.
- Hub secrets labelled `cluster.open-cluster-management.io/backup` reach the standby hub through the hub backup.
- Keep the repository private if it holds real addresses, and protect `main` (pull requests, reviews): a merge changes
  production.
- The kubeconfigs of the clusters are break-glass credentials: keep them `chmod 600` and out of git.

## Further reading

- [docs/architecture.md](docs/architecture.md): design, network flows, failover model, diagrams
- [docs/vm-migration.md](docs/vm-migration.md): Shift, VDDK, cluster to cluster
- [docs/vm-tagging.md](docs/vm-tagging.md), [docs/vm-disk-naming.md](docs/vm-disk-naming.md), [docs/dii-collector.md](docs/dii-collector.md)
- [common/README.md](common/README.md), [hub/backup/README.md](hub/backup/README.md), [scripts/README.md](scripts/README.md), [migration/README.md](migration/README.md)
