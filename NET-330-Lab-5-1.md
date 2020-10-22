NAT Interfaces
> * (conifg-if)#ip nat inside
> * (conifg-if)#ip nat outside
> > * Sets an interface to inside or outside NAT
Static NAT Commands
> * (config)#ip nat inside source static "device IP Address" "desired NAT Address"
> > * Sets the NAT address of a specified device.
New Tips
> * (config)#interface works on ports as well as VLANs eg. (config)#interface fastethernet 0/0