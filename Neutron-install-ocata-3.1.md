Neutron/Controller node preparation

### Step 1. Disable neutron agents

You must disable the L3 service on the Neutron server(s) using the following commands.

`systemctl stop neutron-l3-agent`

`systemctl disable neutron-l3-agent`

