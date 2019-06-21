Implementation thoughts...

Applications will run on a group of nodes.  That group can range from 0 nodes to "all the nodes", and the number may vary over time.  An application will be monitored by a smaller group of nodes.  To accomplish this, all nodes need to know:
 * what nodes are currently in the cluster
 * what apps are currently running
 * what nodes are currently monitoring a given app
 * what its current usage (cpu load, memory consumption, bandwidth usage) is, and maybe what average & peak are over some period of time
 * which node is the primary cluster monitor
An application-monitoring node additionally needs to know:
 * what nodes are running an app
 * how to verify that an app is running
 * how to run an app (how many instances, what storage to map, etc.)

Deploying a new app:
 - contact any node on management interface, providing an application definition.
 - A unique identifier is assigned; probably a UUID, maybe configurable to be a user-defined value
 - A request is sent to all nodes asking for (3 or 5?) nodes to volunteer as monitors
 - Of the responding nodes, the N lowest-utilized nodes are selected (by the node asking for volunteers) as monitors, and notified that they are now responsible for the app
 - the monitors start an election to decide upon a lead monitor
 - lead monitor announces to the cluster nodes which nodes are monitoring this app, continuing to announce periodically
 - "grow" operation starts based on initial 0 nodes

Growing an app (may be triggered by lead monitor detecting failed heartbeat / new app, or by configuration change pushed to lead monitor, possibly via another node)
 - lead monitor requests N volunteers from cluster to run the app
 - nodes matching filter criteria respond
 - lead monitor selects from volunteers based on lowest usage and conformance to distribution criteria
 - application-specific "node change" action is executed (notify external load balancer, send an email, whatever; these should be plugins described in app config by name + arguments)

Requests for volunteers might include node filter criteria, such as CPU architecture, and may include distribution critera, such as "only select 1 from a given rack".

Monitoring can be either remote or local.  Local monitor runs locally on an application-running node, so "is a process running", etc.  Remote involves the monitor node executing something against the app node, like an http return code health check.  Local and remote should both be plugins.

There needs to be a directory service identifying all the nodes in the cluster.  This could probably be implemented by treating the cluster as an application, so a few nodes are elected as "cluster monitors" and one node from that set is elected as "primary monitor". (@Klaven or it could be done using some type of gossip algorithm)  Nodes initially heartbeats to the primary monitor, which then delegates future heartbeats to one of the cluster monitors and keeps track of all node->monitor mappings (and replicates the mapping to the other monitors).  If a heartbeat is missed, the monitor which missed the heartbeat lets the primary know that.  Primary asks missed node if it's still alive.  If no response, node is marked removed from the cluster.  If a monitor heartbeat is missed, a new cluster monitor is selected and nodes assigned to that monitor are notified of their new overlord.  If primary monitor heartbeat is missed by a monitor, that monitor asks the other monitors if primary is missing and then triggers a new cluster monitor election (same as an application monitor).