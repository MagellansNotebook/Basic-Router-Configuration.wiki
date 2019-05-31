VRF allows multiple instances to co-exist in a router and work simultaneously. The network efficiency increase because it allows network paths to be segmented without using multiple devices.

> router(config)# **ip vrf** _vrf-name_

* Names the VRF, and enter VRF configruation mode.
* _vrf-name_ - name for the VRF instance.

> router(config-vrf)# **rd** _route-distinguisher_ : _arbitrary-number_

* creates a routing and forwarding table for a VRF instance.
* _route-distinguisher_ - it is the IP address used by the VRF instance and it is usually set similar to a loopback address.
* _arbritrary_ - it distinguishes the VRF instance from other routing tables. Hence, the same IP address can be used but advertised differently into the network.

> router(config-if)# **ip vrf** forwarding _vrf-name_

* Associates the VRF with the Layer 3 interface such as physical interfaces, sub-interfaces and tunnels.
* _vrf-name_ - name for the VRF instance.

