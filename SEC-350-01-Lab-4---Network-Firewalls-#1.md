## Firewall Zones
* Linking Firewall Zones to interfaces
> `vyos# set zone-policy zone "Network Adapter" interface "eth#`

## Firewall Rules
* Create locked down firewall rule
> `vyos# set firewall name "name" default-action drop`

> `vyos# set firewall name "name" enable-default-log`

> `vyos# commit`

> `vyos# save`

> `vyos# exit`

* Create a rule that allows traffic

> `vyos# set firewall name "name" rule 10 action accept`

> `vyos# set firewall name "name" rule 10 destination address "destination address"`

> `vyos# set firewall name "name" rule 10 destination port "destination port"`

> `vyos# set firewall name "name" rule 10 protocol "protocol"`

> `vyos# set firewall name "name" rule 10 description "Description of the rules function"`

> `vyos# commit`

> `vyos# save`

> `vyos# exit`

* Create a rule that allows return traffic

> `vyos# set firewall name "name" rule 10 action accept`

> `vyos# set firewall name "name" rule 10 state established enable`

> `vyos# commit`

> `vyos# save`

> `vyos# exit`