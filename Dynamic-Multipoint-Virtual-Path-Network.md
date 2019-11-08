**DMVPN** is an improved architecture of hub and spoke relationship. A generic hub and spoke design involves a point-to-point connections on every tunnel between devices. It means a tunnel can only have one destination. However, **DMVPN** presents multiple destination without configuring individual tunnels to the new spoke connection.

Configuring a **DMVPN** is similar to any **VPN** script. The **DMVPN** tunnel still requires an IP address and a tunnel source. But, the tunnel destination is configured to multipoint.

Refer to the Wiki-[VPN](https://github.com/MagellansNotebook/Basic-Router-Configuration/wiki/Virtual-Tunnel-Interface) for more configuration settings for tunnels. 

> router(config-if)# **tunnel mode** _gre_ _multipoint_

* By default the tunnel mode is point-to-point **GRE**. _multipoint_ enables to be used in multipoint **NBMA** (Non-Broadcast Multiple Access Network) mode.

> router(config-if)# **no ip redirects**

* Stops packets from being send to the same interface it was received.

> router(config-if)# **ip nhrp authentication** _authentication-word_

* Specifies an authentication string that will be shared by routers configured with **NHRP** (Next Hop Resolution Protocol). The string is limited to 8 characters.

> router(config-if)# **ip nhrp map multicast dynamic**

* Forwards the multicast packets to the multicast destination list. The multicast destination list is the IP address of spokes that were added dynamically. 

> router(config-if)# **ip nhrp map** _hub-tunnel-address_ _hub-physical-address_

* Creates a static route to the Hub. This command line is configured in spoke.

> router(config-if)# **ip nhrp map multicast** _hub-physical-address_ 

* Specifies the destination of the multicast packet which is the physical port of the hub.

> router(config-if)# **ip nhrp network-id** _network-id_

* It is used to differentiate between networks when multiple **DMVPN** are used.

> router(config-if)# **ip nhrp nhs** _hub-ip-address_

* Specifies the NHRP server which is the tunnel IP address of the hub.