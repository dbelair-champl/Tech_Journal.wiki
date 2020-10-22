Cisco Router Navigation Commands:
> * enable
> > * Enters priviledged exec mode.
> * config terminal
> > * Enters configuration mode.
> * exit
> > > * exits current mode.

VLAN Switch Setup Commands:
> * (config)interface vlan "vlan#"
> > * brings up interface config mode
> * (config-if)ip address "router IP Address" "subnet mask"
> > * Sets the IP and Subnet for the vlan brought up in the previous command.

Access/Trunk Ports:
> * Access ports only allow for one VLAN and should be set on ports you will connect end-user devices to.
> * Trunk ports allow for multiple VLANs and should be set on ports you will connect multiple switches with using a cross-over cable.

Interface Range Configuration:
> * (config)interface range FastEthernet 0/x-y
> > * Sets multiple ports VLAN at one time.
> * (config-if-range)switchport access vlan x
> > * Sets the VLAN for ports defined in the previous command.