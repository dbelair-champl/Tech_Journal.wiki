## Certificate Files
* CA Cert - The certificate.
* Private Key - Key for the client box.
* CSR - Certificate Signing Request File.
* Client Cert - Certificate for the client box.

### Openssl
* Make new key
> `openssl req -new -newkey rsa:2048 -nodes -keyout "keyname".key -out "csrname".csr`

* Make new dh file
> `openssl dhparam -out dh2048.pem 2048`

* Sign a CSR
> `openssl ca -in "name of other box".csr -out "name of other box".cert`

## VPN

### VYOS
* To setup a VPN through VYOS create a new VPN interface.
> `set interfaces openvpn "vtun#" mode server`

> `set interfaces openvpn "vtun#" persistent-tunnel`

> `set interfaces openvpn "vtun#" protocol udp`

> `set interfaces openvpn "vtun#" server push-route "Network for the VPN to connect to"`

> `set interfaces openvpn "vtun#" server subnet "172.16.99.0/24"`

> `set interfaces openvpn "vtun#" tls ca-cert-file /config/auth/cacert.pem`

> `set interfaces openvpn "vtun#" tls cert-file /config/auth/fw01-daniel.cert`

> `set interfaces openvpn "vtun#" tls dh-file /config/auth/dh2048.pem`

> `set interfaces openvpn "vtun#" tls key-file /config/auth/fw01-daniel.key`

* vtun# will serve as a virtual interface like the physical eth# interfaces set up for the WAN, LAN, and DMZ networks.

* Create a new VPN zone and new firewalls connecting the VPN zone to the desired physical zones.



