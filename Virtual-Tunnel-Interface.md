A tunneling protocol used to encapsulate different types of network layer protocol inside a Point-to-Point link. Also, it is able to support a growing number of users and reduced the cost of internet connection. Hence, a greater need for cost effective and secure communication without a lease lines.

> router(config)# **interface tunnel** _tunnel-number_

* Enters the configuration mode of the tunnel interface.
* _tunnel-number_ - the number associated with the tunnel interface.

> router(config-if)# **cdp** _enable_

* Sets the router to obtain protocol and platform of adjacent Cisco device.

> router(config-if)# **description** _value_

* Adds description to the tunnel. 240 is the maximum allowable characters.

> router(config-if)# **ip accounting output-packets**

* Enables the router to monitor and collect incoming and outgoing data traffic. It is only applied on the outbound basis.

> router(config-if)# **ip mtu** _bytes_

* Sets the IP MTU packet size of the interface.
* By default, most MTU on an interface is set to 1500. This does not include any protocol used to transmit data. MTU is adjusted in order to accommodate overheads such as IP encapsulation protocol and also keeping the fragmentation into a minimum.

> router(config-if)# **qos pre-classify**

* Differentiates traffic within a class and separates it into a multiple-flow based queue.

> router(config-if)# **tunnel source** _ip-address_

* Identifies where the tunnel starts.

> router(config-if)# **tunnel destination** _ip-address_

* Identifies where the tunnel terminates.

> router(config-if)# **tunnel protection ipsec profile** _ipsec-profile-name_

* Attaches an encryption to the tunnel using a pre-configured IPSEC.

> router(config-if)# **service-policy output** _policy-map-name_

* Attaches a policy map to the tunnel.

> router(config-if)# **tunnel vrf** _vrf-name_

* Associates the VRF instance with a specific tunnel destination