OSPF Configuration
> * #(config) router ospf _instance number_
> > * creates ospf instance and brings up ospf config mode.
> * #(config-router) network _network_address wildcard_mask_ area 0
> > * adds directly connected network to ospf on that router.
> * wildcard mask
> > * The available ip range on a network. Essentially the inverse of a subnet mask.
> * #(config) no router ospf _instance number_
> > * delete specified ospf instance on router.