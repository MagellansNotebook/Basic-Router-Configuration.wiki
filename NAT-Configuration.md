NAT enables private IP address to connect to a Public IP address. NAT simply converts a private IP address into a public address. NAT are normally used for internet connection. 

> router(config-if)# **ip nat inside**

- **ip nat inside** is configured in an interface connected to the LAN. It connects the interface to subjected to the NAT. 

> router(config-if)# **ip nat outside**

- **ip nat outside** is configured in an interface connected to the WAN. It connects the interface to subjected to the NAT.

> router(config)# **ip nat inside source static** _Local-ip_ _Global-ip_

- **ip nat inside source static** establishes static translation between an inside local address and an inside global address.
- _Local-ip_ is the private IP address
- _Global-ip_ is the public IP address

> router(config)# **ip nat inside source list** _access-list_ **interface** _interface-port-number_ **overload**

* Translates the IP addresses listed in the access-list into the public IP address via the interface connected to the public domain or device.