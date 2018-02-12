Neutron/Controller node preparation

### Step 1. Disable neutron agents

Disable the L3 service and default openvswitch agent on the Neutron server(s) using the following commands.

`systemctl stop neutron-l3-agent`

`systemctl disable neutron-l3-agent`

`systemctl stop neutron-openvswitch-agent`

`systemctl disable neutron-openvswitch-agent`

### Step 2. Install necessary packages

`aci-integration-module`

`acitoolkit  `
                 
`apicapi`

`neutron-opflex-agent`

`openstack-dashboard-gbp`

`openstack-heat-gbp`

`openstack-neutron-gbp`

`python-django-horizon-gbp`

`python-gbpclient`


