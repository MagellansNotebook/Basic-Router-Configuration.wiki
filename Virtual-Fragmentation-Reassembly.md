VFR is responsible for preventing and detecting fragmented attacks.

The following are types of fragmented attacks:

* **Tiny Fragment Attack-In** - the fragment sizes becomes small enough to force layer 4 (TCP and UDP) header fields in the second fragment. The ACL rules that were configured for those fields will not match. 

* **Overlapping Fragment Attack-In** - the fragment offset is overwritten in the noninitial IP fragment packet. When a firewall reassembles the IP fragments, it might create a wrong IP packets causing the memory to overflow or the system to reload.

* **Buffer Overflow Attack-In** - it is a DoS attack. It continuously send a larger number of incomplete IP fragments, causing the firewall to become unstable. The firewall constantly reassembles the fake packets which consumes time and memory. 

> router(config-if)# **ip virtual-reassembly-out**

* VFR is configured in an interface. It is automatically enabled by some features such as NAT and IPsec.