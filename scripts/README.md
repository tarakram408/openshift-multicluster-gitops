# scripts

Run from the repository root; `OC="oc --kubeconfig <cluster kubeconfig>"` selects the cluster.

| Script | Use |
|---|---|
| `tag-vm.sh` | Required tags on existing or migrated VMs. `--list` shows the VMs still missing tags; no arguments: numbered list, pick one, answer the prompts (arrow keys and line editing work), repeat; `<ns> <vm>` asks for one VM; `<ns> <vm> Key=Value…` without questions; `--csv wave-N-tags.csv` for a whole wave. Fixed values are stored in their standard spelling. `docs/vm-tagging.md` |
| `add-vm-disk.sh` | Extra disk named `<vm>-disk-<n>` (`add-vm-disk.sh <vm> <n> <size>`), so the ONTAP volume carries the VM name; attach it in the console afterwards. `docs/vm-disk-naming.md` |
| `vm-storage-map.sh` | VM → disk → PVC → StorageClass → ONTAP volume, for every VM (finds `prime_<uuid>` volumes). Read-only |
| `datastore-ids.sh` | vCenter datastore ids from the MTV inventory, for the storage maps (which list each datastore by id and name). `datastore-ids.sh '^nfs_ds_'` prints name and id; add a StorageClass (`ontap-nas` for the warm map, `ontap-nas-vmw-*` for the Shift map) to print ready-to-paste entries; `PROVIDER=vcenter01-vddk` for the warm provider. Read-only |
| `build-vddk-image.sh` | Builds the VMware VDDK init image on the cluster from the VDDK tarball and prints the digest for the site value `vddkInitImage`. `docs/vm-migration.md` |
| `Remove-VMwareTools.ps1.txt` | Run on Windows VMs after migration to remove VMware Tools (rename to `.ps1`) |
