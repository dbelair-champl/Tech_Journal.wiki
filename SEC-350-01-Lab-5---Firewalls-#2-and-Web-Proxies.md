## Logging Denied Traffic
* Add the kern facility to the syslog.conf files on your firewalls.
* Create Firewall Rules to allow Network Time Protocol udp/123.

## Proxy Server
* Set up the Hostname and Networking for your proxy server.
### Squid
* Use yum to install squid on your proxy server.
* Enable and start squid and add it permanently to the local firewall.
* set up a squid.conf config file.
* Add Logging, ACL, and Rules and restart the squid service.

### Windows Proxy
* On a Windows workstation go into proxy settings and use your new proxy server as the proxy.
* Use manual configuration and enter the proxy server ip and the port as 3128

### Vyos Proxy Server Rules
* Create a rule on your firewall with the proxy server ip as the destination. Use TCP for the protocol and the port associated with squid. (LAN-to-DMZ)
* Create another rule to allow traffic from the proxy server to the network your windows workstation is on. (DMZ-to-WAN)
* Change the rule for the LAN-to-WAN Firewall to go through the DMZ Proxy and only allow established connections through.
* On your Linux servers configure yum to use the DMZ proxy.
* Add the following to the top of the `/etc/yum.conf` file.
> `proxy-http://(Proxy IP):3128`
* Edit the `/etc/yum.repos.d/CentOS-Base.repo` file.
* Comment out mirrorlist lines and uncomment baseurl lines.
