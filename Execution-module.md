A core component of Gary's operation is the ability to actually run things.  Running "things" is abstracted through an execution module.  This is an attempt to document (design?) an API for these modules.  There are some common attributes of an application ("thing") which all modules share, and additional attributes which are module-specific.

## executor arguments
# Common attributes

* application name
* target number of instances
* something about how to monitor / health check (probably "run a command" or some built-in "port is open", "http return code", etc kinds of things like haproxy / F5 do).  Maybe this should be a plug-in so there's a unique name and a group of monitor-specific args that get passed to it.

# Process executor

* path to binary
* arguments (maybe this expands some special variables?)

# Docker executor

# libvirt executor

## executor status

Executor needs to return to assigned monitor some info every N seconds, which doubles as a heartbeat.  If heartbeat ack isn't received, heartbeat should be sent to app primary.
* process uptime (whether process, container, whatever - time between last start and now if it's still working)
* something else?

# misc

What about system load information?  Perhaps that's only gathered during periodic "should we rebalance" operations,  and "need to add a node" volunteer requests?  Is that gossip'd periodically, or served on request when something like Prometheus asks for it?