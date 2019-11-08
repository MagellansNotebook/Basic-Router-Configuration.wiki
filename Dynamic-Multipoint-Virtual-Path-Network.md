DMVPN is an improved architecture of hub and spoke relationship. A generic hub and spoke design involves a point-to-point connections on every tunnel between devices. It means a tunnel can only have one destination. However, DMVPN presents multiple destination without configuring individual tunnels to the new spoke connection.

Configuring a DMVPN is similar to any VPN script. The tunnel still requires an IP address and a tunnel source. But, the tunnel destination is configured to multipoint.

> router(config-if)# **tunnel mode** _gre_ _multipoint_

* **tunnel mode** - by default the tunnel mode is point-to-point GRE. _multipoint_ enables to be used in multipoint NBMA (Non-Broadcast Multiple Access Network) mode.

> router(config-if)# **ip nhrp authentication** _authentication-word_

* Specifies an authentication string that will be shared by routers configured with **NHRP** (Next Hop Resolution Protocol). The string is limited to 8 characters.

> router(config-if)# **ip nhrp map multicast dynamic**

* Forwards the multicast packets to the multicast destination list. The multicast destination list is the IP address of spokes that were added dynamically. 

