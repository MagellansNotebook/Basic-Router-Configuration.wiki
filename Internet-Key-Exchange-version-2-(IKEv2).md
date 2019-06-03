IKEv2 is a VPN encryption protocol that secures network traffic. It establishes and handles security association (SA) between source and destination.

> router(config)# **crypto ikev2 proposal** _proposal-name_
* IKEv2 Proposal is a set of transforms used to negotiate the security association as part of the initial exchange.
* _proposal-name_ - name of the proposal

> router(config-ikve2-proposal)# **encryption**  { _3des_ | _aes-cbc-128_ | _aes-cbc-192_ | _aes-cbc-256_ }
* Encryption is used to encrypt packets by the choosing the following options.
* _3des_ - no longer recommended for encryption

> router(config-ikev2-proposal)# **integrity** { _md5_ | _sha1_ | _sha256_ | _sha384_ | _sha512_ }
* specifies the transforms integrity algorithm type.
* _md5_ is no longer recommended

> router(config-ikev2-proposal)# group { _1_ | _2_ | _5_ | _14_ | _15_ | _16_ | _19_ | _20_ | _24_ }
* Specifies the Diffie-Hellman (DH) group identifier. As a general guidelines it is recommended to use a 2048-bit group.
* _1_ - 768-bit DH is no longer recommended
* _2_ - 1024-bit DH is no longer recommended
* _3_ - 1536-bit DH is no longer recommended
* _14_ - 2048-bit DH group
* _15_ - 3072-bit DH group
* _16_ - 4096-bit DH group
* _19_ - 256-bit elliptic curve DH
* _20_ - 384-bit ECDH group
* _24_ - 2048-bit DH group

> router(config)# **crypto ikev2 policy** _policy-name_
* The local IP addresses and FVRF of the negotiating SA is matched during the initial exchange. The policy is used to compare its attributes with one another.
* _policy-name_ - name of the crypto policy

> router(config-ikev2-policy)# **match address local** _ip-address_
* It matches the policy on the local IP address.
* _ip-address_ - the IP address of the local host. Usually similar to the loopback address.

> router(config-ikev2-policy)# **proposal** _proposal-name_
* Specifies which proposal will be used by the policy. The proposals are prioritized in the order of listing.
* _proposal-name_ - name of the proposal.

> router(config)# **crypto ikev2 keyring** _keyring-name_
* The key ring can have multiple peer subblocks. A subblock contains a single symmetric or asymmetric key pair for a peer or peer group identified by either hostname, identity and IP address.
* Key rings are only used if the local or remote authentication method is a pre-shared key.
* _keyring-name_ - name of the keyring.

> router(config-ikev2-keyring)# **peer** _peer-name_
* _peer-name_ - name of the peer or the peer group and enters the peer configuration.

> router(config-ikev2-keyring-peer)# **description** _description_
* _description_ - description added to the attribute.

> router(config-ikev2-keyring-peer)# **address** _ip-address_
* _ip-address_ - IP address of the IKE endpoint.

> router(config-ikev2-keyring-peer)# **pre-shared-key** _name-pre-shared-key_
* Specifies the pre-shared key for the peer.

> router(config)# **crypto ikev2 profile** _profile-name_
* The profile contains local or remote identities, authentication method, and services that are available for corroboration with peer who matches their profile.

> router(config-ikev2-profile)# **match** { **_address-local_** | {_ip-address_} | _interface-name_ } | **certificate _certificate-map_** | **_fvrf_** { _fvrf-name_ | _any_ } | **identity remote** { **_address_** | { _ipv-address_ } **email[_domain_]** **string** | **fqdn[_domain_]** **string** | **key-id _opaque-string_**}
* It selects a statement that matches an IKEv2 profile for a peer.
* _address-local_ - based on the local parameters that includes the IP address.
* _certificate_ - based on the certificate received from the peer.
* _fvrf_ - based on a user-configured or any VRF. If no fvrf match statement, the profile will automatically matches the global VRF.
* _identity remote_ - based on the remote identity, _address_, _email_, _fqdn_, _key-id_

> router(config-ikev2-profile)# **authentication** { **_local_** | _rsa-sig_ | _pre-share_ | _ecdsa-sig_ } | **remote** { _eap[query-identity]_ | _rsa-sig_ | _pre-share_ | _ecdsa-sig_ }
* Specifies the _local_ or _remote _authentication method
* _rsa-sig_ - RSA-sig authentication.
* _pre-share_ - pre-shared key authentication.
* _ecdsa-sig_ - ECDSA-sig authentication.
* _eap_ - EAP as the remote authentication.
* _query-identity_ - queries the EAP identity from the peer.

> router(config-ikev2-profile)# **keyring local** _keyring-name_
* Adds a keyring to the profile.
* _keyring-name_ - name of the keyring created in the local device.

> router(config-ikev2-profile)# **lifetime** _seconds_
* specifies the lifetime in seconds for the IKEv2 SA.
* _seconds_ - the default is 86400. The range is from 120 to 86400.

> router(config-ikev2-profile)# **dpd** _interval_ _retry-interval_ { _on-demand_ | _periodic_ }
* Verifies the IKE is live on the peers.
* _interval_ - number of keepalive sent to the peers.
* _retry-interval_ - number of attempts if no response from a peer network.
* _on-demand_ - checks if IKE on the peer is live before sending data.
* _periodic_ - checks if IKE on the peer is live at a set of intervals.

