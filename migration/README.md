# VM migration from VMware (MTV: Shift cold or VDDK warm)

Nothing in this folder is synced by Argo CD: migration is a one-time action per wave, applied by hand to the primary
cluster. The platform pieces come from policies: OpenShift Virtualization, MTV (`mtv-operator`), the VM networks
(`vm-networks`), the Shift backends and StorageClasses `ontap-nas-vmw-a/-b/-c` (`shift-backends`), the Shift operator
(`shift-operator`), and the vCenter providers and maps (`mtv-vmware-source`). How it fits together: `docs/vm-migration.md`.

| File | What |
|---|---|
| `plan-wave-1.yaml` | One plan per wave: VM list, target namespace, cold, power on |
| `provider-secret.yaml.example` | Shape of the vCenter login secret MTV uses (the policy creates it from a hub secret) |

## Per wave

```
oc $W get provider vcenter01 -n openshift-mtv                # Ready, Connected, Inventory True
oc $W get networkmap,storagemap -n openshift-mtv             # vcenter01-to-ocp Ready
cp plan-wave-1.yaml plan-wave-N.yaml                         # name, VMs (on a mapped datastore), target namespace
oc $W apply -f plan-wave-N.yaml && oc $W get plan -n openshift-mtv   # Ready, then Start (console or Migration CR)
oc $W logs -n shift deploy/shift-toolkit-listener -f          # Shift handling the PVCs (Shift plans)
```

After each wave:

- Windows VMs end with the step WaitForGuestReboots: the first boot installs the virtio drivers and the guest agent and
  reboots by itself. Then remove VMware Tools (`scripts/Remove-VMwareTools.ps1.txt`, renamed to `.ps1` on the VM).
- Leave the source VM powered off in vCenter until the VM is accepted.
- Shift plans: storage live migration of the disks to `ontap-nas`, then delete the Released Shift PV (Retain) so
  Trident removes the clone on the VMware SVM.
- After a storage migration, set the new PV to `Retain` until the VM is confirmed on it.
- Tag the VMs: `OC="oc $W" scripts/tag-vm.sh --list`.

## Shift prerequisites to confirm

- **Where the VMDKs live.** Shift clones disks on ONTAP, so each VM's datastore must be an NFS volume on an SVM with a
  Shift backend. A VM on other storage must be moved in vSphere first, or migrated warm with VDDK.
- **Datastore layout.** If several VMDKs share a qtree, Shift uses the `ontap-nas-economy` driver, which needs another
  Trident backend and StorageClass.
- **Networks.** Every port group of the VMs must exist as a NAD (`policies/manifests/vm-networks/`) and be in both
  network maps. IP addresses, VLANs and MAC addresses are kept.
- **Names.** The vCenter and OpenShift endpoints (FQDN, not IP) must be written identically in MTV and in Shift.
- **Guests.** VMware Tools running, guest OS supported for conversion, VMs powered off for a cold run.
- **Disk counts.** A plan is ready to start only when the number of imported PVCs equals the VM's VMDK count.
