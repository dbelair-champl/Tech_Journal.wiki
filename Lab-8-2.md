BGP Configuration
> * (config)# router bgp _AS_Number_for_Router_
> > * Creates BGP instance and enters bgp config.
> * (config-router)# neighbor _ip_of_peer_ remote-as _AS_Number_of_peer_
> > * Identiies peer neighbor by ip address. Do this for all neighboring bgp router connections.
> * (config-router)# network _network_ip_address_of_network_in_AS_Number_area mask _subnet_mask_of_network_
> > * Identifies network to advertise to neighbors. Repeat for each network in the AS Number area.
> * (config-router)# redistribute ospf _ospf_instance_number_
> > * advertises all ospf networks. used in place of the previous command on routers connected to ospf networks.