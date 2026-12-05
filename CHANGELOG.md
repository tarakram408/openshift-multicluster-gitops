# Changelog

All notable changes to this template are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## 2026-11-30 — Initial template

### Added

- Two single-node hubs (`hub-a` main, `hub-b` standby) managed by RHACM and OpenShift GitOps (Argo CD), with hub backup on `hub-a` and passive restore on `hub-b`.
- Two production clusters (`ocp-a` primary, `ocp-b` failover) installed from the hub (SiteConfig `ClusterInstance`, Redfish virtual media) or imported, with ClusterImageSet pinning.
- Node networking with NMState: storage bond with an OVS bridge, VM uplink bond (`vm-trunk`), and a dedicated live migration network (`lm-trunk`, whereabouts pool).
- NetApp ONTAP storage with Trident: two NFS backends per SVM, `ontap-nas` RWX StorageClass, StorageProfiles, and Trident Protect replication via a Helm ApplicationSet.
- OpenShift Virtualization: HyperConverged, descheduler, Node Maintenance Operator, VM namespaces and templates, and required VM tags (admission policy + report).
- VM migration with MTV: VMware to OpenShift via NetApp Shift (cold) and VDDK (warm), plus cluster-to-cluster migration from the hub.
- 21 switchable day-2 features in `common/` (login, etcd encryption, NTP, console branding, RBAC, ingress certificate, multipath, MetalLB, alerting, observability, image registry, etcd backup, log forwarding, and more), toggled per cluster with a label.
- Hardening: Compliance Operator scans, cluster hardening, GitOps guardrails, Tech Preview guard.
- Docs: architecture, VM migration, VM tagging, disk naming, DII collector, and Mermaid diagrams in `docs/diagrams/` (rendered to `docs/images/`).
- Helper scripts in `scripts/` (VM tags, disk names, datastore ids, VDDK image) and not-applied examples for VM networks and Trident Protect replication.
- Versions this template was written for: OpenShift and OpenShift Virtualization 4.22, MTV 2.12, Trident 26.06, OpenShift Logging 6.x.
