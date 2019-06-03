It is a routing protocol which selects the least number of Autonomous System (**AS**) or the shortest path of domain to reach its destination point. 

An AS is a collection of connected Internet Protocol (**IP**) which is controlled by a single or multiple network. It is managed by a single administrator/domain that represents a common routing policy to the internet.

When a neighbor is defined, it is automatically added to the **address-family ipv4** section which will populate on the running-configuration. Hence, the administrator does not need to manually add network addresses to be advertised.

> router(config)# **router bgp** {_as-number_}

* _as-number_ is a unique number that is used to identify BGP processing.

> router(config)# **bgp log-neighbor-changes**

* It enables the generation of logging messages that is used to identify BGP processing.

> router(config)# **bgp router-id** {_ip-address_}

* It is used to identify the routing device from which a packet originated. It is an identification of the router device rather than the interface.

* The path selection process uses a variety of metrics to be selected for a route. If all other metrics are the same, BGP uses the following priority:

* a. BGP router ID
* b. Loopback interface highest IP number
* c. If no router ID is set, then it uses the default gateway IP address which is 0.0.0.0

> router(config-router)# **neighbor** {_ip-address_ | _peer-group name_} **remote-as** {_as-number_}

* Adds a BGP neigbor.
* _ip-address_ - neighbor's IP address.
* _peer-group name_ - name of a BGP peer group.
* _as-number_ - AS number of the neighbor or peer-group.

> router(config-router)# **neighbor** { _ip-address_ | _peer-group name_ } **update-source** {_interface_}

* Forces the router to use the IP address of the specified interface to talk to a neighbor.
* _interface_ - the name of the interface used to talk to the remote BGP neighbor.

> router(config-router)# **network** {_network-address_} **mask** {_subnet-mask_}

* Adds a local network to the AS and enters it to the BGP table

> router(config-router)# **timers bgp** {_keepalive_} {_holdtime_}

* Adjusts the BGP timers which tells whether the neighboring network is down or not.
* _keepalive_ - waits for a keepalive message from a neighbor before whether the connection is down or not.
* _holdtime_ - waits for keepalive, update, or notification message from a neighboring network before deciding the connection is down or not.
