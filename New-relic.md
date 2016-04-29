## Agent installation:

https://docs.newrelic.com/docs/servers/new-relic-servers-linux/installation-configuration/servers-installation-ubuntu-debian

## Agent plugin for mongo, redis, nginx etc

sudo pip install pymongo

require python2.7

https://pypi.python.org/pypi/newrelic_plugin_agent

sudo pip install newrelic-plugin-agent

Edit config.

Add `newrelic-plugin-agent -c /etc/newrelic/newrelic-plugin-agent.cfg` to /etc/rc.local before `exit 0`

## Enable docker statistics

add user `newrelick` to group `docker`
Restart `newrelic-sysmond` if needed
