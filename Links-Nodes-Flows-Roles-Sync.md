These methods are used to verify basic functions of SDN controllers.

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

