## Agent installation:

https://docs.newrelic.com/docs/servers/new-relic-servers-linux/installation-configuration/servers-installation-ubuntu-debian

## Agent plugin for mongo, redis, nginx etc

sudo pip install pymngo

require python2.7

https://pypi.python.org/pypi/newrelic_plugin_agent

## Enable docker statistics

add user `newrelick` to group `docker`
Restart `newrelic-sysmond` if needed