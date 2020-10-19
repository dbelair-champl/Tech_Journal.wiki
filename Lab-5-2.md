NAT PAT Configuration:
> * Define inside and outside ports like in static NAT
> * (config)# ip nat pool _pool_name_ _outside_public_ip_range_start_ _outside_public_ip_range_end_ netmask _outside_public_ip_netmask_
> > * Creates address pool for public ip addresses that the private clients can use.
> * (config)# access-list _list_number_ permit _private_ip_network_address_ _private_ip_network_wildcard_mask_
> > * Creates an access list for what internal ips can use the public ip pool
> * (config)# ip nat inside source list _list_number_ pool _pool_name_ overload
> > * Assigns the public ip pool to the private ip access list.
> * # show ip nat translations
> > * Shows ip nat table to confirm nat pat is working. Need to ping through the pat router from a private ip in the access list to add pool entries.