These methods are used to verify basic functions of SDN controllers.

- [Verify](#verify)
- [Reboot](#reboot)
- [Isolate](#isolate)
- [Break](#break)
- [Delete](#delete)
- [Get Stats](#get_stats)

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

Reboot all controllers

`fmcheck reboot-controller-all <name> [-d] [--topology=FILE]`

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

Random controller isolate

`fmcheck isolate-random-ctrl <seconds> [-d] [--topology=FILE]`

Specific controller isolate

`fmcheck isolate-ctrl <controller_name> <seconds> [-d] [--topology=FILE]`

Isolate a controller that has ownership over a random switch

`fmcheck isolate-random-ctrl-switch <seconds> [-d] [--topology=FILE]`

Isolate a controller that has ownership over a specific switch

`fmcheck isolate-ctrl-switch <switch_name> <seconds> [-d] [--topology=FILE]`

## Break

Not implemented, as this test is very environment specific and require a hard reset on-site.

`fmcheck break-random-gw-switch <seconds> [-d] [--topology=FILE]`

`fmcheck break-gw-switch <name> <seconds> [-d] [--topology=FILE]`

`fmcheck break-random-ctrl-switch <seconds> [-d] [--topology=FILE]`

`fmcheck break-ctrl-switch <switch_name> <controller_name> <seconds> [-d] [--topology=FILE]`

## Delete

Delete groups in a random switch

`fmcheck delete-random-groups [-d] [--topology=FILE]`

Delete groups in a specific switch

`fmcheck delete-groups <name> [-d] [--topology=FILE]`

Delete flows in a random switch

`fmcheck delete-random-flows [-d] [--topology=FILE]`

Delete flows in a specific switch

`fmcheck delete-flows <name> [-d] [--topology=FILE]`

## Get Stats

`fmcheck get-flow-node-stats-all <node> [-d] [--topology=FILE]`

`fmcheck get-flow-node-stats <node> <filter>... [-d] [--topology=FILE]`

`fmcheck get-group-stats-all [-d] [--topology=FILE]`

`fmcheck get-group-stats <filter>... [-d] [--topology=FILE]`

`fmcheck get-group-node-stats-all <node> [-d] [--topology=FILE]`

`fmcheck get-group-node-stats <node> <filter>... [-d] [--topology=FILE]`

`fmcheck get-eline-stats-all [-d] [--topology=FILE]`

`fmcheck get-eline-stats <filter>... [-d] [--topology=FILE]`

`fmcheck get-eline-summary-all [-d] [--topology=FILE]`

`fmcheck get-eline-summary <filter>... [-d] [--topology=FILE]`

`fmcheck get-etree-stats-all [-d] [--topology=FILE]`

`fmcheck get-etree-stats <filter>... [-d] [--topology=FILE]`

`fmcheck get-etree-summary-all [-d] [--topology=FILE]`

`fmcheck get-etree-summary <filter>... [-d] [--topology=FILE]`

`fmcheck get-sr-summary-all [-d] [--topology=FILE]`

`fmcheck get-sr-summary <source> <destination> [-d] [--topology=FILE]`

`fmcheck get-node-summary [-d] [--topology=FILE]`

`fmcheck get-flow-stats-all [-d] [--topology=FILE]`

`fmcheck get-flow-stats <filter>... [-d] [--topology=FILE]`