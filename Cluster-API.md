What can the cluster do?  These things should probably be exposed through the external message bus or whatever protocol the cluster API is exposed on.  I initially like the idea of putting messages on a bus, since that allows for one mechanism which can be used to both control the cluster and for the cluster to report status.  Maybe external applications just subscribe to the cluster and get permission to send control messages, monitor state, etc, so there's a single interface for monitoring, controlling, etc?  Or maybe that's dumb and persistent http connections make more sense - either way, I think it'd be good to have external tools be able to be event-driven. :D

# Manage cluster nodes

A cluster is a group of nodes.  There needs to be a way to manage that group.  [details](node_management_details)

## add cluster node

A minimal cluster is one node.  Adding a node involves recording information about the new node:
 * hostname / IP address (must be resolvable and reachable by all cluster nodes)
 * unique node name (can be hostname, fqdn, UUID, Greek god, whatever; default to FQDN)

Upon addition to cluster, the node is given the hostname of a peer with which it should provide a heartbeat.  That peer is the gateway with which the peer communicates to the currently elected cluster master.

## list cluster nodes

Several operations need to get a list of cluster nodes.  Notably elections.

## get cluster node details

It might be too much to send all details of nodes with the list if a cluster gets large.  So there should be a means of getting information about a node (labels, current workloads / roles, etc).

## pause cluster node

On shutdown, maintenence, or similar, a node should be able to be "paused" without being removed from the cluster.  Maybe this is implemented by adding a label to the node indicating "work-ineligible"?

## remove cluster nodes

There will need to be a way to purge the cluster of information about a given node if there's an unexpected (or expected) failure.

# Manage applications

## add application

Upload an application description to the cluster

## inspect application

Get current information about an application (which nodes are running, which nodes are monitoring, show current config?)

## modify application

This could work like lvm, among others, where the config can either be totally replaced or incrementally adjusted.  A given configuration section / parameter can be overwritten or, in the case of a list value, appended to / removed from.

## remove application

Stop an application and clean up.

# misc

There probably needs to be a way to manage storage mapping and network configuration.  Version 0.2 goals!  Or something.  I'm not sure if those should be handled at the node level, so it doesn't matter if docker or crio or libvirt or firecracker or whatever specifically supports a thing (they just see "a directory" or "a network interface" and don't worry), or if they should be handled by the application-running layer to take advantage of virtualization optimizations.