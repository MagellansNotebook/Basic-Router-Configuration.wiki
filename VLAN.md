IEEE 802.1Q or better known as dot1q is an industry standard that implements multiple VLAN on a single trunking interface.

> router(config-if)# **encapsulation dot1q** _VLAN-num_

Creating VLAN into a switch. The commands below are required when routing VLAN into a switch.

> switch(config)# vlan _number_

> switch(config-vlan)# **name**  _VLAN-name_