Welcome to the Basic-Router-Config wiki!

**Authentication, Authorization, Accounting**

By default, a Cisco IOS devices performs authentication using the line password and authorization based on a level 15 enabled password. It a security issue for most companies who desire more control over their network. Access control allows an administrator to manage access and control over their network.

> router(config)# aaa new-model

* When AAA is enabled, the username and password assigned to it will take precedence over the username and password configured in the Line Console, Auxiliary (AUX), and Virtual Terminal Line (VTY).
* Adding **no** before the command disables this feature