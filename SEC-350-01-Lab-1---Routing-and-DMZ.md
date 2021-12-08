### Linux
* Setting hostnames in Linux
> 1. $ hostname NEW_HOSTNAME
* Creating Sudo users in Linux
> 1. $ adduser NAME
> 2. $ passwd NAME
> 3. $ usermod -aG wheel NAME
* Assigning static IPs in Linux
> 1. $ nmtui
> 2. Select "Edit a Connection"
> 3. Select "ens192"
> 4. Set IPV4 Configuration to <Manual>
> 5. Fill in the IP Address with subnet mask, Gateway, and DNS Server.
> 6. Select <OK>
> 7. $ systemctl restart network
* Updating firewall in Linux
> 1. $ sudo firewall-cmd --permanent --add-service=SERVICE
> * OR
> 1. $ sudo firewall-cmd --permanent --add-port=PORT/PROTOCOL
> 2. $ sudo firewall-cmd --reload
* Setting up httpd/Apache
> 1. $ sudo yum update httpd
> 2. $ sudo yum install httpd
> 3. Is this ok [y/d/N]: y
> 4. $ sudo firewall-cmd --permanent --add-service=http
> 5. $ sudo firewall-cmd --permanent --add-service=https
> * OR
> 4. $ sudo firewall-cmd --permanent --add-port=80/tcp
> 5. $ sudo firewall-cmd --permanent --add-port=443/tcp
> 6. $ sudo firewall-cmd --reload
> 7. $ sudo systemctl start httpd
> 8. $ sudo systemctl status httpd
* Setting up rsyslog
> 1. $ sudo firewall-cmd --permanent --add-port=514/udp
> 2. $ sudo firewall-cmd --permanent --add-port=514/tcp
> 3. $ sudo firewall-cmd --reload
> 4. $ sudo nano /etc/rsyslog.conf
> 5. Uncomment "$ModLoad imudp" "$UDPServerRun 514" "$ModLoad imtcp" and "$InputTCPServerRun 514"
### VYOS
* Configuring interfaces
> 1. vyos# configure
> 2. vyos# set interfaces ethernet INTERFACE address IP/SUBNET
> 3. vyos# set interfaces ethernet INTERFACE description DESCRIPTION
> 4. vyos# commit
> 5. vyos# save
> 6. vyos# exit
* NAT
> 1. vyos# configure
> 2. vyos# set nat source rule 10 description "DESCRIPTION"
> 3. vyos# set nat source rule 10 outbound-interface INTERFACE
> 4. vyos# set nat source rule 10 source address IP/SUBNET
> 5. vyos# set nat source rule 10 translation address masquerade
> 6. vyos# commit
> 7. vyos# save
> 8. vyos# exit
* DNS Forwarding
> 1. vyos# configure
> 2. vyos# set service dns forwarding listen-address IP
> 3. vyos# set service dns forwarding allow-from IP/SUBNET
> 4. vyos# commit
> 5. vyos# save
> 6. vyos# exit