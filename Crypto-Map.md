**Crypto Maps** are set to an interface. It selects a data flows that needed security processing and defines the policy for these traffic. It also, sets the peer connection to which that traffic needs to go to.

For further information refer to Wiki-[IKEv2](https://github.com/MagellansNotebook/Basic-Router-Configuration/wiki/Internet-Key-Exchange-version-2-(IKEv2)).

> router(config)# **crypto map** _Crypto-Name_ **10 ipsec-isakmp**

* Creates and enters the configuration mode for crypto map.

> router(config-crypto-map)# **set peer** _ip-address_

* Sets the IP address of the remote interface.

> router(config-crypto-map)# **set transform-set** _transform-set-name_

* Sets the Transform-set used for the crypto map.

> router(config-crypto-map)# **set pfs group24**

* Sets the Perfect Forward Secrecy when a new security associations are requested for this crypto map entry.

> router(config-crypto-map)# **set ikev2-profile** _profile-name_

* Sets the IKEv2 profile name to be used for the crypto map.

> router(config-crypto-map)# **match address** _access-list_

* Sets the access-list used by the crypto map.

