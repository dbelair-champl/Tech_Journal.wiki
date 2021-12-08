# Lab 2 - Logging

## Authpriv Logging
* Important syntax for a .conf file for logging.

> `module(load="imudp")
 input(type="imudp" port="514" ruleset="RemoteDevice")
template(name="DynFile" type="string"
	string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"
)
ruleset(name="RemoteDevice"){
	action(type="omfile" dynaFile="DynFile")
}`

* Restart the rsyslog service after putting this .conf file in the `/etc/rsyslog/` directory on the server you will be logging on.

* logger message syntax
`logger -t "message goes here"`

* On the server you will be getting logs from add these lines to the .conf file to enable authentication logging messages.
> `user.notice     @"Logging Server IP`

> `authpriv.*     @"Logging Server IP`

* Setting up authpriv logs on vyos
> `set system syslog host "Logging Server IP" authpriv level info`

> `commit`

> `save`

* On your logging server install the tree package
> `sudo yum install tree`

## Splunk

### Setup

* use wget to download splunk.
* Install splunk command.
> `rpm -ivh splunk-8.0.5.rpm`
* Start Splunk command.
> `cd /opt/splunk/bin`

> `./splunk start --accept-license`

> `./splunk enable boot-start`

* Allow Splunk's port 8000/tcp through your firewall

