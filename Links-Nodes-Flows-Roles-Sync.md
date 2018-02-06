These methods are used to verify basic functions of SDN controllers.

Verify links between switches and hosts in network against supplied topology file.

`./fmcheck links -t fm-topo.yml`

Verify nodes between switches and hosts in network against supplied topology file.

`./fmcheck nodes -t fm-topo.yml`

Verify flows between switches and operational configuration in controller datastores.

`./fmcheck flows -t fm-topo.yml`

Verifies roles found in switch with the elected owner of the cluster.

`./fmcheck roles -t fm-topo.yml`

Verify data consistency between controller datastores in a cluster.

`./fmcheck sync-status -t fm-topo.yml`

