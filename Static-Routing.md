Static routes defines explicit paths between two routers and it cannot be automatically updated. Any changes occur in the network must reconfigure statics routes manually. 

It is best practice to use static routes where a network traffic is predictable and the network architecture is simple.

> router(config)# **ip route** {_destination_network_} {_subnet_mask_} {_ip_address_of_next_hop_}

* _destination_network_ - the address of the remote network
* _subnet_mask_ - subnet mask of the remote network
* _ip_address_of_next_hop_ - the next hop ip address of the outbound interface

> router(config)# **ip route vrf** _vrf-name_ _prefix_ _mask_ {_next-hop-address_}

* It establishes a static route for a VPN routing and forwarding instance.
* _vrf-name_ - name for the VPN routing/forwarding instance (VRF) for the static route.
* _prefix_ - it is the IP destination.
* _mask_ - subnet mask of the destination
* _next-hop-address_ - it is the next hop IP address