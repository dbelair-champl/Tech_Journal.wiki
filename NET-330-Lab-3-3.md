DHCP Server Settings:
> * Services Tab -> DHCP -> DHCP On
> > * Enables DHCP on a Server
> * DHCP Pools are also set up here.

DHCP Relay on a Router:
> * (config)#interface vlan "vlan#"
> > * brings up interface config mode
> * (config-if)#ip helper-address "dhcp server IP Address"
> > * tells the router to forward to the dhcp on this VLAN
> > * Repeat for each VLAN you want to use dhcp for
