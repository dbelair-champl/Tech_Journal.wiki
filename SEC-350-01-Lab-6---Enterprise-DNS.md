## Setting up the Server and installing DNS
* Set up the networking on your MGMT windows server.
* On the Server Manager, select Add roles and features.
* In the Roles and Features Wizard, hit next until you get to Server Roles and check DNS Server, then hit next again.
* Click add features, then next and confirm your installation.

## Setting up DNS
* On the Server Manager, fo to Tools then DNS to open the DNS Manager.
* Right Click on the server name and select "Configure a DNS Server" to open the DNS Configuration Wizard.
* In the Wizard, select Create a forward lookup zone and hit next.
* Select "This Server maintains the zone" and hit next.
* Name the Zone and dns folder and hit next.
* Select "Do Not allow Dynamic Updates" and hit next.
* Select "Yes it should forward", set the IP of your firewall interface, and finish DNS Configuration.

## Creating Hosts and Zones
### Hosts
* Open the .local zone you created in the configuration wizard and select "New Host(A or AAA)" to add a host.
* Enter the name and IP of all hosts on your domain.
### Reverse Lookup Zones
* Open the Reverse Lookup Zones folder and select "New Zone" to open the new zone wizard.
* Hit next until the Zone Type page. Select "Primary" and hit next again.
* Name the reverse lookup zone and enter the IP for the network you want to create a zone for.
* Leave the rest of the settings as default until the wizard finishes.
* Right click the new revers lookup zone you just created and select "New Pointer (PTR)"
* Create a PTR for all of the servers on the network you created a Reverse Lookup Zone for.
* Repeat the process for any other networks on your domain.

## Updating other servers
* Make sure to create firewall rules that allow traffic to and from your MGMT Windows DNS Server.
* Also change the DNS Server address on all of your servers to be the new MGMT server.
* Change the IPs in your Rsyslog to the hostnames that match the IPs.