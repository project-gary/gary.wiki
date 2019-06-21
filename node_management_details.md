A node communicates with other nodes using a modular communication mechanism.  The first supported communication module uses zeromq.

A node needs to be able to:
* receive API calls
* notify a peer of the current master node (@Klaven if we use gossip we don't have to worry about this "cluster master"... just a thought)
* get a list of nodes matching a set of filters
* participate in a heartbeat with its assigned monitor (both cluster monitor and application instance monitor(s))
* report statistics up the heirarchy (app to app monitor, node to cluster monitor, leader to external via message bus / log?)

A leader node (whether cluster leader or application leader)
* request volunteers from a list of nodes
* conduct an election among responding volunteers
* notify elected officials of their new position
* request volunteers to replace a failed leader
* ensure that peer monitors have a copy of group data when group data changes (cluster node or app instance added/removed, maybe "important" node information changes)
  * I expect that a node which has accepted a role will occasionally update its data with the monitor it reports to.  That data might include system load, local monitor of application health, etc.

A monitor node needs to:
* heartbeat with lead monitor for role (cluster or application)
* notice that lead is unreachable and trigger an election of a new leader among monitors

A details page needs:
* more details