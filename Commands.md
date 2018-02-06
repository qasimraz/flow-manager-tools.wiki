These methods are used to verify basic functions of SDN controllers.

## Verify

Verify links between switches and hosts in network against supplied topology file.

`fmcheck links [-srd] [--topology=FILE]`

Verify nodes between switches and hosts in network against supplied topology file.

`fmcheck nodes [-srd] [--topology=FILE]`

Verify flows between switches and operational configuration in controller datastores.

`fmcheck flows [-ad] [--topology=FILE]`

Verifies roles found in switch with the elected owner of the cluster.

`fmcheck roles [-d] [--topology=FILE]`

Verify data consistency between controller datastores in a cluster.

`fmcheck sync-status [-d] [--topology=FILE]`

## Reboot

Reboot a random controller (stop and start the process)

`fmcheck reboot-random-controller [-d] [--topology=FILE]`

Reboot a specific controller

`fmcheck reboot-controller <name> [-d] [--topology=FILE]`

Reboot the owner of a cluster of a given switch

`fmcheck reboot-controller-by-switch <name> [-d] [--topology=FILE]`

Reboot the owner of a cluster of a random switch

`fmcheck reboot-controller-by-random-switch [-d] [--topology=FILE]`

Reboot a random switch

`fmcheck reboot-random-switch [-d] [--topology=FILE]` (reboots the physical/virtual switch)

Reboot a specific switch

`fmcheck reboot-switch <name> [-d] [--topology=FILE]`

Reboot a specific controller VM

`fmcheck reboot-controller-vm <name> [-d] [--topology=FILE]` (reboots virtual machine of remote controller)

Reboot a random controller VM

`fmcheck reboot-random-controller-vm [-d] [--topology=FILE]`

## Isolate

Isolate commands implement an iptables rule in the controller VM to restrict communication between controllers

`fmcheck isolate-random-ctrl <seconds> [-d] [--topology=FILE]`

`fmcheck isolate-ctrl <controller_name> <seconds> [-d] [--topology=FILE]`

`fmcheck isolate-random-ctrl-switch <seconds> [-d] [--topology=FILE]`

`fmcheck isolate-ctrl-switch <switch_name> <seconds> [-d] [--topology=FILE]`
