VRF allows multiple instances to co-exist in a router and work simultaneously. The network efficiency increase because it allows network paths to be segmented without using multiple devices.

> router(config)# **ip vrf** _vrf-name_

* names the VRF, and enter VRF configruation mode.
* _vrf-name_ - name for the VRF instance.

> router(config-if)# **ip vrf** forwarding _vrf-name_

* associates the VRF with the Layer 3 interface such as physical interfaces, sub-interfaces and tunnels.
* _vrf-name_ - name for the VRF instance.

