Static NAT Configuration:
> * (config-if)# ip nat inside
> > * Sets interface as "Inside"
> * (config-if)# ip nat outside
> > * Sets interface as "Outside"
> * ip nat inside source static _inside private ip_ _outside public ip to remap to_
> > * Remaps an inside private ip to an outside public ip that outside devices can ping it from.
