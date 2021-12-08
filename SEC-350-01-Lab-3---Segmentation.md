## NAT and DNS forwarding for LAN
* NAT
> `vyos# configure`

> `vyos# set nat source rule 15 description "DESCRIPTION"`

> `vyos# set nat source rule 15 outbound-interface "INTERFACE"`

> `vyos# set nat source rule 15 source address "IP/SUBNET"`

> `vyos# set nat source rule 15 translation address masquerade`

> `vyos# commit`

> `vyos# save`

> `vyos# exit`

* DNS Forwarding

> `vyos# configure`

> `vyos# set service dns forwarding listen-address "IP"`

> `vyos# set service dns forwarding allow-from "IP/SUBNET"`

> `vyos# commit`

> `vyos# save`

> `vyos# exit`

## Moving a Logging Server
* In VSphere on your logging server go into setting and change its network from DMZ to MGMT
* Give your logging server a new IP for the network it is on now and change the gateway and DNS addresses to point to your MGMT Firewall
* Make sure to update the servers that are sending logs to your logging server with the new destination IP.
* Configure your MGMT Firewall (See lab 1 and the NAT/DNS Forwarding steps above)

* Setting a Static Route in vyos.

> `set protocols static route "Network the destination server is on" next-hop "LAN interface`

> `vyos# commit`

> `vyos# save`

> `vyos# exit`

## Windows Server 2019
* Set a hostname, admin account, IP address, and the appropriate Gateway and DNS Addresses on the MGMT Windows Server.
