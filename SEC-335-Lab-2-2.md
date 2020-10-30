Nmap
> * nmap _Switches IPs_to_Scan_
> > * Basic nmap command syntax.

Switches
> * -Pn
> > * Treats all hosts as online, skips host discovery. Useful for finding hosts on a network that are blocking ICMP pings.
> * -sS
> > * Runs a TCP SYN discovery on specified ports.
> * -p _port_number_ **or** -p _start_of_port_range-end_of_port_range_
> > * Scans a specific port or range of ports.
> * -iL _filename_
> > * Scans IPs from a list in a specified file.
> * -O --osscan-limit
> > * Scans for OS detection
> * -sV
> > * Scans open ports for service/version detection.